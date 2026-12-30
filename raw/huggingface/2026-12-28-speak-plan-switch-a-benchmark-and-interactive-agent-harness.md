---
source: farmer/huggingface
farmed: 2026-12-31T01:22:11+05:30
arxiv_id: 2612.37610
url: https://huggingface.co/papers/2612.37610
arxiv_url: https://arxiv.org/abs/2612.37610
date: 2026-12-28
---

# Speak, Plan, Switch: A Benchmark and Interactive Agent Harness for Acting on Evolving User Intent

When users speak to revise ongoing tasks, robots must plan from the state left by prior actions and switch tasks without resetting the environment. Existing vision-language-action (VLA) task-switching methods typically lack spoken interaction, while audio-conditioned robotic systems remain limited in accounting for interaction history and physical constraints. We introduce Talk2Switch, a benchmark comprising LIBERO-Goal-Switch for non-reset task switching and Audio-Switch for spoken interaction. We define Instruction Success Rate (Instr. SR), measuring whether the revised goal is achieved and all specified execution constraints are satisfied, and Interaction Success Rate (Inter. SR), measuring correct task-management actions or answers to spoken requests. We propose SHINE (Scene-memory Harness for Interaction and Non-reset Execution), an interactive agent harness whose wording, planning, verification, and recovery agents use role-specific prompts and shared time-indexed scene memory to guide a VLA executor. We further develop a recursive self-improvement (RSI) pipeline that refines demonstration collection through failure feedback, providing data to adapt the VLA executor to non-reset task switching. With a fine-tuned π_{0.5} executor, SHINE improves Instr. SR on LIBERO-Goal-Switch by 63.83% (absolute) over the original π_{0.5}. On Audio-Switch, SHINE improves Inter. SR by 41.19% (absolute) over the ASR+Agent baseline for spoken interaction.
