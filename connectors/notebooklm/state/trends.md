# Cerebro weekly trend ledger

Bootstrapped 2026-12-02 (a Wednesday edition) so the next Sunday edition has a baseline. Counts are wiki summary pages tagged with each theme in `connectors/themes/tags.json`, grouped by calendar week (Monday start) of the page's filename date. A page can carry up to three themes. Sunday editions append one entry per week below the table with headline numbers and direction.

## Theme counts per week (summary pages)

| Week of | Pages | llm-routing | agent-routing | kv-eviction | kv-compression | kv-reuse | spec-decoding | quantization | distillation | gpu-kernels | accelerators | architectures | agent-cost | harness-eng | self-improving | agent-evals | context-compr | alignment-safety | compute-econ | memory-supply |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-10-19 | 65 | 1 | 3 | 3 | 1 | 2 | 5 | 4 | 5 | 4 | 4 | 9 | 6 | 4 | 2 | 5 | 4 | 5 | 9 | 2 |
| 2026-10-26 | 65 | 3 | 3 | 1 | 1 | 3 | 5 | 9 | 8 | 4 | 3 | 6 | 7 | 4 | 2 | 6 | 1 | 9 | 6 | 5 |
| 2026-11-02 | 55 | 4 | 4 | 3 | 2 | 1 | 4 | 2 | 3 | 5 | 4 | 3 | 5 | 3 | 1 | 6 | 2 | 6 | 10 | 2 |
| 2026-11-09 | 63 | 3 | 3 | 0 | 3 | 5 | 2 | 6 | 5 | 4 | 4 | 1 | 6 | 3 | 2 | 4 | 3 | 6 | 4 | 0 |
| 2026-11-16 | 69 | 1 | 2 | 2 | 2 | 6 | 6 | 5 | 6 | 7 | 7 | 13 | 11 | 8 | 5 | 8 | 0 | 5 | 4 | 1 |
| 2026-11-23 | 51 | 2 | 1 | 4 | 2 | 3 | 1 | 4 | 2 | 2 | 5 | 9 | 7 | 4 | 2 | 7 | 3 | 8 | 4 | 1 |
| 2026-11-30 (partial, to 12-02) | 8 | 0 | 1 | 1 | 1 | 0 | 1 | 1 | 1 | 0 | 1 | 2 | 1 | 0 | 2 | 0 | 1 | 1 | 0 | 0 |

Caveats: the week of 11-23 includes US Thanksgiving (thin feeds 11-26 to 11-28) and has no digests for 11-29; the week of 11-30 has only the 12-02 digest so far (11-30 and 12-01 were folded into it).

## Notes for the first Sunday entry (2026-12-06)

- **Architectures** peaked at 13 pages the week of 11-16 (looped models, hybrids) and held at 9 the week of 11-23. LoopTitan (12-02) is the first matched control in that run; track whether loop papers keep coming after it.
- **Agent cost** rose from 5 to 7 pages a week in early November to 11 the week of 11-16 and 7 the week of 11-23 (Delegent, NVIDIA context API, equal-budget ladder).
- **KV reuse** went from 1 page (week of 11-02) to 6 (week of 11-16) and 3 (week of 11-23).
- **Accelerators** held at 4 to 7 a week; decode-specific silicon (Trainium3SR, NVIDIA x Cerebras, Groq 3 LPX) first appears the week of 11-30.
- **Explicit LLM-routing pages** stay low (1 to 4 a week) even as routing appears inside agent-cost pages; the tagger files in-trajectory delegation under agent-cost and agent-routing.
- Prediction scorecard at bootstrap (2026-12-02): 0 confirmed, 1 partial, 0 contradicted, 3 expired, 6 aired predictions open, plus 4 new.
