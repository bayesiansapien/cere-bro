---
source: farmer/huggingface
farmed: 2026-12-03T10:37:00+05:30
arxiv_id: 2612.00485
url: https://huggingface.co/papers/2612.00485
arxiv_url: https://arxiv.org/abs/2612.00485
date: 2026-12-02
---

# Context Clash: Prevalence and Limits of Lightweight Detectors for Cross-Tool Coding-Agent Instruction Conflicts

Repository-level instructions act as persistent configuration for coding agents, yet projects increasingly maintain parallel files for different tools. These files can appear reasonable in isolation while prescribing incompatible actions. We estimate how often such cross-tool conflicts occur and test whether lightweight screeners can distinguish them from legitimate tool-specific guidance. Two annotators independently reviewed every eligible file pair in a probability sample of 128 repositories, followed by evidence-based adjudication. Conflicts affect roughly one in five eligible repositories and most often concern commands or toolchains. Under either annotator's independent labels, the lower confidence bound stays above one in ten. We evaluate lexical similarity, natural language inference (NLI), and a structured-atom model on a repository-disjoint held-out benchmark. At thresholds chosen to target high precision, each recovers at most one held-out conflict. In an exploratory post hoc analysis, the 37 pairs that NLI ranks highest contain 13 of the 23 held-out conflicts, which suggests NLI could help prioritize human review. These results establish cross-tool inconsistency as a measurable maintenance problem and provide a benchmark that separates conflicts from legitimate tool-specific differences.
