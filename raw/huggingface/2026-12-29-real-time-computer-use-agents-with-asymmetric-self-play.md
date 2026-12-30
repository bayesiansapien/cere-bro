---
source: farmer/huggingface
farmed: 2026-12-31T01:14:01+05:30
arxiv_id: 2612.41976
url: https://huggingface.co/papers/2612.41976
arxiv_url: https://arxiv.org/abs/2612.41976
date: 2026-12-29
---

# Real-Time Computer Use Agents with Asymmetric Self-Play

Computer-use agents (CUAs) increasingly solve complex tasks, but inference latency limits their use in interactive and real-time environments, which keeps changing while the agent reasons. Smaller models act faster but struggle with planning and error recovery, and pairing them with stronger models usually relies on slow, blocking orchestration. We introduce SpeedCUA, an asymmetric executor-supervisor agent designed for real-time computer use. A 4B executor performs GUI and coding actions, while a 27B supervisor provides plans and corrective guidance, reviews task completion, and takes over difficult tasks. To enhance model collaboration, we propose Collaborative Self-Play reinforcement learning (RL): each RL round collects collaborative rollouts, updates the supervisor with the executor frozen, and then updates the executor with the new supervisor frozen. To optimize completion speed alongside task success, both models share a reward that combines task success with a bonus for completing the task in fewer steps. Under the cua-speedrun protocol, SpeedCUA achieves state-of-the-art task scores among specialized CUA models with comparable size on OSWorld-Verified and OSWorld 2.0, while completing tasks substantially faster than baselines. On Realtime-Bench, it presents outperformed capabilities in interactive and real-time web and game tasks, compared to both general and specialized CUA models.
