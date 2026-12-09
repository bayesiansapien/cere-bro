---
source: farmer/huggingface
farmed: 2026-12-09T11:17:32.455064+05:30
arxiv_id: 2612.09015
url: https://huggingface.co/papers/2612.09015
arxiv_url: https://arxiv.org/abs/2612.09015
date: 2026-12-08
---

# JELLO: Learning to Loop Diffusion Transformers for Reward Alignment

Diffusion transformers (DiTs) generate images and videos by spending test-time compute on iterative denoising, yet execute each transformer block only once per denoising step. Recent work loops DiT blocks to increase effective depth without adding parameters, but relies on hand-crafted loop schedules at inference or requires training from scratch with fixed loops. Learning to loop a pretrained DiT poses a joint optimization problem: deciding which blocks to repeat, when, and how often, while adapting weights not trained to loop. We introduce JELLO (Jointly Evolving Loops via Lamarckian Optimization), which couples evolutionary search over loop schedules with lightweight adapter training, with offspring inheriting their parents' adapted weights. We use JELLO to align pretrained DiTs with human preference proxies, improving visual quality and reducing artifacts and compositional errors. Across five latent- and pixel-space backbones, JELLO improves preference scores and prompt following; on Scale-RAE DiT-9.8B, it outscores Loop Guidance on DPG-Bench (83.85 vs. 82.55) with 75% less inference compute. JELLO likewise outscores every test-time scaling (TTS) sampler on DPG-Bench with up to 5x less compute on four of five backbones. Learned schedules also compose with reward fine-tuning and test-time scaling, and transfer zero-shot to video generation on PixelUMM, establishing looping as a learnable axis of computation even in DiTs never trained to loop.
  Project website: https://jello-diffusion.github.io/
