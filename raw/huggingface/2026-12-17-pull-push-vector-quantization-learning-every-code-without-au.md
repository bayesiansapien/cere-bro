---
source: farmer/huggingface
farmed: 2026-12-18T13:46:50.159033+05:30
arxiv_id: 2612.21769
url: https://huggingface.co/papers/2612.21769
arxiv_url: https://arxiv.org/abs/2612.21769
date: 2026-12-17
---

# Pull-Push Vector Quantization: Learning Every Code without Auxiliary Losses

Autoregressive (AR) image generators represent images as sequences of discrete tokens produced by a vector-quantized (VQ) tokenizer. Its nearest-code assignment passes no gradient to the codebook, so training requires auxiliary codebook and commitment losses that pull codes and encoder features toward each other. However, these losses minimize a distance in the encoder space, not the reconstruction loss. We find that the codebook loss gradient is poorly aligned with its reconstruction gradient, while the commitment loss gradient opposes it for most encoder features. We propose Pull-Push Vector Quantization (PPVQ), which passes the reconstruction gradient to every code through a Gaussian kernel on its distance to the encoder feature. The gradient pulls a code toward the encoder feature when selecting that code would lower the loss and pushes it away otherwise. This pull-push gradient replaces the auxiliary losses, so PPVQ trains the whole tokenizer with the reconstruction loss alone and keeps every code in use. On ImageNet 256times256, replacing only the quantizer of FVQ and IBQ with PPVQ lowers rFID at every codebook size we test, and class-conditional AR models trained on PPVQ tokens reach lower gFID. When the tokenizer and the generator are trained jointly with GEAR, PPVQ lowers gFID by 18-30% relative to IBQ. Overall, PPVQ offers a way to train VQ tokenizers in which the reconstruction loss is the only training signal for every code.
