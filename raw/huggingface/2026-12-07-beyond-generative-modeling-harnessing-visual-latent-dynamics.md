---
source: farmer/huggingface
farmed: 2026-12-08T05:31:42.046650+00:00
arxiv_id: 2612.07087
url: https://huggingface.co/papers/2612.07087
arxiv_url: https://arxiv.org/abs/2612.07087
date: 2026-12-07
---

# Beyond Generative Modeling: Harnessing Visual Latent Dynamics for Action Learning

World-action models (WAMs) seek to improve robot policies by generating future observations, but visual generative modeling is computationally costly and targets flow velocities along denoising trajectories rather than environmental changes relevant to robot actions. We therefore argue for directly learning visual latent dynamics (VLD), defined as feature differences across video frames in visual latent space. In this work, we propose VLD-WAM, featuring a feedforward visual stream that predicts VLD without denoising and guides robot action learning. A frozen visual teacher supplies the visual stream with current-frame features as inputs and cross-frame feature differences as prediction targets. VLD-WAM achieves strong performance across four manipulation benchmarks, including 82.2% success on RoboCasa-GR1 and 85.7% on LIBERO-Plus. Our analyses show that VLD outperforms current or future features as a prediction target, while feedforward prediction outperforms visual denoising as a modeling strategy. We also find that non-generative visual teachers rival generative VAEs and that, using the same VAE latents, our policy outperforms a large pretrained generative backbone. These results highlight VLD as a promising alternative to visual generative modeling for robot action learning.
