---
source: farmer/huggingface
farmed: 2026-12-24T05:04:31+00:00
arxiv_id: 2612.34255
url: https://huggingface.co/papers/2612.34255
arxiv_url: https://arxiv.org/abs/2612.34255
date: 2026-12-23
---

# VS-Code Bench: Evaluating Coding Agents as General-Purpose Visual Problem Solvers

Visual generative models based on diffusion or flow matching produce high-fidelity images and videos by aligning prompts with visual content in learned latent spaces. These spaces are opaque: when generation or editing fails, the error is difficult to trace directly to its source or correct in isolation. In contrast, programs offer an explicit, compositional alternative. Building on this explicit representation, coding agents powered by multimodal large language models can reason about a scene and compose it from visual primitives (e.g., in SVG, Pillow, or Blender), enabling precise control over task requirements while making individual drawing operations traceable to editable code. Moreover, executable code provides a shared interface for image and video generation, editing, and pixel-level prediction, allowing language models to tackle all task types through the same autoregressive next-token prediction mechanism. To study how well coding agents turn reasoning into visual outputs through code, we introduce ViSual-Code Bench (VS-Code Bench), extending multimodal evaluation beyond visual understanding to visual production and pixel-level prediction. VS-Code Bench comprises 1,373 instances, with 523 for image generation and editing, 500 for video generation and editing, and 350 for seven pixel-level vision tasks. We compare language models against open-source visual generative models and task-specific vision models using source-derived evaluation criteria, with documented adaptations. Coding agents excel at structured tasks and can even transfer styles across subjects. Their strengths extend to pixel-level prediction, where GPT-6.3 Astra with Codex beats specialists on five of seven tasks, though its denoising lead hinges on one exact reconstruction. Yet visual generators still lead on some appearance and motion metrics, pointing to a gap between precision and realism.
