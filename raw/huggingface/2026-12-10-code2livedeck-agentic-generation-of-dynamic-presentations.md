---
source: farmer/huggingface
farmed: 2026-12-11T13:30:36.237715+05:30
arxiv_id: 2612.11425
url: https://huggingface.co/papers/2612.11425
arxiv_url: https://arxiv.org/abs/2612.11425
date: 2026-12-10
---

# Code2LiveDeck: Agentic Generation of Dynamic Presentations

Existing presentation generation systems focus on static slide appearance, overlooking the animations and interactions of live presentations. While recent code-to-video agents use executable programs to create dynamic visuals, they produce non-interactive videos rather than decks that speakers and audiences can control live. We introduce Code2LiveDeck for live HTML presentation generation, transforming natural language requests into self-contained, browser-executable decks satisfying both visual and runtime behavioral requirements. However, frontier models often omit requested runtime behaviors in their initial outputs, while authoring trajectories that capture inspection and revision with browser feedback remain scarce. We propose LiveDeck, an agentic framework that collects complete authoring trajectories with browser feedback to build LiveDeck-SFT-8k. These trajectories enable supervised fine-tuning of a compact 9B open-weight model to learn generation, revision, and progression. To reduce repeated inspection and revision in code-driven visual authoring, we further employ on-policy self-distillation (OPSD) to distill stage-end revision knowledge into earlier authoring decisions. We also introduce LiveDeckBench, which evaluates runtime animations and user-triggered interactions through live browser execution and multiplicatively combines static and dynamic quality. Experiments reveal a substantial gap between static appearance and runtime behavior across leading LLMs. With OPSD, our 9B model uses 16.1% fewer authoring turns than SFT and also improves its Total score from 50.3 to 54.5. The project page is available at https://ruize-ma.github.io/Code2LiveDeck/.
