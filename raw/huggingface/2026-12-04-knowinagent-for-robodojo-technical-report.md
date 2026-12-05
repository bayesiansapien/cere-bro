---
source: farmer/huggingface
farmed: 2026-12-05T06:06:37.830273+00:00
arxiv_id: 2612.01893
url: https://huggingface.co/papers/2612.01893
arxiv_url: https://arxiv.org/abs/2612.01893
date: 2026-12-04
---

# KnowinAgent-for-RoboDojo Technical Report

We present KnowinAgent-for-RoboDojo (KARD), an embodied-agent harness for bimanual manipulation built around a fixed vision-language model (VLM) without demonstrations or weight updates. A coding agent controls both arms through short Python programs with immediate outcome checks, delegating fine contact alignment to a local agent under explicit step and motion limits. During scored practice, the agent edits instructions and Python helpers through interaction; cross-run review removes scene-specific coordinates and angles before freezing the skill for testing. At test time, active wrist views and calibrated 3D tools estimate object poses from RGB images alone, while stage budgets and home-return checks bound recovery. In local evaluation across 270 RoboDojo episodes (54 task variants), the RSI version of KARD with GPT-6 Astra achieves a mean score of 87.60/100 (82.8% success rate) from a median of two practice episodes and reuses standard-layout skills unmodified on 11 of 12 randomized variants. Without demonstrations, KARD also achieves 95.0% average success across 10 RoboTwin 2.0 tasks and improves the open-weight Qwen3.8-Flash-Next on RoboDojo from 31.4 to 36.8. Physical trials demonstrate online correction under grasp slip, transparent-object depth failure, and occlusion.
