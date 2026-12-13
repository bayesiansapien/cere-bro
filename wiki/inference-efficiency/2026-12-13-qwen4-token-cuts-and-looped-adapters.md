# Cutting thinking tokens on Qwen4-35B-A3B: trims, extra experts and looped layers

**TL;DR:** Four separate open-model posts attack the same cost: reasoning tokens. All are vendor or builder reported, none independently run. Sources: X posts (Lucebox, AgentSparko, crazyMLguy, Raschka, TheTuringPost). Raw: `raw/twitter/feed/2026-12-13-morning-ranked.json`.

| Claim | Number | Mechanism |
|---|---|---|
| LuceQwen4-35B-Fast | 2.62x faster, 50.6% fewer output tokens, 116/130 vs 117/130 solved | Trims self-doubting thinking chains, Apache 2.0, on one Radeon AI PRO R9700 |
| Router change | accuracy 68.6% to 74.8%, runtime -12% | Active experts raised from 8 to 16 with a scaling formula (no paper linked) |
| Looped Qwen adapter (24.4 MB) | 45.8 to 48.9% fewer thinking tokens, accuracy 82.6% vs 82.0%, about 9% faster | Reuses the middle 16 layers several times per token, base weights untouched |
| Inkling 2 Mini Base (Thinking Machines) | 26.4B looped MoE | 24 layers, middle 12 looped 3 times (48 passes), experts pruned 384 to 128, healed by distillation |

Raschka measured the loop's price on a DGX Spark with vLLM at 4,096 prompt tokens: 68.0 tok/s with 1 pass, 48.6 with 2, 37.8 with 3 (the default).

## Why it matters
More compute per token (loops, more experts) can reduce total cost because the model emits fewer tokens. That ties depth-for-length trades to [test-time compute allocation](test-time-compute-allocation.md) and [model pruning](model-pruning-sparsity.md) (Inkling's expert pruning plus distillation healing). Yesterday's looped-transformer thread (Raschka essay, [2026-12-12 digest](../daily-digest/2026-12/2026-12-12.md)) said looped depth helps but does not replace chain of thought. These numbers are consistent with that, but all are in-house.

**Research angle:** does per-token loop cost beat per-answer token savings at batch sizes above 1? Loops reuse weights but not KV, so KV cache per extra pass is the open serving question ([KV cache](kv-cache.md)).
