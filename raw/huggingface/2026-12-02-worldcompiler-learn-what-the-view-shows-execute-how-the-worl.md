---
source: farmer/huggingface
farmed: 2026-12-03T10:37:00+05:30
arxiv_id: 2611.41237
url: https://huggingface.co/papers/2611.41237
arxiv_url: https://arxiv.org/abs/2611.41237
date: 2026-12-02
---

# WorldCompiler: Learn What the View Shows, Execute How the World Changes

Streaming video models answer questions while a scene unfolds, and many answers depend on what is no longer in view, such as a plant seen before the camera turned away. Answering therefore requires a world state that every observation updates, yet the same observation may increment a count, establish a lasting fact, or revise a transient attribute. Current systems keep more of the past accessible through memory, retrieval, or compression, but direct-answer supervision still makes a model decide in one step what an observation shows and how it changes that state. We call this coupling transition entanglement and argue that it, not access to past frames, limits streaming understanding. We introduce WorldCompiler, which separates the two: a vision-language model predicts only a typed update, and a compiler applies it to a persistent world state under explicit temporal laws. A single frozen system surpasses every published model on StreamingBench, OVO-Bench, and OST-Bench (87.01, 70.09, and 60.29), gaining 16 to 17 points on OVO-Bench exactly where answers depend on earlier observations. Learning what the view shows and executing how the world changes makes streaming state accurate, inspectable, and testable.
