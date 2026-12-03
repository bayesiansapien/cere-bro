---
source: farmer/huggingface
farmed: 2026-12-03T10:37:00+05:30
arxiv_id: 2612.01086
url: https://huggingface.co/papers/2612.01086
arxiv_url: https://arxiv.org/abs/2612.01086
date: 2026-12-02
---

# Contact-WAM: Unifying Geometry and Touch in World Action Models

World action models learn how the world responds to a robot's motion by generating future observations together with actions. Most of them, however, predict only future camera images, while contact-rich manipulation also depends on the 3D geometry needed to align parts and on contact that only touch reveals. We present Contact-WAM, a 10.5B-parameter unified world action model that jointly predicts the future appearance, 3D geometry, semantic features and touch of a scene together with actions. To give touch its own capacity, a tactile expert is connected to a shared transformer through a Mixture of Transformers, and touch remains an optional input. To train it at scale, we curate visuotactile demonstrations from open-source datasets through our filtering pipeline, mid-train Contact-WAM on 1,354 hours of multi-embodiment data, and continue training it on contact-rich data with diverse tactile sensors. To reduce the latency of generating actions, Contact-WAM is trained with an ODE decoder that generates each action chunk in a single forward pass, 4.3x faster than few-step flow decoding. With a single checkpoint for all tasks, Contact-WAM reaches 90.3% on UniVTAC and 77.1% on OpenViTac, outperforming prior methods that train a separate policy for each task. On UniVTAC, the ODE decoder also raises success over flow decoding of the same model from 82.2% to 90.3%. In the real world, Contact-WAM succeeds in 90% of USB and 80% of Ethernet insertions against 23% and 13% for π_{0.5}, and removing touch lowers its success to 30% and 27%.
