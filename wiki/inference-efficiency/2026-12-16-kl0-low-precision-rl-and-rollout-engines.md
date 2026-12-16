# KL0, low-precision RL and rollout engines (2026-12-16)

**TL;DR.** Reinforcement learning for LLMs samples with one engine (vLLM, SGLang, TensorRT-LLM) and trains with another, so the "on-policy" assumption quietly fails in the last bits. Thinking Machines' Tinker now trains with bitwise-identical log-probabilities between trainer and sampler ("KL0") at negligible throughput cost. A companion paper shows stochastic rounding lets RL post-training run end to end in 4-bit and 8-bit formats. NVIDIA's MLPerf entry shows rollout decode, not the trainer, dominates RL wall-clock time.

## KL0

- Source thread: [@vtaohu](https://x.com/vtaohu/status/2132801665224835342), summarizing Thinking Machines' announcement ([@soumithchintala](https://x.com/soumithchintala/status/2132632977708593625)). The thread's reasoning: per-token KL of 0.001 compounds to 0.128 over 128 tokens and about 32 over 32K tokens. MoE models can even route the same token to different experts when numerics differ.
- NVIDIA and Inferact's REINFORCE Zero experiment (as reported in the thread): asynchronous RL on DeepSeek-R1-Distill-Qwen-1.5B reached 48.80% average pass@1 at step 6,000 with aligned operators versus 45.32% with ordinary kernels plus importance sampling, against 48.91% for a synchronous control. With ordinary kernels the filtered share of responses grew from 0.05% to 24.48%. With aligned kernels nothing needed filtering over 20,000 steps.
- Thinking Machines also says exact zero error exposed real bugs: a cache read/write conflict, a FlashAttention sliding window that looked one token too far, an extra BF16 truncation at the output layer, and weight-loading precision errors. These claims are secondhand and not yet in a paper.

## Stochastic rounding ([2612.18291](https://arxiv.org/abs/2612.18291))

- Problem: trainers keep full-precision master weights while serving engines hold 4-bit weights. Under round-to-nearest, small RL updates vanish at 4 bits, so the served weights never change.
- Fix: stochastic rounding at each weight sync, one changed step in existing RL frameworks.
- Result: RL on Inkling 2 Mini (26B, released in NVFP4 and MXFP8) on agentic terminal tasks matches 16-bit training on held-out tasks, with 2.75x less rollout weight memory and about 2x faster decode.

## Rollout is the bottleneck ([NVIDIA](https://developer.nvidia.com/blog/nvidia-tensorrt-llm-delivers-fastest-mlperf-v6-1-rl-training-on-nvidia-vera-rubin/))

- MLPerf Training v6.1 GRPO on Qwen3.5 397B: Vera Rubin with TensorRT LLM as rollout engine hit 28.47 minutes at 56 GPUs and 24.82 minutes at 64 GPUs (Nebius).
- In the 64-GPU setup a rollout takes about 140 s, decode is over half of it and tools about 5%. The trainer waits for 512 trajectories per step, so generating faster than the trainer needs gains nothing.

## NexTron ([2612.20313](https://arxiv.org/abs/2612.20313))

- Keeps model state in host RAM and only the working set in HBM. Up to 54.9% MFU on H100, 97.5% linear scaling to 224 GPUs on MoE, and full-parameter training of the 2.8T Kimi-K3.1-Pro at 1M context. Claims 1.13 to 6.6x the per-GPU throughput of Megatron Bridge. Vendor report, single source.

## Relation to the wiki

- **Confirms** the [quantization](quantization.md) thread that low-precision formats are moving from inference-only to training loops (see [QWER three-bit reasoning, 12-07](2026-12-07-qwer-three-bit-reasoning.md)).
- **New angle:** many RL stabilizers (clipping, importance sampling, token or sequence filtering, MoE routing replay) may compensate for kernel mismatch, not for RL itself. KL0 makes that testable.
- Related: [GPU kernels](../hardware/gpu-kernels.md).

Sources: [feed capture](../../raw/twitter/feed/2026-12-15-evening-230005-ranked.json), [labs](../../raw/labs/2026-12-15-012722-labs.md), [HF](../../raw/huggingface/2026-12-15-stochastic-rounding-enables-end-to-end-low-precision-asynchron.md).
