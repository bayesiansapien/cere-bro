---
source: farmer/huggingface
farmed: 2026-12-19T05:05:45Z
arxiv_id: 2612.06836
url: https://huggingface.co/papers/2612.06836
arxiv_url: https://arxiv.org/abs/2612.06836
date: 2026-12-18
---

# Φ-WAM: A Latent World Action Model Conditioned on Control-Relevant Transitions for Vision-Language Manipulation

World Action Models (WAMs) have demonstrated the effectiveness of future scene prediction for robotic manipulation. However, existing WAMs predict either pixel-level futures or generic latent representations, both of which may contain control-irrelevant information, such as background and illumination changes. Moreover, predicted futures may deviate from actual outcomes under occlusion, contact ambiguity, and distribution shifts, potentially misleading action generation. We argue that effective robotic foresight requires addressing both what to predict and how predicted futures should influence action generation. To this end, we propose Φ-WAM, a latent world action model that integrates control-relevant future prediction with evidence-calibrated action generation. Specifically, a vision-language model predicts control-relevant latent transition specifications from current observations and language instructions, guiding a latent world model to predict future representations aligned with the next action chunk without RGB reconstruction. An evidence-calibrated action module preserves current-observation representations as the primary control pathway while selectively incorporating predicted future evidence through a consistency-supervised residual gate. Experiments on LIBERO, LIBERO-Plus Long, and real-world manipulation tasks demonstrate strong in-distribution performance and out-of-distribution generalization, with particularly clear gains under distribution shifts and challenging long-horizon, contact-sensitive manipulation.
