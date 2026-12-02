---
source: farmer/huggingface
farmed: 2026-12-02T12:00:32.766589+00:00
arxiv_id: 2611.36611
url: https://huggingface.co/papers/2611.36611
arxiv_url: https://arxiv.org/abs/2611.36611
date: 2026-12-01
---

# Iris Content Guard: Conversation Review at Scale

Teams that review logged conversations between users and AI assistants need a classifier that catches policy violations without flooding reviewers with safe content, at a cost low enough to run over large volumes of logs. We introduce Iris Content Guard (ICG), an open-weight safety classifier that scores user requests and assistant responses across 14 harm categories in a single forward pass, reading no policy prompt and generating no text. We built ICG by pruning an in-house mixture-of-experts language model to 18 layers (28.7B total parameters, 3.2B active per token) and fine-tuning it on labeled conversations and soft targets distilled from a larger teacher model. Because ICG outputs continuous scores rather than written verdicts, teams can set a threshold to match their false-positive budget. On our Iris Safety Evaluations (ISE) benchmark, ICG achieves higher F1 than all seven open safeguard and general-purpose models we tested, reaching 88.8% on requests and 89.0% on responses while using about 2 to 14 times less compute per item. When each model may flag at most 5% of safe items, ICG catches 78.6% of harmful requests and 93.2% of harmful responses, ahead of 66.1% and 65.7% for the next best models; prompted reasoning models drop sharply under this limit because their verdict probabilities cluster near 0 or 1. Across ten public safety benchmarks filtered for agreement with our policy, ICG leads all specialized classifiers and matches much larger reasoning models at a fraction of their compute. We release ICG's weights under the Apache 2.0 license.
