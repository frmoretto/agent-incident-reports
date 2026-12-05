# Incident report: ArXiParse, stalled deploys and broken Enhance

2 December 2026 · Francesco Marinoni Moretto

## Summary

From 30 November to 1 December 2026, for about 26 hours, no ArXiParse update reached production: eight versions, v1.7.6 to v1.8.0, sat undeployed with no visible error. Automatic deploys never started, almost certainly because the Coolify panel's domain had expired. The service kept running v1.7.5, which gives weaker results.

The failure surfaced on 1 December from a test on one paper: the output files carried the signs of an old version. Once the domain was renewed, the eight versions arrived together and exposed a second, hidden failure: Enhance failed for every paper, because the Anthropic library pinned in production no longer accepts the `temperature` parameter. The first fix proposed was disproved by a live test; the one adopted, v1.8.2 (bef565c), no longer sends the parameter.

Nothing wrong reached external people: when Enhance failed, the error said so and saved nothing.

## Impact

Low practical impact, medium risk. The service has few users and no data was lost or corrupted, but for a day it gave weaker results without saying so, then Enhance stopped entirely, while external people were using it.

- **Stalled versions:** 8 commits (v1.7.6 - v1.8.0), for about 26 hours.
- **Failed operations:** Enhance on 2611.37766, 1 Dec at 8:04. Other production attempts: count not available, logs not read.
- **Degraded results:** papers processed from 30 Nov to 1 Dec at 7:28, with claims from the abstract only, no section text and captions ignored. Number not counted.
- **Wrong things sent out:** 0.
- **Extra cost:** 0. The benchmark (25 papers, $12.84) ran locally and stayed valid.
- **The real risk:** a service that looks up to date and is not. With the domain expired longer, or an external user trying the service in those days, others would have seen the degradation before we did.

## Timeline

Italian time (CET), in time order.

| When | What |
| --- | --- |
| 28 Nov, 12:00 | `constraints.txt` pins dependencies to production's `pip freeze`, including `anthropic==2.14.0` (v1.6.0). The local environment is not rebuilt with these pins. |
| 28 Nov, 16:11 | Last successful deploy before the incident: 0fd0ccf (v1.7.5). |
| 30 Nov, 4:58 - 7:29 | Eight commits pushed (v1.7.6 - v1.8.0). None starts in Coolify; the deployment history shows no errors, only older successful deploys. |
| 30 Nov, 6:10 | v1.7.7 adds `temperature=0` to Anthropic calls, for repeatability. Tests and benchmark pass locally. |
| 1 Dec, 6:29 | Production test on 2611.37766: the files carry three signs of v1.7.5. First hypothesis: a failed deploy, or section text not fetched by the server. |
| 1 Dec, about 7:00 | Francesco finds the Coolify domain due for renewal and renews it. |
| 1 Dec, 7:28 | First deploy in two days: afd697c (code of 835cd4e, v1.8.0). The history confirms the eight commits had never been deployed. |
| 1 Dec, 8:04 | Enhance on 2611.37766 fails: `TypeError: Messages.create() got an unexpected keyword argument 'temperature'`. |
| 1 Dec, about 8:08 | Reading the code of `anthropic==2.14.0`: `messages.create()` has no `temperature`, `top_p`, `top_k`. Hypothesis for the fix: the API still accepts temperature for Sonnet 4.6 if passed in `extra_body`. |
| 1 Dec, 8:39 | v1.8.1 (benchmark defects) pushed before the fix: production stays broken. |
| 2 Dec | The live test disproves the hypothesis: with temperature in `extra_body` the API returns 400 "Extra inputs are not permitted". Without temperature it works. |
| 2 Dec | v1.8.2 pushed (bef565c). Coolify deploy to be checked. |

## Diagnosis

Four hypotheses, in the order they were made: one incomplete, one wrong.

1. **"A deploy failed, or the server cannot fetch the section text."** Born from the output files: claims without a source section, the note "no section text at Enhance time", a gap on a figure that the caption contradicted. The deployment history proved the first half right, but not as expected: no deploy had failed, none had started. The list showed only successful deploys, and was easy to read as "all fine".
2. **"The domain is the problem."** Once it was renewed, the first deploy started at once. Confirmation by coincidence: the webhook logs were not read.
3. **"The installed library lacks the parameter."** Confirmed by reading the code of the exact version. It also explains why the tests passed: the local environment had an older version.
4. **"The API still accepts temperature if passed in `extra_body`."** Wrong. It rested on two clues: a code comment ("Claude 4.6 and earlier accept temperature") and the benchmark, which had worked at temperature 0. The live test required by the order returned 400. The weak point: both clues came from the same local environment, with the old library, so they said nothing about what the API accepts with the new one.

## Cause

Direct cause: v1.7.7 passed `temperature=0` to `messages.create()`, and the library pinned in production (anthropic 2.14.0) no longer has that parameter. The API no longer accepts it for this combination either, not even passed another way.

