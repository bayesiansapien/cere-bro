---
source: farmer/huggingface
farmed: 2026-12-18T13:46:50.161407+05:30
arxiv_id: 2612.19034
url: https://huggingface.co/papers/2612.19034
arxiv_url: https://arxiv.org/abs/2612.19034
date: 2026-12-17
---

# PLAMI: Efficient Robot Agents for Long-Horizon Manipulation

Vision-language-action models (VLAs) provide efficient action execution but remain limited in long-horizon reasoning and failure recovery. General-purpose agents offer complementary reasoning and adaptation capabilities, yet direct robot control incurs substantial inference overhead. Combining these approaches requires an effective interface for coordinating execution, feedback, and recovery. We introduce PLAMI, an agentic framework that PLAns, Monitors, and Intervenes with a frozen VLA policy. It delegates subtasks to the policy and constructs structured execution reports and compact visual summaries to assess progress and diagnose failures. When execution fails, the agent decides whether to retry the policy or make targeted corrections through direct control. This enables our approach to exploit efficient learned motor skills while selectively engaging more costly agent-driven manipulation. All decisions rely solely on robot-accessible information, without privileged environment state or task success signals. We evaluate PLAMI on RoboCasa365, RoboVoLo, and a real UR5 robot. Our approach achieves state-of-the-art performance, with particularly strong gains on long-horizon tasks. On RoboCasa365, PLAMI improves task success by 16.7 points while reducing inference cost by a factor of 3.6 compared with an agent using basic observation and control tools. Extensive ablations demonstrate the benefits of execution feedback for monitoring and selective intervention.
