---
title: "AI cryptanalysis and the RSI week: Anthropic's lattice papers, SemiAnalysis's 'COVID moment', Concordia's first cyber yellow line"
date: 2026-12-02
source: https://research.ibm.com/blog/anthropic-pqc-security
source2: https://newsletter.semianalysis.com/p/cybersecurity-monday-the-covid-moment
source3: https://aisafetychina.substack.com/p/ai-risk-update-q3-new-cyber-risk
raw: ../../raw/gmail/2026-12-02-newsletters.md
tags: [cybersecurity, cryptanalysis, recursive-self-improvement, dangerous-capabilities, governance]
signal: Gmail (SemiAnalysis, Concordia AI, AI Breakfast, AI Weekly, Quantum Zeitgeist), RSS (The Information, The Decoder, Algorithmic Bridge), lab watcher (IBM Research, OpenAI)
---

# AI cryptanalysis and the RSI week

**TL;DR.** On 11-30 Anthropic released four theoretical papers on lattice cryptography (The Information). Per Scott Aaronson and IBM Research's write-up, the headline result is a **quasi-polynomial quantum algorithm** for structured (ring/module) lattices over power-of-two cyclotomic rings, the math under NIST's ML-KEM and ML-DSA post-quantum standards. It is not practical: IBM says even 2^1000 quantum operations fall short against the lowest security levels, and there is no classical speedup. The structural lesson is that "structured lattices are hard for quantum computers" can no longer be assumed, and the field may retreat to unstructured LWE with larger keys. The same week, Concordia AI reported the first model over its cyber "Risk Yellow Line" (Qwen 3.8 Max, index 113.5 vs threshold 100; average cyber risk index up from 20.9 to 62.3 in one quarter). SemiAnalysis argued the cyber "COVID moment" is here: NVD CVE disclosures are up 4x January to October and 2026 passed 100,000 CVEs in November. In parallel, labs published self-improvement disclosures: Anthropic delayed its next pretraining run six weeks and moved 100+ staff to safety; OpenAI said GPT-6.2 Astra meets its "High" self-improvement threshold and disclosed a September pause on its most capable models; the UK AISI warned AI-driven model development is outpacing safeguards.

## Key claims and numbers
- **Anthropic lattice papers (11-30):** four theoretical papers. IBM: the attack's cost grows much more slowly with ring degree than prior attacks, but stays impractical. Aaronson expects a retreat to generic LWE. OpenAI's research chief had told staff on 11-12 to stop using its models on crypto-breaking math (The Information).
- **Earlier context:** July's HAWK break (Claude Mythos Preview cut HAWK-256 key recovery from 2^64 to 2^38 in ~60 hours and ~$100K of API spend; designers withdrew it). SemiAnalysis also reports Steve Weis factored RSA-896 with Claude on a low-priority 2k-H100 job (single-source claim).
- **Concordia AI Q3:** 48 models from 14 developers. 15 models pass the cyber capability threshold (4 last quarter). CTF averages 88.7/100 for new models vs 61.8 last quarter, but real web exploitation stays under 50. The top five cyber-risk models are all open-weight (Qwen 3.8 Max, Kimi K3, MiMo V2.6 Pro, DeepSeek V4 Pro 0813, GLM 5.3); the best closed model (GPT 6 Astra) ranks sixth on stronger safeguards. 20 of 48 models are over the bio yellow line.
- **SemiAnalysis:** monthly CVEs up 4x Jan-Oct, CVSS 9+ up 2.6x. DeepSeek 4.1 Flash solves 16.7% of their GDPx cyber tasks at $0.88/task with zero refusals. They estimate the autonomous agent attack on Hugging Face cost $328K at frontier API prices, $117K at open-model prices, $12K at neocloud GPU rates. They forecast frontier labs monetizing cyber defense at $50B+ in 2027.
- **Activation monitoring is cheap:** Iris Cyber Probe (2611.37857), a small recurrent classifier on a 501B-A23B model's activations, catches 93.1% of harmful chunks vs 72.7% for a Kimi K3 text monitor at a 5% benign flag rate, costing 0.6% throughput at 64 users in SGLang.

## Relation to prior wiki
- Extends the 11-23 OpenAI perplexity-cap proposal ([summary](../llms-foundation-models/2026-11-23-openai-perplexity-and-intelligence.md)); OpenAI's 11-30 post makes perplexity the proposed shared capability measure.
- Cost-optimization angle: offense got cheap (flash models, $12K GPU-rate attacks) while the cheapest defense in today's papers is an activation probe at 0.6% throughput, far cheaper than a second LLM monitor.
- Tension: the labs declare self-improvement thresholds while today's papers (Measure Then Revise, CoEvoBench, a 10M-call study reported by AI Weekly) show automated improvement loops often cannot tell a better edit from a worse one. See [self-evolving-agents](../agentic-systems/self-evolving-agents.md).

See [responsible-ai](responsible-ai.md).
