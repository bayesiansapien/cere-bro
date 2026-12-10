---
source: farmer/huggingface
farmed: 2026-12-10T10:48:47.507447+05:30
arxiv_id: 2612.02194
url: https://huggingface.co/papers/2612.02194
arxiv_url: https://arxiv.org/abs/2612.02194
date: 2026-12-09
---

# ReDexT: Training Diversity Improves Residual Policy Generalization for Dexterous Retargeting

Dexterous retargeting requires robot hands to reproduce human manipulation despite differences in hand morphology and contact geometry. Kinematic mappings provide robot commands, but preserving the demonstrated object motion often requires further optimization for each trajectory. We present ReDexT, a shared residual policy that adjusts these commands using the execution state and reference motion. Our training combines control augmentation with broader motion coverage to improve generalization to new trajectories. We first perturb successful optimized control sequences while retaining their motion targets, then expand training to additional trajectories using inverse-kinematics commands. On 256 benchmark cases in single-hand simulation, ReDexT achieves 56.12% zero-shot success, compared with 51.72% for ManipTrans and 49.87% for SPIDER. Adapting one policy on the evaluated targets raises success to 81.38% after 10k updates. Single-trajectory adaptation raises unseen-object success from 28.25% to 60.45% in 7.3 minutes per trajectory on average. Ablations identify control augmentation and motion coverage as the main contributors to zero-shot performance. Separately trained policies extend the procedure to four additional robot hands. Project page: https://aim-uofa.github.io/ReDexT/.
