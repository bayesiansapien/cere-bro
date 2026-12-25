---
source: farmer/huggingface
farmed: 2026-12-25T18:53:22+05:30
arxiv_id: 2612.23287
url: https://huggingface.co/papers/2612.23287
arxiv_url: https://arxiv.org/abs/2612.23287
date: 2026-12-24
---

# Meta-Learning Adaptations for Pretrained Language Models

Can a language model learn a classification task from examples once and then classify new cases without reading those examples again? We train the Experience Updater, a 7.9-million-parameter network that predicts how each example should change one layer of a frozen language model. Ridge regression combines these predictions into a single update. With 32 examples per task, the updated model reaches 74.9% accuracy across 53 public tasks, a gain of 4.7 percentage points over prompting (95% interval 0.8 to 8.7). A linear classifier on features from the same layer reaches 77.8%, although it loses more accuracy when we corrupt the labels. On a private expense classification task, the default update reduces accuracy in two time periods, showing the risk of using one strength for every task.
