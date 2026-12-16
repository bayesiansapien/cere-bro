---
source: farmer/huggingface
farmed: 2026-12-16T10:35:25+05:30
arxiv_id: 2612.21970
url: https://huggingface.co/papers/2612.21970
arxiv_url: https://arxiv.org/abs/2612.21970
date: 2026-12-15
---

# ArtRL: Adaptively Rewriting Tasks Online for Agentic RL

Agentic reinforcement learning (RL) on long-horizon tasks is now a key stage of LLM training. As the policy improves, more fixed tasks become trivially solved, while those out of reach stay unsolved; neither provides a learning signal, and performance plateaus. We introduce ArtRL (Adaptively Rewriting Tasks Online for Agentic RL), a new paradigm in which every training task adapts its difficulty to the policy. When a task gives no signal, a coding agent reads its rollouts and rewrites the task's instruction, environment, reference solution, and verifier. Yet doing this well online is hard: each rewrite must exercise a real skill, match the policy's ability, and stay correctly graded, without stalling training. ArtRL meets this with four designs: trace-guided rewriting adds scaffolding where attempts get stuck and real domain requirements where all pass; two-level task memory, spanning each task's history and results on other tasks, calibrates difficulty; decoupled verification has a second agent write the verifier blind to the reference solution, so it checks what is asked, not how; and asynchronous task refresh runs alongside RL, adding zero wall-clock time. With RL alone (no SFT) on only 1,235 seed tasks, ArtRL lifts Qwen3.5-9B from 22.2% to 40.2% on Terminal-Bench 2.1, more than doubling the gain of fixed-task RL (31.0%) and setting open-source SOTA at this scale, with over 4x the gain of Tmax-9B, trained on 15K tasks (26.5%). On 35B-A3B and 122B-A10B, it rises from 31.7% and 42.9% to 46.1% and 56.0%, while fixed-task RL stalls at 39.6% and 50.8%. Gains transfer to held-out coding, enterprise, and other benchmarks and unseen harnesses, with the least reward hacking on a reward-hacking benchmark. ArtRL turns training data from a fixed input into a living part of the loop: AI agents rewrite the tasks that train other agents, a concrete step toward recursive self-improvement (RSI).
