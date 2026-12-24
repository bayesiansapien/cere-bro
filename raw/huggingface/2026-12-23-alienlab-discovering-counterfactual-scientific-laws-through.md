---
source: farmer/huggingface
farmed: 2026-12-24T05:04:31+00:00
arxiv_id: 2612.37602
url: https://huggingface.co/papers/2612.37602
arxiv_url: https://arxiv.org/abs/2612.37602
date: 2026-12-23
---

# AlienLab: Discovering Counterfactual Scientific Laws through Visually Grounded Experimentation

We introduce AlienLab, a benchmark for evaluating whether AI agents can discover new scientific laws through their own experiments. AlienLab consists of 116 ray-traced 3D laboratories built from university-level experiments in physics, chemistry, biology and earth science, with three instances each and 348 in total. Compared to prior benchmarks, AlienLab features three key advancements. First, each instance replaces one to three real-world laws with alien laws that are new to the agent yet known to the evaluator. Second, agents discover laws as in a real laboratory, operating its instruments and observing in images every outcome that an alien law affects. Finally, AlienLab evaluates discovery beyond prediction: a law counts as grounded only when the agent's hypothesis predicts held-out tests and the agent's own experiments support it. Our evaluation of 20 models highlights a significant performance gap between the best proprietary and open-weight models. An attempt is complete when the agent grounds every alien law and claims no change that the laboratory does not have. GPT-6.3-Astra completes 80.2% of instances, while the best open-weight model (i.e., DeepSeek-V4.1-Flash-1214) completes 14.7%. Error analysis and control experiments show that open-weight models often misread their images and claim changes that the laboratory does not have. Test-time scaling shows that more reasoning effort helps every model we test. These findings offer insights for developing AI scientists that discover new laws through their own experiments.
