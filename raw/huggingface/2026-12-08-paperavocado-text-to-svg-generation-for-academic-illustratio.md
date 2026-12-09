---
source: farmer/huggingface
farmed: 2026-12-09T11:17:32.455064+05:30
arxiv_id: 2612.11037
url: https://huggingface.co/papers/2612.11037
arxiv_url: https://arxiv.org/abs/2612.11037
date: 2026-12-08
---

# PaperAvocado: Text-to-SVG Generation for Academic Illustrations

Academic methodology diagrams are widely used to illustrate model architectures and algorithmic workflows. However, existing generation methods often rely on raster images and iterative visual refinement, limiting editability and increasing inference costs. Although autoregressive models can generate SVG code directly, predicting graphical elements in a flat coordinate space often leads to overlapping modules, misplaced text, and disconnected arrows. In this paper, we introduce PaperAvocado, a framework for single-pass generation of editable academic diagrams from methodology descriptions. PaperAvocado combines a Port-Contracted Container-Tree representation with Dual-Channel Spatial Reinforcement Learning from Self-Distillation (Spatial RLSD). Specifically, the hierarchical representation organizes diagram elements using local coordinates and symbolic ports, while Spatial RLSD incorporates topological contracts and browser-based geometric diagnostics to improve spatial consistency during training. We construct Text2SVG-11K, containing 11,511 methodology-to-SVG pairs, and Text2SVG-Bench, a benchmark of 500 academic diagrams. Experiments on Text2SVG-Bench and PaperBananaBench show that PaperAvocado achieves Overall scores of 94.35 and 65.8, respectively, outperforming existing academic diagram generation baselines. Our model also achieves 98.4% Non-Overlap and 100.0% Port Attachment, with a single-pass generation latency of 1.20 seconds. These results demonstrate the effectiveness of combining hierarchical representations with spatial self-distillation for editable academic diagram generation.
