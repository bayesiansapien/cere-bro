---
source: farmer/huggingface
farmed: 2026-12-02T12:00:32.768019+00:00
arxiv_id: 2611.35430
url: https://huggingface.co/papers/2611.35430
arxiv_url: https://arxiv.org/abs/2611.35430
date: 2026-12-01
---

# TACO-Zero: Zero-Shot Multi-Reference Compositional Video Editing

Instruction-based video editing changes a clip with words, and reference images show what words cannot describe. Moreover, users often ask for several edits at once, some with references. Existing editors drop or entangle instructions and their references, and training them to compose edits means rebuilding compositional data for every new task. We instead compose edits zero-shot with a frozen single-instruction editor. Our cross-attention analysis shows: (i) each instruction alone finds its target and lands its edit, (ii) a joint prompt locates every target but entangles the instructions, and (iii) separate contexts keep the edits apart but weaken them, since each region splits its attention over all contexts. Building on these, we propose TACO-Zero (Token Assignment for COmpositional video editing), which encodes each instruction separately and finds its target region from cross-attention over a few denoising steps. It then renders all edits at once, assigning each region's video tokens to attend only to its own instruction and reference. TACO-Zero plugs into cross-attention DiTs and MMDiTs without any additional training. Since existing benchmarks lack references or thin out as the number of instructions grows, we build TACO-Bench, a benchmark with 500 records balanced over two to five instructions and one to five references, and each instruction scored on its own. TACO-Zero lifts the share of landed edits from 24.51% to 37.20% on Kiwi-Edit and from 54.11% to 57.37% on JoyAI-Video-Edit.
