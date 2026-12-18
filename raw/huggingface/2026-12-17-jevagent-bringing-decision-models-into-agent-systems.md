---
source: farmer/huggingface
farmed: 2026-12-18T13:46:50.161097+05:30
arxiv_id: 2612.26255
url: https://huggingface.co/papers/2612.26255
arxiv_url: https://arxiv.org/abs/2612.26255
date: 2026-12-17
---

# JevAgent: Bringing Decision Models into Agent Systems

Existing agent systems typically make decisions in a System 2-like manner, relying on Large Language Models to generate a chain of thought before predicting the next action, and the latency of sequential token generation restricts their applicability to tasks that demand rapid responses. To investigate whether agents can respond quickly while performing long-horizon tasks effectively, we propose JevAgent, which for the first time introduces Jev to select the next action in an interactive environment through a single forward pass, emulating System 1 decision-making. We first build Jev by replacing the vocabulary prediction head of a pretrained Vision-Language Model with a linear decision head. Then the Jev model is fine-tuned on general vision-language understanding tasks to develop preliminary decision-making capabilities, and further trained on single step decisions from expert trajectories to adapt interactive tasks. Finally, reinforcement learning is applied using task-level rewards to improve long-horizon sequential action selection, with importance sampling over decision steps to reduce the computational cost of policy updates. Extensive experiments show that JevAgent ranks first in four of the six BALROG games, and also outperforms leading mobile GUI agents in step accuracy on AndroidControl and task success rate on AndroidWorld. These results highlight the potential of Jev-based agent systems for interactive tasks.
