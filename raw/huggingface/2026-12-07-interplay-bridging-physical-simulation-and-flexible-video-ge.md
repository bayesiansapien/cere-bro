---
source: farmer/huggingface
farmed: 2026-12-08T05:31:42.047334+00:00
arxiv_id: 2612.05419
url: https://huggingface.co/papers/2612.05419
arxiv_url: https://arxiv.org/abs/2612.05419
date: 2026-12-07
---

# InterPlay: Bridging Physical Simulation and Flexible Video Generation

Image-to-video (I2V) models generate visually convincing videos, yet the physical interactions they produce often violate basic physics. Grounding generation in a physics simulator is a promising remedy, but existing simulation-grounded pipelines are rigid: they are tailored to specific scenarios, often require privileged inputs such as forces or material parameters, and can only depict phenomena that the simulator itself models. We present InterPlay, a training-free framework that bridges the gap between physical accuracy and generative flexibility by letting an agent balance the dynamics between a simulator and a video model. Rather than using the video model as a mere renderer, InterPlay lets it complete the dynamics: the simulator controls objects it models reliably, while the video model fills in everything else, from human motion to complex phenomena and optical effects. A vision-language model (VLM) agent connects the two: it decides which parts of the scene to simulate, supervising both the reconstruction and the scene dynamics with iterative refinements. Using our two-phase conditioning, the frozen video model is anchored to the simulated trajectories, while the rest of the scene remains free to evolve. This division of tasks extends simulation-grounded generation well beyond the simulator's scope. We evaluate it on the full Morpheus benchmark, and on InterBench, a new benchmark focused on the interaction between physics and complex phenomena. InterPlay consistently improves over its base video model on both benchmarks (MiniMax-H3: 0.750 -> 0.811 on Morpheus, 3.41 -> 3.81 on InterBench, 1-5 scale) and achieves state-of-the-art performance compared to recent video generation models and other simulation-grounded pipelines. Project page: https://genintel.github.io/InterPlay/.
