---
source: farmer/huggingface
farmed: 2026-12-03T10:37:00+05:30
arxiv_id: 2612.00173
url: https://huggingface.co/papers/2612.00173
arxiv_url: https://arxiv.org/abs/2612.00173
date: 2026-12-02
---

# TerminalWorld Multimodal: Agentic Terminal Use Is Visual

Terminals play a central role in computer use, yet they have been largely overlooked by existing multimodal research. One might assume that terminal interaction is simply a textual sequence-to-sequence problem, naturally suited to a language model issuing shell commands and reading character streams. Yet we argue that the terminal is inherently a visually rich environment: modern Terminal User Interface (TUI) applications render complex two-dimensional displays and animations, supporting tasks across 3D modeling (e.g., CAD design, mesh segmentation), scientific research (e.g., protein structure analysis, gene sequence alignment), and real-time control (e.g., strategy gaming, cluster monitoring).
  In this work, we introduce TerminalWorld Multimodal, a benchmark of 365 tasks across 60 TUI applications in 12 categories, in which an agent must accomplish a terminal goal by observing the rendered screen and acting through keystrokes and mouse input. Comprehensive experiments across 12 frontier multimodal models on the hard subset of 200 tasks show that current agents still struggle: the strongest proprietary model, GPT-6 Astra, solves only 45.5% overall, and open-weight models reach at most 12.0%. Although most models already handle routine software and system tasks well (up to 70.0%), even the best model solves fewer than half of the scientific tasks (47.8%), and its success rate drops further when tasks span multiple applications (31.8%) or require real-time control (23.3%). Project page: https://terminalworld.ai/multimodal. Code and benchmark data are available at https://github.com/terminalworld/TerminalWorld-Multimodal.
