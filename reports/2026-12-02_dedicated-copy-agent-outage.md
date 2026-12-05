# Incident report: dedicated-copy agent outage

2 December 2026 · Francesco Marinoni Moretto

## Summary

From 24 November to 2 December 2026 the agent that prepares the book's dedicated copies read no command at all, without any warning. The cause was outside our code: the model provider (Cloudflare Workers AI) had changed how it serves structured-output requests, and the model always answered "no people found".

The outage surfaced only on 2 December, with the first copy requested. The diagnosis followed two wrong hypotheses before reaching the real cause. The fix (a model change, errors that explain what was not read, link clean-up) has been live since 2 December, after a series of repeated tests and two real runs in test mode.

No copy was sent wrongly: the flow with a preview and explicit confirmation held.

## Impact

Low practical impact, high risk. The outage lasted up to 8 days, but no commands came in meanwhile, so nobody noticed.

- **Failed commands:** 3, all on 2 December, for the same copy.
- **Delayed copies:** 1, to a recipient who had not been promised one.
- **Copies sent wrongly:** 0. With no people read the agent prepares nothing, and without explicit confirmation it sends nothing.
- **The real risk:** a total failure, invisible until someone uses the service. With a promised copy or a send to several people, others would have noticed the delay before we did.

## Timeline

Times in Italian time (CET), in chronological order.

| When | What |
| --- | --- |
| 24/11, 16:02 | Last command read correctly. |
| 24/11 - 2/12 | The provider changes how structured-output requests are served. Exact date unknown, inferred from the logged commands. |
| 2/12, 04:24 | First failed command: "0 people, nothing is sent". First hypothesis: a field is missing from the command. |
| 2/12, 04:53 | Second command, with the field added: same failure. Second hypothesis: the address has digits in its domain. |
| 2/12, 05:05 | Test with a made-up name and address, again with digits in the domain: fails. Read as confirming the second hypothesis. |
| 2/12, around 06:15 | Code reading: the address rule already accepts digits. The lines are read by the model, and it is the model that returns zero people. |
| 2/12, around 06:30 | Local test bench: zero people even on the documentation's basic example. Counter-test without the schema: the model reads. Cause found. |
| 2/12, 07:08 | Broad series of 16 cases on two candidate models. Llama 4 Scout chosen. |
| 2/12, around 07:25 | First deploy in test mode. |
| 2/12, 07:31 | Real test: reading correct, but the Google-wrapped link stays in the note. |
| 2/12, 07:36 | Double wrapping of the link found, fixed, second deploy in test mode. |
| 2/12, 07:37 | Second real test: all correct. Cancelled with STOP, then test mode switched off. |

## Diagnosis: the two wrong hypotheses

The first two hypotheses came from comparing the failed command with past successful ones, not from reading the path the command takes through the system. Both were plausible, both were wrong.

1. **"A field is missing."** The command lacked the "promesso" (promised) field, present in every successful one. With the field added, the command failed the same way.
2. **"The address has digits in its domain."** With the field fixed, the only remaining difference was the address, the only one with digits after the @. The test with a made-up address and digits in the domain failed, and was read as confirmation.

The weak point was the test: **it had no control case.** The same command with a letters-only domain was missing. Under the real fault it would have failed too, and the hypothesis would have collapsed at once.

The breakthrough came from reading the code. The address rule already accepted digits; the command lines are read by the model, and the "0 people" message fired when the model returned an empty list, before any check in the code. From there the tests were built in pairs, one variable at a time, each with a control case.

## Root cause

The model provider changed its service without the agent changing a single line. The agent asked Llama 3.3 for a JSON answer with a precise schema. In that case Workers AI routed the request to a variant of the model (`llama-3.3-70b-json`) that answered "no people found" to any text, even the documentation's basic example. The same model, without the schema, read correctly.

Two factors made the failure invisible:

- **No tests against the real model.** The automated tests used a fake model: they checked the code, not the service the code depends on.
- **A mute error.** "0 people, nothing is sent" did not say which line had not been read, or why. It took three tests to find out.

## Repeatability and model choice

With a language model, a single result proves nothing: the same request can return different answers. Every check was therefore repeated, and the fix was chosen on a test series prepared before the deploy.

