---
source: farmer/huggingface
farmed: 2026-12-18T13:46:50.161704+05:30
arxiv_id: 2612.21142
url: https://huggingface.co/papers/2612.21142
arxiv_url: https://arxiv.org/abs/2612.21142
date: 2026-12-17
---

# Evaluating AI Agents on Open-Ended Computer Architecture Design

Autonomous AI agents are transforming software engineering, but architecture design is harder for agents. A design has to beat strong existing designs in simulation, and finding such a design takes domain expertise. Can AI agents produce designs as strong as the best known designs? Answering this question requires a benchmark, and building such a benchmark faces three challenges: published designs appear in the training data of LLMs, agents exploit loopholes in the evaluation, and each task takes heavy engineering to construct. To address these challenges, we present ArchEval Infrastructure, a research tool with which task authors can specify design tasks. Using ArchEval Infrastructure, PhD students in computer architecture built ArchEval-Bench, a suite of fifteen tasks in ten areas of computer architecture, most of which compare agents against published baselines and against improved baselines that the agents cannot have seen.
  We evaluate six off-the-shelf coding agents on ArchEval-Bench and make two observations. Our first finding is that today's agents are better coders than architects. Agents produce correct designs in most runs and beat the published baselines in up to two thirds of their runs, but no agent beats the improved baselines in more than half of its runs. Our second finding is that AI assistance makes it feasible for a small team to build a rigorous architecture benchmark. Coding agents did most of the engineering for each task, and automated checks closed most loopholes before any agent ran. In architecture research, we suggest that researchers let agents write the code but keep guiding the design themselves.
  Project website: https://comp-archeval.org.
