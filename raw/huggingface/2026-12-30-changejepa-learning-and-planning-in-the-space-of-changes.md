---
source: farmer/huggingface
farmed: 2026-12-31T01:14:01+05:30
arxiv_id: 2612.32781
url: https://huggingface.co/papers/2612.32781
arxiv_url: https://arxiv.org/abs/2612.32781
date: 2026-12-30
---

# ChangeJEPA: Learning and Planning in the Space of Changes

A world model for planning should focus its predictive capacity on the changes that determine whether an agent reaches its goal. Joint-embedding predictive architectures (JEPAs) abstract away pixel-level detail, yet predicting future embeddings can still reward a model for reproducing static scene features that do little to distinguish the outcomes of different actions. We theoretically show that, for a class of geometric planning tasks, predicting task-relevant changes alone is sufficient to recover the same plan rankings and optimal decisions as predicting full future states. Building on this result, we introduce ChangeJEPA, a world model that learns and plans in the same space of geometric changes. During training, ChangeJEPA uses visual observations and action sequences to predict only cumulative changes in position, angle, and apparent scale measured directly from RGB trajectories. At planning time, ChangeJEPA measures the desired change between the current and goal images and ranks candidate action sequences by how closely their predicted effects match that change. With only two to six predicted scalars per horizon, ChangeJEPA achieves 97.81% mean planning success across TwoRoom, PushT, Reacher, and Cube. Training on just 10% of the data yields 95.69% mean success. Code is publicly available at https://github.com/1e12Leon/ChangeJEPA
