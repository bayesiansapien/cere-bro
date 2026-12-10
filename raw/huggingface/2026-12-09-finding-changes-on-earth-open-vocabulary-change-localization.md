---
source: farmer/huggingface
farmed: 2026-12-10T10:48:47.507447+05:30
arxiv_id: 2612.13564
url: https://huggingface.co/papers/2612.13564
arxiv_url: https://arxiv.org/abs/2612.13564
date: 2026-12-09
---

# Finding Changes on Earth: Open-Vocabulary Change Localization in Earth Observation

Earth observation archives hold decades of imagery, yet finding where and when a described change occurred remains an open problem. We formulate open-vocabulary change localization: given a change query in natural language, find where it happened in an archive of image sequences, when, and both. We contribute two datasets annotated from scratch: FCEarth, 1,529 satellite sequences from around the world, and FCPrague, 1,178 new aerial sequences that cover Prague over twenty years. We also introduce ChangeScan, a training-free method that works with any vision-language model (VLM): it scores every span of a sequence to find where, and every step to find when. We compare it with 18 baselines from six families, repurposed for the new task. ChangeScan is the best method overall on both datasets, answers a query in under a second, and improves as VLMs improve. However, finding a change in space and time is still an open challenge.
