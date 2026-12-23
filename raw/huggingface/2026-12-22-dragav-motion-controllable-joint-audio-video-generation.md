---
source: farmer/huggingface
farmed: 2026-12-23T12:03:29+05:30
arxiv_id: 2612.34078
url: https://huggingface.co/papers/2612.34078
arxiv_url: https://arxiv.org/abs/2612.34078
date: 2026-12-22
---

# DragAV: Motion-Controllable Joint Audio-Video Generation

We present DragAV, a motion-control framework for joint audio-video generation. Existing motion conditions are aligned only with the video tokens, so in a joint model the audio is constrained only indirectly and its sound timing is often inconsistent with the specified motion. DragAV instead provides each modality with motion signals aligned with its own tokens. For the video, motion memory tokens compress the trajectory condition into a small set of tokens, and a trajectory-anchored correspondence loss aligns internal attention with the trajectories. For the audio, kinematics tokens encode the trajectories at the audio frame rate and are visible only to the audio. Since no public data pairs trajectories with motion-induced audio, we construct DragAV-500K, an open dataset of 500K clips with captions and dense point trajectories, built by screening real videos for motion-produced sounds and generating more clips from real frames. We also introduce DragAV-Bench, a benchmark of 1,000 clips across 200 categories of sounding objects, which measures whether the video follows the trajectories and, without reference audio, whether the sounds follow the motion. Extensive experiments show that DragAV generates video and audio consistent with the specified motion and outperforms existing methods.