Factors that made the failure possible or invisible:

- **Deploys stopped with no alarm.** Automatic deploys depended on GitHub's webhook to the Coolify domain. With the domain expired the webhook never arrived, and Coolify could not know. Nobody checked that the top of the history was the latest push.
- **Local environment different from production.** The version pins were written, but the local venv was not rebuilt with them: tests and benchmark ran on a library that accepted `temperature`.
- **No test on the shape of the calls.** No test compared the arguments passed to `messages.create()` with the installed library's signature.
- **Batched release.** Eight commits landed together: when something broke, it was not obvious which one caused it.

## Repeatability and choice of fix

The fix was forced: of the three routes tried only one works, and it removes the very temperature 0 introduced for repeatability.

- **`temperature` as a parameter:** `TypeError` from the library, before any call.
- **`temperature` in `extra_body`:** 400 from the API on claude-sonnet-4-6.
- **No parameter:** works. One live call (Enhance of 2611.18944, without section text): normal end, 6 claims, about $0.017.

What it costs: Anthropic calls use default sampling, so the same request can give slightly different claims or interpretations. Repeatability now rests only on the deterministic checks on the output (verbatim source text, [WEAK SOURCE], table comparison), as recorded in DEC-018.

What was not measured: how much the output varies without temperature 0. One live call was made, not a repeated series. The 25 benchmark runs of 1 Dec used temperature 0 (old local library): their numbers describe those conditions, not today's production.

Open question: why the API accepted temperature with the old library and not with 2.14.0.

## Fix and verification

v1.8.2 is on `main` as bef565c; the Coolify deploy is to be checked.

- **Parameters:** `sampling_kwargs()` no longer returns sampling parameters and logs it once per model. The new `merge_create_kwargs()` merges `extra_body` dicts without collisions.
- **Calls:** the two Anthropic calls (Enhance and Interpret) use the merge. The two remaining `temperature=0` lines are Gemini calls, left as they were.
- **Decisions:** DEC-018 records that Anthropic calls no longer have temperature 0.
- **Tests:** local venv rebuilt from `requirements.txt` + `constraints.txt` (anthropic 2.14.0). Full suite: 398 passed, 14 failed, the same 14 as before (redirects, arXiv parser, auth). New test `test_v182_sdk_kwargs.py`: captures the arguments of every Anthropic call across 7 models, thinking off and on, checks them against the real `Messages.create` signature and that temperature is never sent. On the old code it would have failed, since `temperature` is not in the signature: inferred, not run.
- **Live test:** the one above, on 2611.18944.

**Versions:** live, to be checked, bef565c (v1.8.2); previous 01e99c4 (v1.8.1). Rollback warning: any version from v1.7.7 to v1.8.1 brings the `TypeError` back. The last one without the error is 0fd0ccf (v1.7.5), which loses every improvement and benchmark fix: emergency only.

## What we change

- [x] Release v1.8.2 (bef565c), with the test on the call signature and a live call.
- [x] Tests always in the venv with production versions (recorded by Claude Code in its project memory).
- [ ] Check that bef565c is at the top of Coolify's history, with status Success.
- [ ] Re-run Enhance and Interpret on 2611.37766 and compare with the 1 Dec files.
- [ ] Note in the benchmark REPORT that the 25 runs used temperature 0, while production now uses default sampling.
- [ ] Measure the variability without temperature 0: the same operation repeated several times on a few benchmark papers, comparing claims and checks.
- [ ] Read the webhook logs in Coolify to confirm the cause of the stall.
- [ ] Auto-renewal of the Coolify domain, plus a calendar reminder before expiry.
- [ ] After every push: check that the top of Coolify's history is the commit just pushed, with status Success.
- [ ] A `/health` endpoint returning the running version and commit, with an automatic check against `main`.
- [ ] Re-parse papers processed in production with versions up to v1.7.5.

## Lessons for the classroom

1. **A deploy that never starts is more dangerous than one that fails.** Failure is visible, absence is not: Coolify's history showed only successful deploys, and everything looked fine. Check what runs, not what was pushed.
2. **Pinning versions only helps if every environment uses the pins.** The pins came from production's `pip freeze`, but the tests ran on another version: false confidence.
3. **One failure can hide another.** Once the domain was fixed, eight versions arrived together, and with them an error that had been latent for a day.
4. **Two clues from the same environment count as one.** The code comment and the benchmark both came from the local environment with the old library: they could not say what the API accepts with the new one.
5. **Test a fix against the real system, not against the hypothesis.** The live call required by the order prevented a second broken release.
6. **A repeatability guarantee that depends on the vendor can vanish.** The vendor removed temperature 0; what stays under our control are the deterministic checks on the output.
7. **Output data is a diagnostic tool.** Explicit markers in the files (source section, warnings, the missing-text note) showed which version was running, without access to the server.
