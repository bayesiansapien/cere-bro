---
source: farmer/huggingface
farmed: 2026-12-08T05:31:42.040930+00:00
arxiv_id: 2612.04855
url: https://huggingface.co/papers/2612.04855
arxiv_url: https://arxiv.org/abs/2612.04855
date: 2026-12-07
---

# BLIP-3D: Fully Open Recipe and Data for Unified Text-to-3D and Image-to-3D Generation

Generating 3D assets from text, images, or multiple views requires reconciling semantic understanding with geometric precision. Yet existing 3D generators largely specialize in individual input modalities, and it remains unclear how to unify them without sacrificing generation quality. We introduce BLIP-3D, a unified model for text-to-3D, image-to-3D, and multi-view-to-3D generation. BLIP-3D conditions a shared native 3D generator on complementary vision-language and dense visual representations. To train it, we release two datasets: BLIP3D-Real, 646K real assets sampled from Sketchfab and Software Heritage that we filter, clean, and annotate with multi-granularity captions and per-part material descriptions, and BLIP3D-Synthetic, 482K new synthetic assets for concepts that real collections lack. Beyond unifying these tasks, we systematically investigate the representations, architectures, and data needed for unified 3D generation. Our analysis reveals that dense visual features are essential for geometric fidelity, while vision-language representations improve material generation and compositional understanding. Surprisingly, text and images largely share the same generative computations, but fusing the stages of 3D generation offers little benefit over a cascaded architecture. Across three tasks, BLIP-3D outperforms strong open baselines: in image-to-3D it improves geometry and all seven material metrics, and annotators prefer it in 60% of comparisons, against 22% for the next model; in text-to-3D it is closest to the reference objects, preferred in 67% of comparisons, and binds attributes to the right parts in 90% of compositional prompts, against 58% for TRELLIS-text; and with four unposed views it raises opposite-side similarity from .804 to .858. We release weights, data, benchmark, and code.
