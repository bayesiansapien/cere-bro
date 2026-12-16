---
source: farmer/huggingface
farmed: 2026-12-16T10:35:25+05:30
arxiv_id: 2612.15199
url: https://huggingface.co/papers/2612.15199
arxiv_url: https://arxiv.org/abs/2612.15199
date: 2026-12-15
---

# DejaWorld: Scaling Action-Conditioned World Models through In-Context Dynamics Grounding

Scaling action-conditioned world models across robots and environments requires interpreting what actions mean in each setup. The same numerical command can produce different visual consequences across embodiments, camera configurations, and control conventions, complicating both learning from heterogeneous robot data and adaptation to unfamiliar setups. We introduce DejaWorld, a framework for training and adapting action-conditioned video world models through in-context dynamics grounding. During training, DejaWorld learns to select relevant video-action examples from each query's setup and use them as context for prediction, enabling a shared model to learn across heterogeneous robot data. At inference time, the same mechanism enables in-context adaptation to unseen setups without parameter updates or dedicated calibration. Experiments show that prediction quality improves as experience accumulates during deployment. Policy experiments further show that DejaWorld improves task success by enabling a GPT-based vision-language policy to preview the visual consequences of candidate actions before deciding which to execute. DejaWorld thus extends world-model scaling beyond training, turning accumulated experience into more accurate predictions and better robot decisions.
