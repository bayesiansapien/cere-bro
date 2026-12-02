---
source: farmer/huggingface
farmed: 2026-12-02T12:00:32.766085+00:00
arxiv_id: 2611.37857
url: https://huggingface.co/papers/2611.37857
arxiv_url: https://arxiv.org/abs/2611.37857
date: 2026-12-01
---

# Monitoring Activations for Real-Time Detection of Cyber Misuse

A large language model (LLM) that helps a defender secure a system can also assist a user attempting to compromise it. To prevent harmful misuse of LLMs, monitors can be used to recognize when a user starts misusing it and when the LLM starts to provide harmful assistance. However, using a second LLM to check each step of an agentic interaction adds significant inference cost and latency often making this impractical. We introduce Iris Cyber Probe (ICP), a small recurrent classifier that reads the deployed model's activations at every token. We train ICP on top of Beam-501B-A23B using over a million labeled chunks of agentic traces sourced from automated red teaming and vendors where labels identify harmful user requests and model assistance. ICP detects 93.1% of harmful test chunks compared with 72.7% from a Kimi K3 text monitor, when calibrated to flag at most 5% of benign validation traces. For practical real-time use, we integrate ICP into vLLM and SGLang. With SGLang, we measure only a 0.6% reduction in output throughput at 64 concurrent users when the probe runs on one additional GPU.
