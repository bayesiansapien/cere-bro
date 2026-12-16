# Agents optimizing GPU code: Infrathon, Dragstrip and the speedup trap (2026-12-16)

**TL;DR.** Five results this window ask the same question: can coding agents make AI infrastructure faster, and how would you know? Infrathon says yes over long horizons (an agent took KV cache compression from a human design's 6.82x to 19.86x). Dragstrip and Gimlet's "Beyond Speedups" say pass rate and raw speedup both mislead. A Trainium paper puts a power law on how much in-context curriculum cuts search cost. StackEvolve adds acceptance gates for parallel agents editing live systems.

## Findings

- **Infrathon** ([2611.11995](https://arxiv.org/abs/2611.11995)): long-horizon AI-infrastructure optimization tasks, six models, 150 runs with 24-hour budgets, over 10,000 GPU-hours. 135 of 150 runs were still improving in the second half of the budget, and model rankings changed with evaluation length. Claude Opus 5.5 lifted mean KV-cache compression from 6.82x (the human-designed Quant-VideoGen codec) to 19.86x. Failure modes: task violations, unreliable testing, premature completion. Seen via [a feed post](https://x.com/LanceZPF1/status/2132670996884713798).
- **Dragstrip** ([2612.21036](https://arxiv.org/abs/2612.21036)): port 258 OpenMP C++ programs to CUDA, timed on an H100 including host work and transfers. Every task has a passing submission, but only 169 have one above 10x. The four best configurations pass 95 to 97% of tasks yet reach 10x on only 29 to 59%. Astra 6.2 passes one fewer task than Sol 6.1 but exceeds 10x on 153 tasks versus 74.
- **Beyond Speedups** ([2612.15895](https://arxiv.org/abs/2612.15895), Gimlet Labs, via DAIR): report kernels as a fraction of speed-of-light, not as speedup over a baseline. A fused Conv3D kernel was 4.6x faster than its bf16 baseline but reached 4% of speed-of-light, while GEMM and Conv2D kernels with 1.8 to 2.2x reached 70% and 42%. A pure precision search can match leading agents on KernelBench, which suggests loose tolerances inflate some results.
- **Agent Memory Scaling Laws for Trainium kernels** ([2612.04978](https://arxiv.org/abs/2612.04978)): with a formal verifier, search cost in output tokens follows an approximate power law with curriculum size. Curated curricula give about 2.9x fewer output tokens, and the lowest solve cost is 52% lower including curriculum prefill.
- **StackEvolve** ([2612.16914](https://arxiv.org/abs/2612.16914), via DAIR): parallel agents in isolated worktrees with a four-gate acceptance core (static checks, interleaved AB/BA benchmarking on one node, evidence-only review, whole-step rollback) on live RL trainers and inference servers.
- **DeepSeek** reports the same loop internally: V4.1-Flash-1214 scores 48.1% on its RSI-Infra set (41.5% before) and 65.3% pass on Ascend kernels (6.7% for V4-Pro), per [a feed summary](https://x.com/TheTuringPost/status/2133040840138256768).

## Relation to the wiki

- **Confirms** [the CUDA kernel safety audit (12-13)](../inference-efficiency/2026-12-13-cuda-kernel-safety-audit.md) and [TensorLean kernel verification (12-05)](../inference-efficiency/2026-12-05-tensorlean-gpu-kernel-verification.md): the field is converging on verifiers and hardware-grounded metrics for agent-written kernels.
- **N-of-a-kind (3):** Dragstrip, Beyond Speedups and the [Mini-Frontier-Lab result (12-14 digest)](../daily-digest/2026-12/2026-12-14.md) each say headline agent scores overstate usable capability.
- Concept pages: [GPU kernels](../hardware/gpu-kernels.md), [agent harness engineering](agent-harness-engineering.md), [KV cache](../inference-efficiency/kv-cache.md).
- **Research angle:** Infrathon's 19.86x is one task family against one human baseline. Does the gain survive a quality metric tied to downstream accuracy, and does it transfer across hardware?

Sources: [DAIR capture](../../raw/dair/2026-12-14-180253-dair-academy.md), [HF Dragstrip](../../raw/huggingface/2026-12-15-dragstrip-measuring-gpu-optimization-by-coding-agents-as-pas.md).
