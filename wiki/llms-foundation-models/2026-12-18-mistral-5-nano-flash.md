# Mistral 5 Nano and Flash (preview open weights)

**TL;DR.** Mistral released two open-weight mixture-of-experts (MoE, where each token uses only a few expert sub-networks) models, jointly pretrained with NVIDIA through the Nemotron Coalition. Nano has 95.2B total and 6.7B active parameters and fits on one H100 or H200 in FP8. Flash has 422.1B total and 24.1B active. Both take text and image input, offer a 1M-token context, and have low, high and max reasoning effort per request. Source: [Nano card](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview), [Flash card](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview). Raw: `raw/labs/2026-12-17-230217-labs.md`.

## Key numbers (Mistral's own card, Artificial Analysis Intelligence Index v5.0.2)

- Nano at max effort scores 35.7, against 30.7 for Inkling 2 Small (594B total, 17B active), 28.2 for Qwen3.8-Flash-Next (125B, 6B active) and 24.7 for Qwen4 35B A3B.
- Nano leads on Terminal-Bench 4.1 (32.8 vs 24.2 best peer) and AutomationBench (70.2) and has the best non-hallucination score (82.4). It trails on raw knowledge (AA-Omniscience accuracy 19.7 vs 33.8 for Inkling 2 Small).
- Precision is MXFP4 for Nano. Flash needs 8xH100, 4xH200, 2xB200 or 2xB300.
- OpenRouter lists both at 50% off through December 31 (newsletter, 12-18).

## Why it matters

- Cost axis: 6.7B active parameters is the serving cost, and one GPU is the deployment unit. This is the sparse-active-parameter bet that the [quantization](../inference-efficiency/quantization.md) and [MoE efficiency](../inference-efficiency/kv-cache.md) pages track.
- Builds on the 12-17 Pragmatic Engineer data that open models hit 31% of Vercel spend, up from 3% in May. A one-GPU frontier-class model strengthens that migration. It is also exposed to the TRACE bill (KYC for open-model downloads) discussed in the digest.
- Caveat: all benchmarks are vendor-reported and the Qwen comparison counts parameters differently (Qwen totals exclude large n-gram embedding tables).

## Research angle

How much of Nano's lead is architecture and how much is the agentic post-training? The card gives no ablation. A KV-cache-per-token figure at 1M context would show whether the single-GPU claim holds at long context.
