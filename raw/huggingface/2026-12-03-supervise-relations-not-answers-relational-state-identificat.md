---
source: farmer/huggingface
farmed: 2026-12-04T05:05:26.130121+00:00
arxiv_id: 2611.41228
url: https://huggingface.co/papers/2611.41228
arxiv_url: https://arxiv.org/abs/2611.41228
date: 2026-12-03
---

# Supervise Relations, Not Answers: Relational State Identification for Spatial World Models

Spatial answers do not uniquely determine the world they describe: two visual histories can agree on when a sink and a plant appeared together but not on which way the observer turned. Trained on one answer at a time, a model can therefore merge histories that other questions must tell apart, which we call query-induced state aliasing. We instead cast spatial representation learning as relational state identification: a representation should keep every distinction that a family of grounded operations needs. WorldIDE, an 8B vision-language model fine-tuned on four complementary relation families (categorical, metric, trajectory, and observer motion) with source-verifiable targets, improves mean accuracy on OST-Bench, UCS-Bench, and SIS-Bench by 13.25 points over its matched base model. Controlled history pairs show that WorldIDE better separates histories that differ in timing, and geometric probes find that models with similar accuracy can recover spatial quantities with different consistency. In short, relations teach what single answers leave out, and probes reveal what accuracy alone hides.
