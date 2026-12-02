---
source: farmer/huggingface
farmed: 2026-12-02T12:00:31.652070+00:00
arxiv_id: 2611.40544
url: https://huggingface.co/papers/2611.40544
arxiv_url: https://arxiv.org/abs/2611.40544
date: 2026-12-01
---

# Acting on Recorded Events: Agentic Viewpoint Authoring via Dynamic Target Grounding and Correction

4D world models can synthesize new views of the same event along a specified camera trajectory. Choosing that trajectory from a filming instruction requires understanding what the viewer should see and when it matters. We study intent-driven viewpoint authoring, in which users take a monocular recording and a filming instruction as input and produce a camera trajectory with a new video of the same event. In our pipeline, an agent grounds each stage of the instruction in dynamic targets tracked through the recording. At each key moment, it specifies what the camera should follow and where it should aim, then inspects candidate views to select a composition. After a compiler connects the selected views, a geometric reviewer projects the same targets through the camera sequence to identify where framing breaks between key moments. When the observations support a correction, the system adjusts the camera controls and rechecks the trajectory before synthesis. What's more, we introduce 4D-FilmIntent, a benchmark of 160 videos with a corresponding explicit filming-intent task for each scene, with evaluation centered on task fulfillment and synthesized video quality. Experiments show that our method fulfills filming intent much better than the evaluated baselines while maintaining competitive video quality.
