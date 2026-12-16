---
source: farmer/huggingface
farmed: 2026-12-16T10:35:25+05:30
arxiv_id: 2612.20174
url: https://huggingface.co/papers/2612.20174
arxiv_url: https://arxiv.org/abs/2612.20174
date: 2026-12-15
---

# MTVEdit-Bench: Benchmarking Editability and Audio-Visual Quality in Multi-Turn Video Editing

In multi-turn video editing, each edited clip becomes the input to the next edit. Even when individual edits succeed, brightness loss, visual artifacts, and audio distortion can accumulate until the clip is unsuitable for delivery. We use separate controls to probe how repeated variational autoencoder (VAE) reconstruction, unintended changes introduced by diffusion transformers, and lossy media transcoding contribute to this degradation. Even with direct latent handover, video and audio still drift when the model is instructed to leave the clip unchanged. Single-turn evaluations fail to capture this cumulative drift. We therefore introduce MTVEdit-Bench, which tracks editing success and audio-visual quality across 350 five- and ten-turn chains comprising 2,375 annotated edits, with still-image references on selected turns. To mitigate model-induced drift, we further propose MTVEdit, which trains video editing models on their own multi-turn rollouts. On-Policy Masked Distillation guides changes within the estimated edit region, while frequency-split supervision and an audio loss encourage preservation of the surrounding scene and soundtrack. We evaluate MTVEdit against MiniMax-H3 and H3-Pika on 20 five-second local visual editing chains from MTVEdit-Bench and all 200 chains from its companion set, MTVEdit-Bench-H3. Across both test sets and chain lengths, MTVEdit achieves the highest mean final scores for technical video quality, frame quality, and audio production quality. Compared with H3-Pika, it better preserves all three from the first edit to the last, with a trade-off in average editing success. The quality advantage persists even on chains where both models pass every turn.
