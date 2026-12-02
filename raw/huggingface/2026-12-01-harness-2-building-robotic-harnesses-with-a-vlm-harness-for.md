---
source: farmer/huggingface
farmed: 2026-12-02T12:00:31.650634+00:00
arxiv_id: 2611.41846
url: https://huggingface.co/papers/2611.41846
arxiv_url: https://arxiv.org/abs/2611.41846
date: 2026-12-01
---

# Harness^2: Building Robotic Harnesses with a VLM Harness for Fine-Grained Manipulation

Robot agents built on vision-language models (VLMs) now lead general manipulation benchmarks, yet they still fail at fine-grained manipulation, where success depends on millimeter alignment and stable contact. These agents improve by rewriting prompts, programs, and skill libraries around fixed models and generic tools, but what fine-grained tasks lack cannot be written: perception precise to the millimeter, and control fast and reliable enough for contact. These capabilities must be trained, and training them for each task is still human engineering. We present Harness^2, in which a coding agent takes over this engineering. In simulation, the agent builds the harness that a VLM deploys: it trains a visuomotor skill for each stage of the task that the VLM cannot control, and a visual localizer for each stage that it cannot perceive precisely. The skills learn from experts trained with reinforcement learning, and the agent is used off the shelf with a method note that is the same for every task. On eight fine-grained RoboDojo tasks, Harness^2 raises average success to 69.0% from 38.5% for the best previous performance per task; on a real dual-arm robot, without real-robot demonstrations, it outperforms a VLA trained on 100 real demonstrations per task on both insertion tasks.
