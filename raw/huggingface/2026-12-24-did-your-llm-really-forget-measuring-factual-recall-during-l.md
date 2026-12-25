---
source: farmer/huggingface
farmed: 2026-12-25T18:53:22+05:30
arxiv_id: 2612.38888
url: https://huggingface.co/papers/2612.38888
arxiv_url: https://arxiv.org/abs/2612.38888
date: 2026-12-24
---

# Did Your LLM Really Forget? Measuring Factual Recall During LLM Post-Training

Post-training shapes LLM behavior, e.g., by aligning models with user preferences and scaling test-time compute through long reasoning trajectories. While post-training rarely teaches models new facts about the world, it might induce forgetting of factual knowledge acquired during pretraining. Previous studies of this phenomenon either rely on aggregate measures that mask individual facts or compare only two checkpoints. We propose a different way to approach this problem, investigating how the probability of recalling individual facts is altered across the entire post-training trajectory. Using repeated rollouts across intermediate checkpoints, we show that individual facts' recall probabilities fluctuate substantially during post-training, repeatedly increasing and decreasing even when aggregate accuracy remains relatively stable. Although changes in the underlying probability of recalling each fact largely explain the magnitude of these fluctuations, sampling variability alone produces a large share of disappearances and reappearances. Thus, we show that prior methods can substantially overestimate persistent knowledge loss. Finally, we derive a certified lower bound on factual knowledge loss, measured in bits. We show that our metric is more consistent than existing ones and can be easily extended to account for recall fluctuations.
