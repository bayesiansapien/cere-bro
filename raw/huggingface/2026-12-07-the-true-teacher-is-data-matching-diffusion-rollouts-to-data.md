---
source: farmer/huggingface
farmed: 2026-12-08T05:31:42.040165+00:00
arxiv_id: 2612.05783
url: https://huggingface.co/papers/2612.05783
arxiv_url: https://arxiv.org/abs/2612.05783
date: 2026-12-07
---

# The True Teacher Is Data: Matching Diffusion Rollouts to Data Distributions

Diffusion post-training typically relies on teacher scores or intermediate predictions, which are inaccessible for black-box generators and constrain the student to the teacher's distribution. Direct fine-tuning supervises forward-noised data, leaving the model's sampling states unsupervised. We propose Data-aligned Rollout Distribution Matching (DaRo), with supervision signals derived solely from target images. DaRo constructs a distribution corridor by matching rollout-state distributions at each step to those of target images noised to the same level. It measures energy distance between token feature distributions from a frozen visual encoder to encourage mode coverage. Each loss updates only the step that produced the corresponding state, avoiding backpropagation through the full rollout. Across Qwen-Image, Z-Image and HunyuanImage-3.0, DaRo consistently improves image quality over teacher-based and reward-based post-training baselines, shifts the output distribution toward the target data, and preserves substantially more sample diversity than existing few-step models. The code and project page are available at: https://baojudezeze.github.io/DaRo/
