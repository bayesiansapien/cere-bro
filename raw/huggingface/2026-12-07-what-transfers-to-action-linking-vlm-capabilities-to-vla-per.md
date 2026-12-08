---
source: farmer/huggingface
farmed: 2026-12-08T05:31:42.042422+00:00
arxiv_id: 2612.05699
url: https://huggingface.co/papers/2612.05699
arxiv_url: https://arxiv.org/abs/2612.05699
date: 2026-12-07
---

# What Transfers to Action: Linking VLM Capabilities to VLA Performance

Robotic manipulation requires generalization across diverse tasks, objects, and scenes. To develop policies that generalize across these settings, researchers have sought to leverage world priors learned by vision-language models (VLMs) during pretraining, giving rise to the vision-language-action (VLA) paradigm. This raises two questions: Does stronger VLM performance correlate with better VLA performance? Do VLM capabilities persist through adaptation to influence action predictions? To answer these questions, we introduce VLM-VLA, a systematic study framework that connects VLM capabilities to downstream VLA performance. It comprises VLM-VLA-Bench, a benchmark for manipulation-relevant VLM capabilities, and VLM-VLA-Analysis, which combines correlation and intervention analyses. We evaluate VLMs' manipulation-relevant capabilities using our benchmark and train VLA policies with these models as backbones. We find that higher VLM scores can correspond to higher closed-loop success rates, suggesting that benchmark performance can help predict downstream VLA performance. To investigate the underlying mechanism, we use activation patching to show that counterfactual backbone features shift VLA action predictions toward their counterfactual counterparts. Moreover, a simple linear map from VLM channel locations associated with the selected capabilities partially predicts the locations of action-sensitive VLA channels. Together, our findings link VLM capabilities to downstream VLA performance and suggest that these capabilities persist through adaptation to shape action predictions.
