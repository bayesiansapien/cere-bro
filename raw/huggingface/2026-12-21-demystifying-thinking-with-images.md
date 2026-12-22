---
source: farmer/huggingface
farmed: 2026-12-22T10:34:23.572028+05:30
arxiv_id: 2612.12272
url: https://huggingface.co/papers/2612.12272
arxiv_url: https://arxiv.org/abs/2612.12272
date: 2026-12-21
---

# Demystifying Thinking With Images

Thinking With Images (TWI) -- grounding a region, focusing on it through a cropped view, and referring to that view in subsequent reasoning -- is now a standard component of multimodal intelligence. With supervised fine-tuning (SFT) and reinforcement learning (RL), TWI consistently improves performance across a wide range of benchmarks. Despite its effectiveness, the mechanism behind these improvements is poorly understood. In this work, we demystify TWI by systematically ablating each of its components at test time, during SFT and during RL across three representative frameworks (Thyme SFT, DeepEyes and Chain-of-Focus), on thirteen benchmarks and on a set of images evaluated at controlled resolutions, and further examine the reduced-input RL recipe of HART. Our findings narrow the scope of this paradigm. (i) On general benchmarks a trained model is on average at least as accurate without TWI, and on high-resolution images it retains most of the gain from grounding alone, without depending on the content of focus. (ii) Given a minimum input resolution to locate grounding, the performance gain of TWI grows with the resolution gap between the input image and the maximum pixels the focus step can provide. (iii) Proper crop feedback after grounding during training is required to improve grounding ability and retain the comparative advantage of TWI on high-resolution benchmarks. (iv) Current models use grounding regardless of need, with most grounding done on questions that they already answer correctly. Finally, controlled changes to training, made one level at a time in Thyme SFT and in RL with a reduced input, show that training the model to use grounding only where the input lacks detail reduces grounding with little or no loss of accuracy. Together, these findings recast TWI as a learned resolution gap-filling strategy rather than a general reasoning scaffold.
