---
source: farmer/huggingface
farmed: 2026-12-04T05:05:26.129615+00:00
arxiv_id: 2612.04360
url: https://huggingface.co/papers/2612.04360
arxiv_url: https://arxiv.org/abs/2612.04360
date: 2026-12-03
---

# AnyH: One Action-Chunking Policy for Any Execution Horizon

Modern robot manipulation policies predict action chunks and execute a prefix before replanning. The execution horizon governs a fundamental deployment trade-off: short horizons exhaust their action queue when inference is delayed, whereas long horizons commit to outdated observations as the scene evolves. Existing chunking policies nevertheless fix the execution horizon during training, leaving one model unable to adapt as latency and scene speed change online. We present AnyH, a horizon-conditioned policy that turns the execution horizon into an explicit runtime command across the integer range [2, H_{max}], including off-menu lengths never seen during training. We combine horizon-conditioned prefix learning across a sparse training menu with single-pass flow-map generation that preserves one-step inference at every requested length, and formulate a feasible-horizon deployment interface that separates horizon execution from external horizon selection. Evaluated across three policy backbones (A2A, Consistency Policy, and π_{0.5}) in simulation and on a physical Franka arm, our method matches or exceeds separately trained per-horizon specialists across all trained horizons while interpolating smoothly to untrained integer requests. Its single-pass generator runs 11-12x faster than ten-step flow sampling, eliminates zero-success regimes across varying conveyor speeds and latencies, and completes 59 of 60 physical trials under injected inference delays.
