---
source: farmer/huggingface
farmed: 2026-12-18T13:46:50.158634+05:30
arxiv_id: 2612.25958
url: https://huggingface.co/papers/2612.25958
arxiv_url: https://arxiv.org/abs/2612.25958
date: 2026-12-17
---

# Beyond Trial and Error: A Paradigm Shift toward Reliable Omni-Modal Video Generation

We introduce PixVerse-Omni, to the best of our knowledge, the world's first video model to natively generate 90-second videos at 2K resolution. A single backbone supports generation and editing from text, images, and multimodal references without task- or modality-based routing to separate specialist models. PixVerse Omni-One, our multimodal architecture, runs on the OmniCore computational engine. For spatiotemporal contexts exceeding one million tokens, Flow-Adaptive Sparse Attention controls which tokens exchange information, while Pix-MoE selects experts for each visual token. A dual-branch design preserves local detail and global coherence at up to 99% video attention sparsity. Progressive multimodal training improves compositional control, perceptual fidelity, and preference alignment. A co-designed inference stack integrates hardware-native sparse kernels, statistically calibrated NVFP4 expert execution, and overlapped sequence parallelism, reducing serving compute cost by approximately 60% relative to the full-precision baseline while maintaining audiovisual quality. PixVerse-Omni supports up to 40 shots with sub-second temporal control and accepts up to 30 images, 5 video clips, and 5 audio clips as references. These controls combine detailed instruction following, character and product consistency, text rendering, and joint audiovisual generation with multilingual speech for cinematic and commercial creation. On the December 15, 2026 Artificial Analysis leaderboards, PixVerse-Omni, listed as PixVerse V7, ranks first in both text-to-video tracks and in the top two across all four video tracks. We introduce V-Pitfalls to evaluate physical plausibility and causal event progression. PixVerse-Omni ranks first on all six V-Pitfalls dimensions under the three-judge aggregate and achieves the highest overall score in the reported RBench comparison.
