---
source: farmer/huggingface
farmed: 2026-12-10T10:48:47.507447+05:30
arxiv_id: 2612.11880
url: https://huggingface.co/papers/2612.11880
arxiv_url: https://arxiv.org/abs/2612.11880
date: 2026-12-09
---

# EdenLive: Real-Time Generative Rendering from Any Visual Reference

We present EdenLive, a real-time generative video renderer for interactive applications in the Project Eden series. EdenLive continuously renders enhanced and stylized video from reference videos of different geometric granularities that range from proxy videos, namely simplified renderings produced by a coding agent or a game engine, to directly recorded videos, with a target first frame and a text prompt as input to guide the appearance. This design conveys the world state to the model through the reference video and thereby decouples its interaction-induced evolution from visual rendering: the upstream code or engine maintains the game logic and world state explicitly and precisely, whereas EdenLive renders reference video into detailed visual output. This separation enables the world state to be inspected, modified, and tested directly, and interaction can extend to any quantity exposed by the upstream program. To handle references for diverse rendering scenarios, we employ a vision encoder that maps them into a shared feature space despite their differences in geometric granularity and appearance, and condition the video generation model on these features, which mitigates leakage of the reference appearance into the generated video. To enable streaming generation, we distill the generator into a few-step chunk-wise autoregressive model and deploy it in a serving system that pipelines program simulation, reference encoding, and generation with a one-chunk lookahead, so that the system presents the generated video in real time and responds to user interaction. Experiments on short- and long-horizon generation show that EdenLive achieves good reference control and visual quality, while generating 720P videos in real time at over 24 FPS on a single GPU.
