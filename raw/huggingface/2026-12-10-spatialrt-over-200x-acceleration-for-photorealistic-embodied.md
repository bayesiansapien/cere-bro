---
source: farmer/huggingface
farmed: 2026-12-11T13:30:36.237715+05:30
arxiv_id: 2612.14607
url: https://huggingface.co/papers/2612.14607
arxiv_url: https://arxiv.org/abs/2612.14607
date: 2026-12-10
---

# SpatialRT: Over 200x Acceleration for Photorealistic Embodied Simulation

Training generalist embodied agents requires massive closed-loop interaction across manipulation, legged locomotion, indoor navigation, and 3D flight in one physical world. Yet existing simulators lock physics to heavy graphics pipelines, creating a visual concurrency wall: opening photorealistic cameras collapses single-GPU concurrency to ~1,000 worlds and stalls online training on headless compute clusters. We present SpatialRT, a standalone pure-CUDA rendering engine that completely decouples physics from visual rendering, paired with SpatialWorld, a city-scale interactive world connecting streets and airspace to enterable two-story interiors. SpatialRT compiles static geometry and global illumination in seconds into one shared O(1) GPU scene cache, fusing it in CUDA registers by metric depth with dynamic robots, objects, and peer agents stepped by any physics backend. Compatible with Unreal Engine 5, Isaac Lab, RoboLab, and MuJoCo in two lines of Python, SpatialRT unlocks 65,535 concurrent worlds (64x over workstation peaks) at 1.01M FPS (208x-2,466x over complex-scene simulators) across datacenter and desktop GPUs. SpatialWorld unites 17,288 indoor venues, 50,202 automatic doors, and 2.07M+ graspable objects with Matterport3D, InternScenes, OpenFlyV2, and SpatialWorld-Bench. Across multi-GPU clusters, SpatialRT delivers 342x-1,427x photorealistic simulation acceleration (378x on 48 GPUs; 397.7x on 1.1B OpenFlyV2 VLA rollouts), speeds up online RL and interactive imitation by 41.3x-140.9x, and enables co-resident 6B world-action model post-training on headless 80 GiB GPUs (5.6x render, 3.3x coupled speedup) with zero-shot transfer to live Unreal Engine 5.8.2.See the code and project page: https://github.com/xkqin/SpatialRT
