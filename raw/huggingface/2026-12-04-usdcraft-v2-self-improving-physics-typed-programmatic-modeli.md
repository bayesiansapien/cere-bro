---
source: farmer/huggingface
farmed: 2026-12-05T06:06:37.830273+00:00
arxiv_id: 2612.03411
url: https://huggingface.co/papers/2612.03411
arxiv_url: https://arxiv.org/abs/2612.03411
date: 2026-12-04
---

# USDCraft v2: Self-Improving Physics-Typed Programmatic Modeling of Everyday Objects for Simulation

Simulation-ready everyday objects are essential for robot learning in simulation, where policies must handle objects that combine physically different parts. Existing generators cannot give every part of an object its own physical model. Even with the right physical models, an asset often fails to simulate stably, and prior methods repair it by simulating each object separately, so a fix found for one object does not help the next. To address these limitations, we introduce USDCraft v2, which formulates everyday-object generation as self-improving physics-typed programmatic modeling with a coding agent. We build a self-improving loop that keeps every fix for a simulation failure in the harness system, where it improves the generation of all later objects. The loop improves three modules of this system, namely stability rules that set the solver parameters of each part from its material and geometry, simulation-free validation that statically checks the physical validity of each edit, and in-simulation validation, which the loop runs on development assets under a library of everyday actions. To represent everyday objects, the agent writes an executable part program in which every part is typed as a rigid body, rod, shell or volume, and the parts are joined by couplings. We further build DailyAct, a benchmark that tests the stability and function of generated assets under everyday actions. Experiments show that USDCraft v2 generates more stable and functional objects than prior generators, and that policies trained in simulation on our generated deformable objects transfer successfully to a real robot. We also test the self-improving loop on deformable objects and liquids, and show that the improvements the agent makes by itself carry over to objects it has not seen.
