---
source: farmer/huggingface
farmed: 2026-12-02T12:00:32.772422+00:00
arxiv_id: 2611.36394
url: https://huggingface.co/papers/2611.36394
arxiv_url: https://arxiv.org/abs/2611.36394
date: 2026-12-01
---

# ArtReveal: Articulated Object Generation with Progressive Updates to Newly Revealed Structure

Generating articulated 3D assets is essential for embodied agents, real-to-sim modeling, and AR/VR content creation. Humans guess how the parts of a closed object move and what is inside, and revise the guess as interaction reveals more. An agent needs the same, a model that generates an initial articulated asset from limited visual evidence and updates its geometry, appearance, and joints as new evidence arrives. Existing generators produce an asset once, and neither 3D inpainting nor multi-state reconstruction refines it progressively. We present ArtReveal, to our knowledge the first feed-forward model for articulated object generation with progressive updates. From a single rest-state image and part masks, it generates an initial asset with part-wise flow matching. Given a later image with parts opened, it estimates how far each part was opened, starts generation from the asset's visible exterior to preserve it, and samples image features at the projections of the posed parts so that the revealed interior matches the observation. Since no benchmark evaluates this setting, we further build RevealTrain and RevealBench with an agentic modeling pipeline. ArtReveal outperforms eight baselines on single-image generation and, on RevealBench, reaches an F-score of 86.7 on the revealed geometry against 79.8 for the strongest baseline while correcting earlier joint predictions. We also show updates on real objects captured with a phone. Our project page is available at: https://learnsyslab.github.io/artreveal/
