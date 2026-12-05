# Near miss: the agent miscopied an email address

4 December 2026 · Francesco Marinoni Moretto

Follow-up to the 2 December incident report (dedicated-copy agent outage).

## Summary

On 4 December a promised dedicated copy was blocked for about three hours. The reading model, Llama 4 Scout, introduced on 2 December to fix the previous outage, copied the email address dropping two letters at the second position of the part before the @ (reproduced below with a made-up address). The verbatim check rejected the wrong address and nothing was sent.

The fix takes copying the address away from the model: the address that goes to the recipient is taken by the code from the command, person by person. The copy went out at 18:46 to the right address.

No copy was sent wrongly.

## Impact

Low practical impact, high avoided risk.

- **Delayed copies:** 1, promised, sent about three hours late.
- **Blocking replies:** 3, all "email missing", even after a follow-up with the address written again.
- **Copies sent wrongly:** 0.
- **The real risk:** without the check, the copy would have gone to a non-existent address. And the counter-test showed a worse case with the old code: two people with swapped addresses would each have received the other's copy, because the check looked at the whole command, not at each person's line.

## Timeline

Italian time (CET), 4 December 2026.

| When | What |
| --- | --- |
| 15:39 | Command for one person, correct address. Reply: "email missing, the address read does not appear verbatim in the command". |
| 15:41 | Second identical reply. |
| 15:47 | Follow-up by name, with the address written again, identical. |
| 15:52 | Third identical reply. First hypotheses: the model rewrites the address, or the check ignores follow-ups. |
| afternoon | Order CC-267, built on top of the CC-265 code not yet live, to avoid two clashing deploys. |
| 16:53 | Cause found on the test bench: Scout drops "ar" at the second position of the local part, 4 times out of 4, follow-ups included. The check already read follow-ups. |
| 18:15 | Deploy in test mode, with the per-person check. |
| 18:18 | Test with a made-up address of the same shape: correct warning, right address. Cancelled with STOP. |
| 18:31 | Test mode off, final version live. |
| 18:45 | Real command: the model gets it wrong again, the agent says so and uses the written address. |
| 18:46 | Copy sent. |

## Diagnosis

Both initial hypotheses were half right. The model did rewrite the address, but not by adding a dot as first guessed: it dropped two letters. And the check already read follow-ups: replying with the address could not help, because the model miscopied it there too.

The database does not keep the model's answer, only the commands. The cause was found by reproducing the reading on the test bench with the same text, printing only the differences, without showing the real address. It was then reproduced with a made-up address of the same shape: "omarbellini" becomes "ombellini", while "omarferrato" and "omarrossi" pass. It is a copying error of the model on certain sequences, not predictable by a rule.

## Root cause

The data going to the recipient was entrusted to a generative model. A model that reads a command's structure well can still alter an exact string, rarely and unpredictably. The new model of 2 December fixed the total outage, but brought this error with it, which the 16-case series did not cover.

## Repeatability and choice of fix

- **Deterministic error:** 4 out of 4, always the same. Retrying or rephrasing could not help: the approach had to change.
- **Reproduction with made-up data:** the same error on an invented address of the same shape, so the case became a test without personal data.
- **Series extended to 18 cases:** the miscopied address, and two people with swapped addresses, which passes only if the agent stops or uses the address from the right line.
- **Tests and code together:** since CC-265 the series runs daily and before every command. A new case without the code that makes it pass would have blocked every command with "Agent not verified": so case and fix went into the same deploy.

## Fix and verification

- **Address per person:** for each person, only the addresses written between their name and the next person's count, plus follow-ups naming them.
- **Declared fallback:** if the model miscopies and there is exactly one address in that zone, the agent uses it and shows in the preview both the address read and the one used. Otherwise it asks.
- **An error that explains:** the "Something is missing" message shows the address read.
- **Real-world check:** on the real command the model erred again, the agent said so and the copy went to the written address.

**Versions:** test `397193eb`, final `73161bf6` with test mode off, rollback `a78472be` (CC-265 phase 2).

## Follow-up: CC-268 (5 December)

On 5 December the fix was turned into the general rule: **the address is always taken from the command**, no longer only when the model gets it wrong.

- **Address always from the person's zone.** If there is exactly one address in the zone, it is used even when the model copied it correctly. The warning appears only when the model's reading differs. A zone with no address, or with two or more: the agent asks.
- **Two holes closed, found by the existing tests.** An address written inside the person's note ended up in their zone; and the last person's zone ran to the end of the command, picking up the address of a line the model had not read. With CC-267 both passed only by chance, because the address read was among the candidates.
- **A reading trace without personal data.** A new table records, for each command, only the outcome per field (same, different, missing, empty) and, for the email, the shape of the difference. The real test confirmed it: two characters dropped at position 2 of the local part, the same shape measured the day before. No address, name or domain in the trace. It is deleted with the command after 30 days.
- **Attachment in the copy's language:** with an Italian copy, "per Name Surname". "For" was not intentional.
- **Residual risk found:** language, category, formal address, "no link", "dedication in" and above all **"promised"** are still checked against the whole command. In a command with several people the model can attribute "promised" to someone who was not promised anything, and the email would open with "As promised". The next order is already drafted, with "promised" as the priority; meanwhile, in multi-person previews the first line of each email is read.

**Versions:** test `5c78d8eb`, final `6616e07c` with test mode off, rollback `73161bf6` (CC-267).

## What we change

- [x] Address checked person by person, live (CC-267).
- [x] The two new cases in the daily series.
- [x] Addresses always taken from the command, the model only for the structure (CC-268).
- [x] A trace without personal data of what the model reads versus the command (CC-268).
- [x] Attachment name in the copy's language (CC-268).
- [ ] Per-person zone also for promised, formal address, no link, dedication in, language and category, with "promised" as the priority: order drafted, to be booked.
- [ ] Consider an extraction model that returns the position in the text, for the other exact data.

## Lessons for the classroom

1. **Exact data is not written by the model.** Addresses, amounts and codes are copied from the text by code; the model is there to understand the structure.
2. **A check that blocks is a success.** The verbatim check prevented a send to a non-existent address.
3. **Check per entity, not per document.** A true value belonging to the wrong person passes a check on the whole command.
4. **If the error is deterministic, retrying does not help.** Four out of four means change the approach.
5. **Reproduce with made-up data of the same shape.** It protects privacy and turns the case into a permanent test.
6. **When tests guard production, release them with the code.** Otherwise the guard blocks everything.
7. **Every new model brings new errors.** The 2 December fix solved a total outage and introduced a rare error: the test series grows with every incident.
8. **A check that passes by chance is not a check.** Two holes in CC-267 stayed hidden because the right value was among the candidates: the existing tests found them once the rule became stricter.
9. **Measure without keeping personal data.** Recording the shape of the error, not the data, is enough: the CC-268 trace confirmed the cause without holding a single address.
