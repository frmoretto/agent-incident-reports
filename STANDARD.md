# Standard for incident reports

Version 0.1, 2 December 2026.

## When to write one

A report is written for every incident on a system in use (agents, sites, workers, automations) when at least one of these happens:

- the system stops doing its job, even without visible errors;
- something wrong goes out, or could go out, to an external person;
- the fix needs a deploy or a configuration change in production.

Near misses count too: an error stopped by a preview or a check is as useful as a failure.

## Timing

- The report is opened as soon as the cause is clear and closed within 48 hours of the fix going live.
- File names: `YYYY-MM-DD_<topic>.md`, with the closing date.

## Writing rules

- **Blameless.** Describe the decisions and the information available at the time, not people. This applies to assistants and agents too: "the first hypothesis" came from a comparison, not "X got it wrong".
- **Privacy.** No email addresses, phone numbers or names of recipients: external people appear as roles ("a recipient"). Made-up test addresses are fine.
- **Facts with their basis.** Numbers, times, versions and counts come from the change order's outcome or from reading the source. What is inferred is said to be inferred ("exact date unknown, inferred from...").
- **Times in Italian time (CET or CEST)**, stated at the top of the timeline.
- **Style:** short sentences, numbers with units. The first sentence of each section states its point.

## Fixed structure

The sections are always these, in this order. A section that does not apply keeps one line saying why.

1. **Summary.** Three short paragraphs: what broke and for how long; how it surfaced and how it was fixed; whether anything reached external people.
2. **Impact.** One sentence of judgement (practical impact and risk: low, medium, high), then a list of counts: failed operations, delayed items, items sent wrongly, and the real risk had the incident lasted longer or happened at another time.
3. **Timeline.** A two-column table (when, what), in time order, from the last moment the system worked to closure. Each hypothesis appears in the row where it arose.
4. **Diagnosis.** The hypotheses in the order they were made, including the wrong ones, and how each was disproved. If a test was misread, say why (for example: it had no control case).
5. **Cause.** The direct cause, then the factors that made the failure possible or invisible.
6. **Repeatability and choice of fix.** Required when a language model or another non-deterministic service is involved: how many repetitions, which series of cases, how the alternatives fail, why the adopted one was chosen. Otherwise, the tests used to choose the fix.
7. **Fix and verification.** What changed, which tests (including those that failed on the old code), the real-world tests, the versions: live, rollback, and warnings about the rollback.
8. **What we change.** A checklist: done and to do. Each open item is a concrete action.
9. **Lessons for the classroom.** A numbered list. Each lesson: a general sentence in bold, valid beyond this case, plus one or two sentences tying it to the incident.

## Before publication or classroom use

- The author rereads and approves the report.
- Check again that there is no personal data and no usable security detail (secrets, internal endpoints, sensitive configuration).
- Open items stay visible.