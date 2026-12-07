# Agent incident reports

Blameless postmortems of incidents in small AI agents and services that Francesco Marinoni Moretto runs in production. They are written as case studies for teaching, and they are the cases behind the technical note *Verification Lease: renewing an AI agent's authority only with fresh proof of correct work* (2026), https://doi.org/10.5281/zenodo.24861450. Earlier drafts of the note were titled *The Dead Agent Switch*.

Each report follows the same structure (see [STANDARD.md](STANDARD.md)): summary, impact, timeline, diagnosis with the wrong hypotheses, cause, repeatability and choice of fix, fix and verification, what we change, lessons for the classroom.

| Closed | Report | What happened |
| --- | --- | --- |
| 2026-12-05 | [The changelog watcher piled up fifty pull requests](reports/2026-12-05_changelog-watcher-pr-pileup.md) | A daily watcher opened a review pull request every day for 51 days and none was merged; the public changelog stayed stale while every run was green. |
| 2026-12-04 | [Near miss: the agent miscopied an email address](reports/2026-12-04_miscopied-address.md) | The new reading model dropped two letters from an address; a verbatim check blocked the send. Addresses are now always copied by code, not by the model. |
| 2026-12-02 | [Dedicated-copy agent outage](reports/2026-12-02_dedicated-copy-agent-outage.md) | For up to 8 days the agent read no command at all: the model provider changed how it served structured-output requests, with no change in the agent's code. |
| 2026-12-02 | [ArXiParse: stalled deploys and broken Enhance](reports/2026-12-02_arxiparse-stalled-deploys-broken-enhance.md) | For about 26 hours no update reached production because a hosting domain had expired; once deploys resumed, a pinned library rejected a parameter. |

## Conventions

- Times are Italian time (CET).
- No personal data: external people appear as roles; example addresses are made up.
- `CC-nnn` codes are internal change orders. Commit hashes refer to private repositories.
- Open items in "What we change" are left visible: they are part of the case.
- The original reports are kept in Italian and English; this repository publishes the English versions.

## Licence and citation

Text licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). To cite, see [CITATION.cff](CITATION.cff).

Author: Francesco Marinoni Moretto, independent researcher, Milan. ORCID [0009-0004-0096-4712](https://orcid.org/0009-0004-0096-4712).