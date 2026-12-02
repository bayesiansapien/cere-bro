---
source: farmer/huggingface
farmed: 2026-12-02T12:00:31.654412+00:00
arxiv_id: 2611.40949
url: https://huggingface.co/papers/2611.40949
arxiv_url: https://arxiv.org/abs/2611.40949
date: 2026-12-01
---

# Will It Render? Learned Attention Steering for Object Presence in Text-to-Video

Text-to-video diffusion models generate increasingly realistic videos, yet often fail to render all objects requested by the prompt, particularly as the number of objects grows. Improving such fine-grained adherence through training requires substantial video supervision, motivating inference-time methods that steer intermediate diffusion latents. Existing approaches typically define hand-crafted objectives over cross-attention maps, relying on indirect attention statistics rather than whether the model ultimately renders a requested object. We propose AttnSteer, a learned attention-steering model that predicts object rendering directly from intermediate cross-attention. AttnSteer is trained entirely on the generator's own trajectories using automatically obtained detector labels and contains only 37k parameters. At inference time, its predictions define differentiable objectives for steering object presence; the same framework also extends to frame-level temporal control. AttnSteer improves all-object accuracy over the strongest baseline from 51.1% to 75.5% on LTX-2, from 40.4% to 59.9% on Wan2.1, and from 56.1% to 65.9% on CogVideoX, and raises temporal specificity from 35.7% to 52.6%, at comparable video quality. Project page: https://benf22.github.io/will-it-render/
