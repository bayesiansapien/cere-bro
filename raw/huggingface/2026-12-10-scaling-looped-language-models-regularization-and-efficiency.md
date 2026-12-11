---
source: farmer/huggingface
farmed: 2026-12-11T13:30:36.237715+05:30
arxiv_id: 2612.13385
url: https://huggingface.co/papers/2612.13385
arxiv_url: https://arxiv.org/abs/2612.13385
date: 2026-12-10
---

# Scaling Looped Language Models: Regularization and Efficiency in Depth

Looped language models execute a block of layers more than once with shared weights, which adds computational depth without adding parameters. Controlled studies have so far stopped at tens of billions of parameters. We scale looping to a 700B-parameter mixture-of-experts (MoE) language model built on the HySparse2 architecture: we add a second pass over a 22-layer block of its self-decoder, fine-tune on agentic trajectories, and compare three loops with the unlooped model and depth upcycling, which gives the second pass its own copy of the block. The best of the three, the expert-tied loop, shares only the experts between its two passes; we call HySparse2 with this loop MiMiMo. At this scale, looping is parameter-efficient: this loop adds 0.74% to the parameter count, yet ends with the lowest validation and held-out losses of all models and matches depth upcycling, which adds 38%, on three agentic benchmarks. It is self-regularizing: on trajectories seen up to eight times, the looped model ends with a higher training loss than the unlooped model but an 11% lower validation loss, a gain that grows with repetition; under heavier training of a smaller model, where depth without shared weights overfits, the loop overtakes depth upcycling. And it is token-efficient: the looped model's pass rates are 8.5 to 20.9 points higher than the unlooped model's with 11% to 36% fewer generated tokens per rollout.
