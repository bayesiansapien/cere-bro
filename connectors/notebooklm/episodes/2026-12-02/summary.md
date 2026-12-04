# Continuity run summary, Wednesday 2026-12-02

## Files written
- `episodes/2026-12-02/continuity_brief.md` (upload first)
- `episodes/2026-12-02/episode_brief.md` (main source, 9 threads, closes with 4 predictions)
- `episodes/2026-12-02/notebooklm_instructions.txt`
- `state/predictions.md`, `state/threads.md`, `state/production_notes.md`, `state/trends.md`

## Bootstrapped
- All four state files were missing (the `state/` dir was empty).
- Predictions: 10 host-spoken predictions from the 11-18, 11-22 and 11-25 transcripts, recorded as spoken, plus 7 digest-only Looking Ahead items from 11-23 to 11-25, marked "not aired".
- Threads: 10 threads built from the transcripts and digests.
- Trends: weekly theme counts from `tags.json` (weeks of 10-19 to 11-30). This is a Wednesday edition, so it is a baseline for Sunday, not a full macro entry.

## Predictions resolved this edition
| ID | Claim | Status |
|---|---|---|
| P-2026-11-22-01 | vLLM/SGLang ship cross-model KV sharing by 11-27 | EXPIRED |
| P-2026-11-22-02 | Chinese lab announces an Ascend-only training run by 11-25 | EXPIRED |
| P-2026-11-22-03 | Open tool translates the Lean Riemann proof to human math by 11-29 | PARTIAL (one mathematician's 1,200-page version, single X post; proof compressed to about 76K lines) |
| P-2026-11-22-04 | A cloud raises H100 hourly rates by 11-27 | EXPIRED |

- Still open, no signal: P-2026-11-18-01, -02, -03 and P-2026-11-25-01, -02, -03.
- Counter-lean on P-2026-11-18-03: the 12-02 digest reports falling GPU rental rates. Not scored as CONTRADICTED because no H100 lease number was given.

## New predictions
- **P-2026-12-02-01:** a looped-model paper or card reports a matched non-looped control by 2026-12-16.
- **P-2026-12-02-02:** an agent context-management paper reports cost per task alongside its cache-hit rate by 2026-12-13.
- **P-2026-12-02-03:** a second cloud announces a decode-only or SRAM tier with separate pricing by 2027-01-31.
- **P-2026-12-02-04:** a coding-agent product documents small or local model delegation with a cost cut by 2027-01-13.

## Gaps and calls made
- **No 11-29 Sunday episode.** It was promised on air on 11-25 but is not in `episodes/`. This edition looks back to Wednesday 11-25. The instructions ask the hosts to say so in one line.
- **No digests or Media Zones for 11-29, 11-30 and 12-01.** The 12-02 digest folds them in. The X feed was down from the evening of 11-29 and recovered in one catch-up capture.
- **Source gaps:** Reddit is empty for the whole window (OAuth). There were no saved bookmarks and LinkedIn returned nothing.
- **The 11-25 episode had no brief.** It was reconciled against the 11-23 to 11-25 digests. The hosts shortened two horizons to 30 days, and the ledger uses their spoken versions.
- **Name garbles and a transcript artifact are logged in `production_notes.md`.** The transcript ends with "We'll see you on Sunday" repeated about 20 times, which is likely a whisper loop.
- **Theme tags:** `agent-routing` and `llm-routing` undercount routing work. Delegent and Measure Then Revise are mostly tagged agent-cost.