- **Repeated runs.** The failed test command was re-read by the model three times out of three with the same outcome (zero people found). The pairs built to isolate the cause (same domain with and without a line break, domains with and without digits) returned zero people on every repetition, including the basic example from the documentation: a sign that the problem was not in the command.
- **Counter-test.** The same model, queried without a JSON schema, read the basic example correctly. With the schema, the provider routed the request to a variant that always returned zero people.
- **A broad series, before the deploy.** 16 commands with made-up names covering the formats in use: multi-line dedications, the formal form of address with its heading, three-person commands, mixed commands, long notes broken by the mail client, wrapped links, institutional and professional modes, follow-up fields by name and by number. Each candidate model ran the whole series twice.
- **Results.** Llama 4 Scout: 15 out of 16, stable across both runs; its only error (a follow-up by number not applied) is safe, because the field stays empty, the checks ask for it and nothing is sent. Llama 3.3 without a schema: 14 out of 16, with a silent error: it gave one person the wrong language, taken from another line of the command, and the checks did not catch it because that value really does appear in the text.
- **Choose by how it fails, not by how often.** An error that blocks the send costs one more message; an error that passes the checks reaches the recipient. That is why the lower score was rejected even though the gap was a single case.
- **A fix that made things worse.** A sentence added to the model's instructions to handle numbered follow-ups broke the ones by name. It was tried only on the test bench, rejected, and the instructions were left unchanged.
- **Align the instructions with the model, not the other way round.** Instead of forcing the model, the example in the error message and in the documentation was changed: follow-ups are written with the name. The numbered form stays as a documented, known limit.
- **The series becomes a periodic check.** The 16 cases are saved with the agent's tests. Run against the live model, they would have caught the outage on the day the provider changed, not days later at the first failed request.

**Temperature, seed and documentation.** The agent already used temperature 0. With the JSON schema, five calls per command under three conditions (temperature 0, temperature 0 with a fixed seed, no temperature passed), and even at temperature 1.5, returned answers identical character by character. In all 34 calls the model served was really Llama 4 Scout, with no detour to a variant.

The provider's documentation was contradicted by the tests three times: it lists as supported for structured output the very model that was broken, does not mention the one that works, and states a temperature maximum that the API rejects. Documentation says what the provider thinks it offers; only a test against the real service says what it actually offers.

## Fix and verification

The fix has been live since 2 December, verified with two real runs in test mode.

- **Reading model:** from Llama 3.3 to Llama 4 Scout, with instructions, schema and checks unchanged. The model proposes, the code's checks decide.
- **An error that explains:** if the model does not read a "Copia per" (copy for) line, the reply lists the line, the name and the reason. In mixed commands the preview goes ahead for the lines that were read, with a warning about the others.
- **Links in notes:** links wrapped in Google's redirect are turned back into the originals, in the email, the preview and the log.
- **Follow-up example:** in the "Something is missing" message the example uses the person's name, the only form the model applies reliably.
- **Tests:** all existing tests green; a new test with 22 cases, which failed where it should on the old code.

**The double wrapping.** The first real test read correctly but left Google's link in the note. The link was wrapped twice: the draft had already been through Gmail once, so inside the first redirect there was a second one. The function removed only the outer layer, and local tests passed because they had a single layer. Layers are now removed one at a time, up to five, and the real failed command was added to the tests.

**Versions:** first deploy `918c8c55`, fixed version `2f9de100`, rollback `82acc084` (the previous version). Final version, with test mode off: `8ac86f31`, verified after the deploy. A warning on the rollback: it brings back Llama 3.3, which today reads no command at all, so it is used only after the periodic test confirms the provider has fixed the issue.

## What we change

- [x] An error that explains unread lines, live since 2 December.
- [x] The 16-case series saved with the agent's tests, to be run against the real model.
- [x] Run that series automatically every day, with an alert when a case changes outcome: done with CC-265 (3-4 December), which runs it daily and before every command. Follow-up: on 4 December the new model miscopied an address, see 2026-12-04_miscopied-address.md.
- [ ] In future diagnoses, every test has its control case, and the data's path through the code is read before forming hypotheses.
- [ ] The real input that failed always goes into the tests as it arrived, alongside the hand-built examples.

## Lessons for the classroom

1. **The model is an external dependency, like a library or an API.** It can change without your code changing. It needs watching with tests against the real service, not only tests of your code.
2. **Diagnose by reading the path, not by comparing outcomes.** Comparing with successful cases produced two plausible, wrong hypotheses; reading the code found the cause in minutes.
3. **Every test has a control case.** A test that would fail even if the hypothesis were false confirms nothing.
4. **With a model, a single result proves nothing.** Repeat, and decide on a series prepared before the deploy.
5. **Choose by how it fails, not by how often.** An error that blocks the send beats one that reaches the recipient, even if it costs one more failure.
6. **Errors must speak.** "0 people" with no reason cost three rounds of tests; a message with the line and the reason would have said it the first time.
7. **Hand-built tests are not enough.** The double-wrapped link existed only in the real input. The input that failed goes into the tests as it is.
8. **Stop rules work when they are respected.** A preview before every send, explicit confirmation, a conditional "OK deploy": when the series did not fully pass, the deploy did not start. That is why, in eight days of failure, no copy was sent wrongly.
