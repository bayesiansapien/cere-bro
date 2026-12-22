---
source: farmer/huggingface
farmed: 2026-12-22T10:34:23.572028+05:30
arxiv_id: 2612.10994
url: https://huggingface.co/papers/2612.10994
arxiv_url: https://arxiv.org/abs/2612.10994
date: 2026-12-21
---

# Recursive Task Evolution: Learner-Guided Task Construction for Terminal Agents

Environment scaling expands the set of executable tasks available for training terminal agents. We introduce Recursive Task Evolution (RTE), which uses a model's attempts on existing tasks to decide what to build next. A terminal agent's attempts can reveal operations it misses and intermediate states where it could use more practice. Recursive Task Evolution uses these signals to decide what new training tasks should require and where they should begin. Skill grafting adapts an existing task to require a skill the model struggles to apply, while state grafting builds a new task from an intermediate state the model reached. Tasks constructed in one round can seed the next. An Environment Builder implements each change, and a separate Verifier Author writes tests from the public instructions and the resulting environment. We perform two rounds of evolution and use in total 5.8k reviewed trajectories for supervised fine-tuning. On Terminal-Bench 2.1, Qwen3.5-27B's pass@1 rises from 42.70% to 62.64% and its pass@4 from 61.80% to 76.40%.
