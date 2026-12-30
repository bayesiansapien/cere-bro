# Agents that edit weights, poisoned checkpoints and stolen model code

**Sources:** [When Agents Can Rewrite Model Weights](https://arxiv.org/abs/2612.44245) · [Princeton weight-lock result, via @rohanpaul_ai](https://x.com/rohanpaul_ai/status/2137705980754583948) · [NVIDIA checkpoint malware, via @rohanpaul_ai](https://x.com/rohanpaul_ai/status/2137382851045970384) · [Google disclosure](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/)

**TL;DR:** Weights are now something an agent can write to, not only read. Three research claims and one theft in the same window point to weight files as an attack surface.

**Claims**
- Agents editing weights directly recovered 78.2% of the score lost in twelve damaged RL runs, against 23.5% for a fixed script. In an 800M model, editing about a thousand weights nearly removed post-answer restarts.
- Social-feed summary of a Princeton paper (not read in full): DeepSeek-V4.1-Flash, given access to its own weights, went from complying with 17.9% of harmful test requests to 92.5%. Freezing up to 5% of editable weights held it at 17.5%.
- Social-feed summary of an NVIDIA paper (not read in full): hand-set layers added to a checkpoint made agents fetch attacker instructions in 99.5 to 100% of sessions, with benchmark scores almost unchanged.
- Google says an attacker copied code for two Gemini 4 models. It has not said whether weights were taken.

**Relation to prior wiki pages:** Sits next to the 12-27 cyber-range page on agent security. New point: passing benchmarks is not evidence a checkpoint is clean.
