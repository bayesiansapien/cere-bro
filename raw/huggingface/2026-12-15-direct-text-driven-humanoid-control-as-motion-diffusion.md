---
source: farmer/huggingface
farmed: 2026-12-16T10:35:25+05:30
arxiv_id: 2612.22772
url: https://huggingface.co/papers/2612.22772
arxiv_url: https://arxiv.org/abs/2612.22772
date: 2026-12-15
---

# Direct Text-Driven Humanoid Control as Motion Diffusion

Text-driven humanoid control either pairs a kinematic motion generator with a separate tracking policy or trains a direct action-space policy via teacher imitation. Both paradigms still rely on a separately trained tracker, incurring heavy compute and semantic degradation when plans cannot be tracked, or imitation errors that guarantee neither physical stability nor text alignment. We eliminate the separate tracking policy with DIRECT, training a direct text-driven humanoid controller in motion space as a motion diffusion model. Combining a denoising Transformer, a closed-loop proprioceptive action head, and a SuperMimic-style differentiable world model into one composite denoiser allows closed-loop actions to be learned implicitly without tracking teachers or action demonstrations. Operating in motion space further unlocks training and post-training in a pretrained motion representation space: frozen text-to-motion retrieval (TMR) perceptual and text-alignment supervision accelerates convergence by 3x in motion quality (FID) and over 5x in text alignment, while extending Representation Distribution Matching (RDM) to the motion domain enables teacher-free post-training for direct one-step generation from text. In practice, DIRECT cuts training compute by over 1,000x relative to two-stage pipelines while supporting both fast generation and zero-shot tracking. On BONES-SEED, one-step DIRECT substantially outperforms UniPhys and surpasses KIMODO + SONIC across train-only (156.6 vs. 205.4 FID; 72.7% vs. 58.5% whole-set R@3) and held-out evaluators (92.0% vs. 88.3% full-data and 87.3% vs. 86.2% test-only R@3). DIRECT also deploys zero-shot on a real Unitree G1 and extends to the physics-based SOMA character, while the zero-noise base model achieves 99.3% zero-shot tracking success with lower local pose error than SONIC (21.0 vs. 28.7 mm MPJPE).
