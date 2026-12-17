---
source: farmer/huggingface
farmed: 2026-12-17T10:35:06.664687+05:30
arxiv_id: 2612.24939
url: https://huggingface.co/papers/2612.24939
arxiv_url: https://arxiv.org/abs/2612.24939
date: 2026-12-16
---

# RehearseBot: Specification-Grounded Rehearsal in Physical Sandboxes for Agentic Manipulation

Coding agents iterate rapidly by testing programs in cheap, resettable sandboxes. On a robot, trial and error in the real scene can be costly and irreversible. We introduce RehearseBot, a multi-agent framework that reconstructs observed scenes into physical sandboxes, environments isolated from the real world in which a robot rehearses a program, predicts its outcome, and receives feedback before acting. A shared formal task specification unifies task-relevant modeling, deterministic checks of task conditions and safety constraints during rehearsal, and vision-corroborated progress assessment; fast-slow synchronization updates object poses and asynchronously refines physics to curb drift; and repairs that work become skills for later episodes. We evaluate RehearseBot on eight long-horizon tasks and twelve safety tasks across three simulated benchmarks. On the long-horizon tasks, it achieves 75% task success versus 40% for the strongest baseline, while requiring 27% fewer robot executions per completed subtask than a no-sandbox variant. Formal task specifications improve rehearsal feedback and task success over natural-language specifications in these experiments. On ManiGuard, RehearseBot achieves 68.3% safe success versus 11.7% for the best fine-tuned policy.
