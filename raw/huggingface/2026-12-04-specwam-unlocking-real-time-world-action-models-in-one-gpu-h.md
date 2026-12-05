---
source: farmer/huggingface
farmed: 2026-12-05T06:06:37.830273+00:00
arxiv_id: 2612.05210
url: https://huggingface.co/papers/2612.05210
arxiv_url: https://arxiv.org/abs/2612.05210
date: 2026-12-04
---

# SpecWAM: Unlocking Real-Time World Action Models in One GPU-Hour with Draft-and-Correct Decoding

In world action models (WAMs) with cached video features, an action expert still generates each action chunk with ten sequential denoising steps, which dominate the inference time. Speculative decoding reduces this cost by letting a cheap draft propose the chunk and the original model, i.e., the teacher, verify it. However, it treats the draft and the teacher as alternatives, ignoring that an accepted draft can still be improved and that a rejected one still carries useful information. To tackle this, we present SpecWAM, a draft-and-correct framework in which the draft and the frozen teacher produce every executed chunk together. A cache-aware draft student reads the teacher's cache and drafts the whole chunk in one pass. An in-batch check-and-redraw then noises the draft to a low and a high level and takes one teacher step on each in a single batched call: the low-noise copy corrects an accepted draft, and the high-noise copy redraws a rejected one. Only 3.3M LoRA parameters are trained, and training takes less than one GPU-hour, over 180times less than reported for one-step students. With the same draft, SpecWAM outperforms speculative decoding by 18.84\% on RoboTwin 2.0, while using one teacher call instead of 2.70. Built upon two cached-video WAMs, it performs on par with its ten-step teachers on RoboTwin 2.0 and LIBERO, and zero-shot on LIBERO-Plus. With a bit-invariant execution engine, it further runs up to 23.7times faster than the official teacher.
