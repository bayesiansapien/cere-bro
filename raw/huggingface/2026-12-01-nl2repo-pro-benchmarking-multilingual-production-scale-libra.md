---
source: farmer/huggingface
farmed: 2026-12-02T12:00:31.649866+00:00
arxiv_id: 2611.38050
url: https://huggingface.co/papers/2611.38050
arxiv_url: https://arxiv.org/abs/2611.38050
date: 2026-12-01
---

# NL2Repo-Pro: Benchmarking Multilingual Production-Scale Library Development Feature by Feature

Coding agents have progressed from writing single functions to resolving issues in real repositories and, most recently, to building entire repositories from natural-language requirements. As these repositories grow to the size of a production library, benchmarks face two challenges: specifying requirements that depend on one another, and measuring how much of a delivery works, which a whole-task verdict misses and a test pass rate can overstate. We present NL2Repo-Pro, a benchmark of 150 tasks built from real libraries with a median of 74 thousand lines of code, spanning five programming languages and 14 project types. Each task specifies a library through an overview document, which arranges its features in dependency layers, and a specification for each feature. From these documents, the agent builds the library from scratch, without network access and without seeing the original repository's tests. These tests then grade the delivery feature by feature: a feature is accepted when every test that directly calls its code passes, and the main score, the Feature Acceptance Rate (FAR), is the share of features accepted. Of the four frontier systems we evaluate, Claude Opus 5.5 is the strongest. It passes 87.2% of the tests but has a FAR of 61.7%, and only 7 of its 150 libraries have every feature accepted. The other three systems reach a FAR of 22.5% to 47.1%. The ranking does not rest on recall: it holds on the 44 repositories created in 2026, where no system writes even 1% of the hidden test names. FAR also separates systems with nearly equal test pass rates: on the 32 tasks where Claude Opus 5.5 and GPT-6.1 Sol both pass at least 95% of the tests, their test pass rates differ by 1.7 points and their FAR by 16.2. Even the strongest system builds most of a production library but rarely a complete one, and getting every feature fully right remains an open challenge for coding agents.
