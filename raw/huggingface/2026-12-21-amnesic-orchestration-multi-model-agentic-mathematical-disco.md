---
source: farmer/huggingface
farmed: 2026-12-22T10:34:23.572028+05:30
arxiv_id: 2612.29781
url: https://huggingface.co/papers/2612.29781
arxiv_url: https://arxiv.org/abs/2612.29781
date: 2026-12-21
---

# Amnesic Orchestration: Multi-Model Agentic Mathematical Discovery on Small Token Budgets

Current autonomous research systems follow two designs: single-model extended thinking that runs one continuous reasoning trace for hours per problem, or context-engineered multi-agent loops that pass growing narrative summaries across turns. We audit 809 long-context sessions (74,175 planner steps, 123,786 tool calls) and 44 cross-platform transcripts (82.14 MB). Exact file-edit recall stays flat through 510k active prompt tokens (98.11% above 500k versus 98.34% at 100k to 200k, r = +0.0081). Long sessions stall from Frame Lock. Past 200k transcript characters, one untested reduction stop cuts subsequent tool calls by 32.4%, and auto-compaction copies dead coordinate choices and unproved impossibility claims into every restart. We present Amnesic Orchestration, an operating method implemented in LABRAT and ChatSnap that discards assistant prose at episode and model boundaries. Short waves (97,067 median output tokens across 1,916 math episodes) coordinate across Gemini 4 Carbon, GPT-6.2/6.3 Astra, Claude Fable 5.2 / Opus 5.5, Nous Research Hermes 4 / Hermes Agent, and Qwen4 using 1.8k-token zero-LLM Carry seeds (Context Shedding), 50/50 full/amnesia splits, disjoint structural lenses, multi-ring code falsifiers, and zero-import [] Lean 4.37.0 kernel checks. Across 85 rounds, this method proved 2,032 zero-import Lean 4 theorems (<58s bare-kernel replay), including a 12-multiplication division-free monic cubic resultant over any commutative ring (cutting elliptic-curve ZK witness tables 3.73times from 817 to 219 columns), < 2^{0.3400n} all-density modular subset-sum, and 3.18times 10^6times elliptic doubling-orbit compression.
