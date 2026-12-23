---
source: farmer/huggingface
farmed: 2026-12-23T12:03:29+05:30
arxiv_id: 2612.33947
url: https://huggingface.co/papers/2612.33947
arxiv_url: https://arxiv.org/abs/2612.33947
date: 2026-12-22
---

# ProgramBench Pro: Can Coding Agents Rebuild Real-World GUI Applications?

Coding agents have made substantial progress in bug fixing and feature development, yet their ability to independently build complete, real-world software remains insufficiently evaluated. Existing benchmarks either rely on predefined codebases and specifications, restrict black-box reconstruction to CLI tools, or evaluate isolated UI rendering rather than complete end-to-end workflows. To close this gap, we introduce ProgramBench Pro, a benchmark of 37 mature applications spanning 5 categories: full-stack web, browser front-end, desktop document, desktop media, and terminal TUI. Agents explore reference software through a black-box interface and build an independent implementation within eight hours, without access to source code, feature lists, or hidden tests. Evaluation is organized into episodes, each covering one complete usage scenario: an agentic verifier judges frontend behavior, deterministic scripts check backend state, and an episode earns credit only if all of its checkpoints pass. Across 21 model-effort combinations of 11 frontier models, the best score is 69.1, and 7 models score below 35 at their best configurations, indicating that current models still fall well short of independently developing complete software. Further trajectory analysis and ablations show that models overlook complex behavioral variants, struggle to develop desktop applications that rely on visual interaction, and frequently misjudge remaining time and completion. Multi-agent orchestration that combines parallel exploration, distributed implementation, and differential verification improves behavioral coverage. Overall, ProgramBench Pro provides a unified benchmark for studying real-world application development, long-horizon planning, and reliable self-verification.
