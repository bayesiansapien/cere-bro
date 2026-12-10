---
source: farmer/huggingface
farmed: 2026-12-10T10:48:47.507447+05:30
arxiv_id: 2612.01887
url: https://huggingface.co/papers/2612.01887
arxiv_url: https://arxiv.org/abs/2612.01887
date: 2026-12-09
---

# ReViSE: From Expert Intervention to Corrective Visual Supervision for Iterative Policy Improvement

To adapt pretrained vision-language-action (VLA) policies to new environments, self-improvement methods train on rollouts collected by the policies themselves. Successful rollouts tend to come from cases the policy can already handle, leaving little direct supervision for challenging cases where it repeatedly fails. Some methods address these failures by directly correcting action trajectories, often requiring expert intervention or repeated queries to external models. To reduce the cost of policy correction, we introduce Reflective Visual Supervision for Embodied Policies (ReViSE), an iterative framework that co-trains a VLA policy on corrective vision-language examples from its own failed rollouts. A frontier vision-language model diagnoses failed rollouts offline and guides the annotation of what to manipulate, how to approach it, and how to interact with it under the original instruction. We co-train the policy on corrective VQA generated from failed rollouts and on action data from successful and instruction-relabeled failed rollouts, improving the shared backbone for action prediction. On LIBERO-PRO, ReViSE improves over three rounds and surpasses the strongest baseline by 8.40% under task perturbations at the same rollout budget. On real-world retail tasks, three iterations of ReViSE raise the success rate by 11.73% over rejection sampling fine-tuning.
