---
source: farmer/huggingface
farmed: 2026-12-16T10:35:25+05:30
arxiv_id: 2612.20074
url: https://huggingface.co/papers/2612.20074
arxiv_url: https://arxiv.org/abs/2612.20074
date: 2026-12-15
---

# Self-Shot In-Context Learning for Robot-Use Agents

General-purpose foundation models can act as robot-use agents that control robots through in-context demonstrations without task-specific training. However, expert demonstrations must be collected for each task and robot, limiting their use when such data are unavailable. We propose self-shot in-context learning, in which a robot-use agent builds its own demonstration from experience during deployment. We introduce Self-Shot, which starts without a demonstration and alternates between execution and review. After each episode, it segments the trajectory into gripper interactions and uses before-and-after images to identify completed steps. It then composes these interactions with their executed actions into a demonstration, which it updates or retires based on subsequent experience. In this way, even failed episodes can provide useful examples for later attempts, without expert data, reward, environment-provided success signals, simulator state, or weight updates. We evaluate Self-Shot in a streaming setting where every episode, including those before a demonstration is available, contributes to the reported score. With GPT-6.2 Astra (medium), on all 42 RoboDojo tasks, Self-Shot raises the mean progress score of zero-shot RoboICL from 40.9 to 53.8 and improves every task category, with the largest gain on Memory tasks (44.4 to 71.8). On the 34 tasks that have expert demonstrations, it reaches 51.0 without expert data, between zero-shot RoboICL (36.0) and one-shot RoboICL (56.4). With GPT-6 Astra (xhigh), it raises zero-shot RoboICL from 73.0 to 85.4 on six tasks without expert demonstrations and approaches one-shot RoboICL on 17 tasks with demonstrations (62.8 versus 63.6). Project page is available at https://ai-nuts.github.io/self-shot/
