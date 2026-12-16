---
source: farmer/huggingface
farmed: 2026-12-16T10:35:25+05:30
arxiv_id: 2612.18043
url: https://huggingface.co/papers/2612.18043
arxiv_url: https://arxiv.org/abs/2612.18043
date: 2026-12-15
---

# Practice to Recover, Learn to Practice: Recursive Self-Improvement of Assembly Recovery through Real-to-Sim Practice

Precision assembly can leave parts tilted or partially seated even when visual observations suggest success. Learning to recover requires practice that captures these physical failures and adapts to the robot's changing capabilities. We present RePract, a real-to-sim-to-real framework that couples recovery skill learning with adaptive practice generation. Starting from a frozen nominal assembly program, RePract uses laser inspection to identify geometric deviations and collect deployment failure records. These records guide the selection of simulation models whose rollouts reproduce the observed failure classes. Executing the nominal program from perturbed layouts in the selected models generates recovery states, with practice prioritizing those the current recovery program cannot solve. Independent coding agents refine candidate recovery programs, and held-out simulation states select the program for the next round. RePract then updates the practice generator: recovery gains in simulation and reductions in corresponding deployment failures jointly guide simulation model sampling, while remaining failure frequencies determine practice allocation. This practice to recover, learn to practice loop connects recovery improvement with adaptation of the experience used for subsequent learning. Across six precision assembly tasks, RePract achieves 71.7% success in sim-to-sim evaluation from Isaac Sim to MuJoCo, compared with 52.3% for the strongest baseline. On physical robots, one round of recovery practice achieves 8/10 successes on Gear Mesh Insertion and 10/10 on Dual-Shaft Cover Assembly.
