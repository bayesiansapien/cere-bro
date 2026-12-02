---
source: farmer/huggingface
farmed: 2026-12-02T12:00:31.655391+00:00
arxiv_id: 2611.38385
url: https://huggingface.co/papers/2611.38385
arxiv_url: https://arxiv.org/abs/2611.38385
date: 2026-12-01
---

# What Compact MoE Models Reveal About Coding Harnesses

Why does the same compact model solve a repository issue in one coding harness but fail in another? Similar scores can conceal different solved issues for the same coding model. We study model-harness cooperation by evaluating four compact open-weight mixture-of-experts models (Qwen3-Coder-30B-A3B, Nemotron-Nano-3-30B, gpt-oss-20b and Gemma-4-26B-A4B) on 413 SWE-bench-Live MultiLang issues using Codex CLI, OpenCode, mini-SWE-agent, SWE-agent and the DeepSeek harness. We describe all configurations as run, with a common-cohort check across three models and four harnesses. Every model and every harness contributes exclusive successes, including on the subset with eligible outcomes and no grader timeouts across all configurations. On 411 jointly eligible issues, Qwen solves 100 in the DeepSeek harness and 101 in SWE-agent, with 63 shared successes. On 59 of the 75 issues with different outcomes, both traces record an edit attempt. The mini-SWE-agent and SWE-agent comparisons extend this pattern to Nemotron and Gemma, while both traces seldom record edits when gpt-oss succeeds under only one harness. Gemma acts on every matched issue in both harnesses, with substantially more retained patches and successes under mini-SWE-agent. Across the full grid, planning share varies most across harnesses, while editing and reading shares vary most across particular model-harness pairings. Paired traces show differences in which files agents edit, what changes they retain and how they continue after tool refusals or failed edits. We publish 8,260 retained results and 8,256 captured trajectories.
