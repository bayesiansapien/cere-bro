---
source: farmer/huggingface
farmed: 2026-12-04T05:05:26.123329+00:00
arxiv_id: 2612.03329
url: https://huggingface.co/papers/2612.03329
arxiv_url: https://arxiv.org/abs/2612.03329
date: 2026-12-03
---

# Fantastic ML Discoveries and Where to Find Them: Expert-Verified Evaluation of Agents at the Frontier of ML Research

Large language models (LLMs) now make superhuman progress in fields with reliable verification, like mathematics and theoretical computer science. In empirical machine learning (ML), LLMs have not yet made such a breakthrough, because the field lacks trustworthy verification of progress. Benchmarks for AI-driven ML research have proliferated, but many are built automatically or by crowdsourcing, with limited involvement and validation by domain experts, and recent audits report issues in many of them. We introduce FantasticML, an expert-verified benchmark at the active frontier of ML research, with 48 tasks whose questions are among the most significant and active across its subfields in 2026. Each task re-establishes the frontier of its field by reproducing the competing methods up to the current state of the art. Its environment tests generalization and transfer, lets an agent change anything the question concerns and withstands reward hacking. At least two experts from the relevant field are deeply involved in every aspect of each task, holding it to the field's own standards. We also propose the first scoring rule that models how a research field actually progresses without heuristic anchors. Our results show that frontier LLMs develop methods that outperform the human state of the art on nearly every task. Expert review finds some non-trivial improvements and a few new mechanisms. Most methods, however, show breadth more than depth, exploiting existing techniques without diagnosing why existing methods fall short. All tasks still leave ample headroom above these methods, and we will maintain FantasticML as an open, living benchmark that tracks progress on each research question. To facilitate more efficient model development, we also develop FanML-Alchemy, a lightweight question-answering dataset that predicts a model's performance without agent runs.
