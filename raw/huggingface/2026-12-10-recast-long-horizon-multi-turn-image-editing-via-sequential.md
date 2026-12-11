---
source: farmer/huggingface
farmed: 2026-12-11T13:30:36.237715+05:30
arxiv_id: 2612.14085
url: https://huggingface.co/papers/2612.14085
arxiv_url: https://arxiv.org/abs/2612.14085
date: 2026-12-10
---

# ReCAST: Long-Horizon Multi-Turn Image Editing via Sequential Resampling

Multi-turn image editing requires each new edit to follow its instruction while preserving earlier modifications and unrelated image content. However, unintended changes can accumulate as models repeatedly edit their own outputs, leading to progressive visual drift over long editing sequences. We introduce ReCAST, which combines high-fidelity multi-turn editing trajectories with sequential resampling to address this challenge. We construct a dataset of up to 10-turn editing trajectories from real-world images, combining pixel-preserving local edits with quality-verified global transformations across general-purpose and goal-oriented tasks to provide reliable reference supervision. We then propose a supervised training strategy that sequentially resamples reference latents, conditioned on the original image, previously resampled state, and the corresponding editing instruction, exposing the model to accumulated generation imperfections while keeping training states anchored to verified references. On EdiVal-Bench, ReCAST achieves an Overall score of 76.8%, outperforming leading closed-source models, including Nano Banana 2 (75.6%). Over 20 editing turns, ReCAST improves instruction following from 46.8% to 79.4% while reducing background LPIPS by 47.3% compared with pretrained FLUX.3 Klein Base.
