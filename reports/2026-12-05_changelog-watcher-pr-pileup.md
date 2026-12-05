# Incident report: the changelog watcher piled up fifty pull requests

5 December 2026 · Francesco Marinoni Moretto

## Summary

From 15 October to 5 December 2026, for 51 days, the public changelog of `@shopify/dev-mcp` was not updated. A daily watcher recorded every new version correctly and opened a pull request for human review, but no pull request was ever merged. Each run opened a new one with every version still missing from `main`: fifty pull requests, #1 to #50, while the published changelog stayed at 1.16.0.

The failure surfaced on 5 December, when Francesco looked at the repository's pull request page. The same morning the 49 superseded pull requests were closed, the changelog entries for the seven missing versions were written into #50, and a workflow change (#51) now stops new pull requests while one is open and fails the run when one waits seven days.

Nothing wrong was published. What was missing: seven versions, including a breaking change, absent for up to 51 days from a changelog that promises to record every version.

## Impact

Low practical impact, medium risk. The repository is a small public resource, but its whole value is being up to date, and for seven weeks it was not, without saying so.

- **Versions not published:** 7 (1.16.1 to 1.19.3), published by Shopify between 14 October and 3 December.
- **Breaking change not reported:** 1. In 1.16.1 the `validate` tool stopped accepting `functions_discounts_allocator`. Readers of the changelog or the feed were not told for 51 days.
- **Duplicate pull requests:** 49, each containing all the versions of the one before.
- **Workflow runs:** 70 watch runs from 26 September to 4 December, all green.
- **Wrong things published:** 0. The changelog was stale, not wrong.
- **The real risk:** a resource that exists to report silent changes reported none for seven weeks, and its own automation looked healthy throughout. A reader relying on the feed would have assumed nothing changed.

## Timeline

Italian time (CEST until 25 October, then CET).

| When | What |
| --- | --- |
| 25 Sep, 21:57 | `@shopify/dev-mcp` 1.16.0 published; recorded and written up the next day. |
| 26 Sep, 12:42 | Last commit on `main` (the workflow moves to actions v5 and Node 24). |
| 14 Oct, 22:45 | 1.16.1 published, with a breaking change to `validate`. |
| 15 Oct, 13:40 | The watcher records 1.16.1 and opens pull request #1 for review. |
| 16 Oct - 4 Dec | One new pull request per run, each with every version not yet on `main`. Six more versions published by Shopify. |
| 4 Dec, 16:01 | Pull request #50 opened, with seven versions (1.16.1 to 1.19.3). |
| 5 Dec, 08:36 | Francesco looks at the pull request page and asks what it is. |
| 5 Dec, 08:38 - 08:43 | #1 to #49 closed as superseded by #50, their branches deleted. |
| 5 Dec, 08:44 | Changelog entries for 1.16.1 to 1.19.3 and the rebuilt feed pushed to #50, for review. |
| 5 Dec, 08:45 | Pull request #51: one record pull request at a time; a run fails and opens an issue when one waits seven days. |
| 5 Dec, 08:51 | Francesco merges #50, then #51. The changelog and the feed are current again. |
| 5 Dec, 08:52 | Manual run of the watcher: green, nothing to record, no pull request. |

## Diagnosis

The cause was clear at the first reading; there was one wrong impression.

1. **"The bot is spamming."** That was the first reading of a page with fifty open pull requests. It was wrong: each pull request was correct and complete. The watcher compares npm with `main`, and `main` never moved, so every run found the same missing versions plus any new one, and opened a fresh pull request for all of them.
2. **The step that never happened.** By design, a person reviews each pull request, writes the changelog entry, rebuilds the feed and merges. Nothing reminded anyone that this step was pending, and nothing measured whether the changelog was current.

## Cause

Direct cause: the publication depended on a manual review step that was never done, and the watcher had no way to notice.

Factors that made the failure possible or invisible:

- **Success measured at the handoff.** A run counted as successful when it opened a pull request. Whether the changelog was updated was never checked.
- **No check for an open pull request.** Each run rebuilt the full backlog from `main` and opened a new pull request, so the pile grew instead of one pull request waiting.
- **No deadline.** A pull request could wait forever without an alarm. Seventy green runs hid a seven-week gap.
- **Notifications that look like noise.** Fifty near-identical pull requests make each one easier to ignore (inference; notification settings not checked).

## Repeatability and choice of fix

No language model or non-deterministic service is involved. The choice was between three fixes:

- **Update the open pull request instead of opening a new one.** Keeps one pull request, but still never alerts.
- **Skip while a pull request is open, and alert after a deadline.** Chosen: one pull request at a time, and silence becomes a red run plus an issue.
- **Merge automatically.** Rejected: the changelog entries are written by a person, and an automatic merge would publish raw diffs.

Seven days was chosen because Shopify publishes roughly weekly; the value is a starting point, not a measurement.

## Fix and verification

- **Clean-up:** #1 to #49 closed with a note pointing to #50; their branches deleted.
- **Catch-up:** #50 now carries the seven changelog entries and the rebuilt feed (41 entries), commit `76ca990`, reviewed and merged by Francesco at 08:51.
- **Workflow (#51, commit `24f714c`):** a first step looks for an open `record/*` pull request. If there is one, the run records nothing. If it has been open for seven days or more, the run opens an issue (once) and fails. The workflow now has `issues: write`.
- **Verification:** after the merges (#50 at 08:51, #51 a few seconds later) a manual run at 08:52 was green: the new step found no open record pull request, no version was missing, nothing was recorded or opened. The published feed carries the seven new entries. The seven-day alarm has not fired yet, by design.
- **Order:** merge #50 before #51. Otherwise the first run after #51 would fail on the age of #50, which is the intended behaviour but not useful.

## What we change

- [x] Close the 49 superseded pull requests.
- [x] Write the changelog entries for 1.16.1 to 1.19.3 and rebuild the feed (in #50).
- [x] Workflow change: one record pull request at a time, issue and red run after seven days (#51).
- [x] Review and merge #50, then #51 (Francesco, 08:51).
- [x] Trigger the workflow by hand after the merges: green at 08:52, nothing recorded, no pull request opened; the feed is live with the new entries.
- [ ] Add a line to the README with the date of the last recorded version, so readers can see how current the changelog is.
- [ ] Check GitHub notification settings for the repository's pull requests.

## Lessons for the classroom

1. **A pipeline that ends in a human step is only as alive as that step.** The watcher worked every day; the review it handed off to never happened.
2. **A green run measures the bot, not the outcome.** Seventy successful runs said nothing about whether the changelog was current.
3. **Put the success signal at the end of the chain.** "Pull request opened" is a handoff; "changelog updated" is the result readers depend on.
4. **A deadline turns silence into an alarm.** Without one, a pending step can wait forever and look like calm.
5. **Automation that rebuilds the backlog every run multiplies it.** Each run reopened everything missing; one open pull request with a clock would have been enough.
6. **The public promise is the real requirement.** The README promised every version; that sentence, not the workflow, defines what "working" means.
