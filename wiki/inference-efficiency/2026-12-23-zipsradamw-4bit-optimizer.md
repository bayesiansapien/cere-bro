# ZipSRAdamW: 4-bit AdamW with no full-precision master copy (2612.32866)

**TL;DR.** Most low-bit optimizers still keep a full-precision copy of the weights. ZipSRAdamW deletes it and relies on unbiased stochastic rounding, so persistent training state falls to 3.10 to 3.70 bytes per parameter, against 12.0 for FP32 AdamW.

## Key points
- Optimizer state is 4-bit. 2D weights live in BF16 with stochastic rounding, which rounds up or down at random so errors cancel on average. Embeddings and norms stay FP32.
- Other 4-bit optimizers mostly need 4.51 to 5.52 bytes per parameter.
- Optimizer step is 1.65 to 2.68x faster than fused AdamW on an RTX PRO 6000 Blackwell (124M to 3.48B), and 4.73 to 14.3x faster than torchao 4-bit.
- A 3.48B model trains inside 24 GB. A 6.74B model does with CPU offload.

## Gaps
Single author, single GPU or node. No global gradient clipping in step-in-backward mode. At 124M, LAMBADA perplexity is worse (115.15 against 109.22).

## Relation to prior wiki
Training-side companion to the [quantization](quantization.md) page, which is mostly about inference. Kurate lists it at cs.LG #6, but every Kurate score was identical this window, so that rank carries no information.

## Source
[arXiv 2612.32866](https://arxiv.org/abs/2612.32866) · raw: HuggingFace daily papers, `raw/huggingface/2026-12-23-zipsradamw-masterless-4-bit-adamw-via-emb32-ln32-protection.md`
