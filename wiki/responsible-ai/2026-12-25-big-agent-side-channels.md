# Big Agent is Watching You (BenchImpossible)

**Date:** 2026-12-25 · **Source:** [arXiv 2612.39025](https://arxiv.org/abs/2612.39025), HuggingFace and Kurate · **Raw:** `raw/huggingface/2026-12-25-big-agent-is-watching-you-an-empirical-study-of-things-that.md`

**TL;DR.** A general coding agent, given recorded signals and one prompt, devises its own side-channel method to recover hidden information across five real-world settings.

## Key claims

- 60 tasks, 15 agent configurations.
- GPT-6.3 Astra: 77.2% average pass rate, 51 of 60 solved at least once in three tries.
- Rejected answers still leak: seven audited occupancy submissions each got at least 46 of 48 hours.
- Gap: recorded data in set scenarios, not live attacks.

## Relation to prior work

Extends agent security on the wiki from attacking software to inferring facts from physical and timing signals.
