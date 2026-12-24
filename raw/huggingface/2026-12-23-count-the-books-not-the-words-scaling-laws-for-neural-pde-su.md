---
source: farmer/huggingface
farmed: 2026-12-24T05:04:31+00:00
arxiv_id: 2612.25545
url: https://huggingface.co/papers/2612.25545
arxiv_url: https://arxiv.org/abs/2612.25545
date: 2026-12-23
---

# Count the Books, Not the Words: Scaling Laws for Neural PDE Surrogates in Physics

Language models have well-known scaling laws, popularized as "Chinchilla-optimal scaling": grow the model with the data, at about 20 tokens per parameter. We test the rule on ISLA, a transformer for boundary-driven PDEs, trained at 1.3M to 1.05B parameters on 7 to 2,011 simulation cases, AeroZoo's 3D flow problems. Counting each case's millions of volume mesh points (interior points) as tokens, the rule predicts a 640M-parameter model that grows with the data. Instead, we find that parameters added by width stop helping early: at 12 layers and fixed steps, the error stops improving beyond noise near 38M parameters at every training-set size. This plateau holds with three seeds, retuned learning rates, stronger weight decay, a second architecture, 48 layers, and a second dataset, DrivAerML (surface pressure). Parameters added by depth help modestly: at width 384, 48 layers instead of 12 lower the error 7 to 9% at fixed steps at 489 and 2,011 cases, and 7% at fixed compute at full data. Ensembling is another scaling axis: an ensemble of three seeds lowers the error a further 7% at fixed steps. Counting points overstates the data, because the unit of data is the case. With every boundary face kept, cutting each case to 20,000 interior points costs nothing measurable, while removing the same number of points by dropping cases multiplies the error about 10 times. We also build an exploratory model of the best use of a fixed budget for an accurate neural PDE surrogate: at 12 layers, solving cases should take most of it until a dataset serves about 115 to 290 training runs; at 20 runs, USD 10M buys 84,400 to 182,000 cases.
