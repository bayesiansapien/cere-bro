---
source: farmer/huggingface
farmed: 2026-12-16T10:35:25+05:30
arxiv_id: 2612.19911
url: https://huggingface.co/papers/2612.19911
arxiv_url: https://arxiv.org/abs/2612.19911
date: 2026-12-15
---

# CG-DIS: Confidence-Gated Dynamic Inference for Energy-Efficient Large Language Models on Consumer Laptops

Consumer laptops can now keep a small and a large language model resident on one GPU, but answering every request with the large model costs 4.6 times more energy. Routers that pick the model from the prompt barely help: across five benchmarks they gain less than 0.6 points over random routing, because for two models of the same family the prompt says little about which model is needed. We present CG-DIS, a confidence-gated dynamic inference system that lets the small model answer first and escalates only when its probability for its own answer falls below a calibrated gate, with no router model and no extra memory. We prove that at a fixed escalation budget only the ranking of the gate signal matters, give a two-measurement energy model that predicts the measured saving to within one point, and replace brittle temperature thresholds with a battery- and thermal-aware controller with hysteresis. In a prospective test on an RTX 5060 laptop with Qwen2.5-1.5B and -7B, on 4,000 questions unseen during calibration and with GPU energy measured through NVML, CG-DIS keeps 60.3% of requests on the small model, cuts energy by 40.8% and answers 45% faster for 2.9 points of accuracy. It is 2.4-3.6 points more accurate than prompt routers, including RouteLLM-BERT (p<10^{-6}), and spends 43 J per additional correct answer against 61-79 J.
