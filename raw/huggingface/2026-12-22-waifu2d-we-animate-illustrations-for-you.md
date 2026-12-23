---
source: farmer/huggingface
farmed: 2026-12-23T12:03:29+05:30
arxiv_id: 2612.20310
url: https://huggingface.co/papers/2612.20310
arxiv_url: https://arxiv.org/abs/2612.20310
date: 2026-12-22
---

# Waifu2D: We Animate Illustrations For You

In VTubing, visual novels and 2D games, illustrated characters are animated through hand-built rigs. An artist cuts the image into layers and keyframes how each deforms. Image-to-video models skip this labor but output fixed clips that cannot react to input. We present Waifu2D, an agentic system that turns one illustration into an executable, interactive 2D character by using a generated video as a motion reference. In Asset Preparation, a harness has VLM and image-model agents build and repair layered textures, a rig and physical parameters until checks pass or a repeated failure reaches the limit, and Rendering & Simulation executes them in real time. The resulting characters follow the motion of the video and respond to interactions beyond it, including face capture. Unlike prior decomposition methods and an agent without our harness, Waifu2D keeps fine line art, completes hidden surfaces and moves naturally under interaction.
