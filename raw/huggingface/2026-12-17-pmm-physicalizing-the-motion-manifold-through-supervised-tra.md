---
source: farmer/huggingface
farmed: 2026-12-18T13:46:50.163579+05:30
arxiv_id: 2612.26671
url: https://huggingface.co/papers/2612.26671
arxiv_url: https://arxiv.org/abs/2612.26671
date: 2026-12-17
---

# PMM: Physicalizing the Motion Manifold through Supervised Tracking

Kinematic motion generators learn the motion manifold of captured data, yet their residual errors surface as motion that no body could perform. Physics-based tracking executes generated motion on a simulated body, but its policy is trained on captured motion or on the output of a fixed generator, so the body's response never reaches the generator that caused it. We present PMM, the first framework that trains a kinematic generator together with its tracking policy and returns this response to the generator as a first-order gradient, thereby physicalizing the motion manifold. A tracking policy trained through a learned dynamics model of the body forms a differentiable physical decoder, and a round trip through it draws the generator toward the physical motion manifold, the motions that the body performs nearly unchanged, while the generator's own objective holds it to the data. In the same loop, the policy practices on a generator that learns with it, so training advances both networks at once. We characterize the optimum of the generator's objective for a given decoder as a proximal map toward the physical motion manifold and verify this characterization on a body whose executable set is known. Drawn by the round trip, the purely kinematic generator needs less residual force than when trained on data alone, and executed by its co-trained tracker it falls an order of magnitude less often than generate-then-track on flat ground and less often on every set of rough-terrain maps. The same loop scales to four generators on different bodies, and the trained networks form a fully neural character that runs in real time. The video, code, checkpoints, and demo are available at https://physicalizing.github.io/.
