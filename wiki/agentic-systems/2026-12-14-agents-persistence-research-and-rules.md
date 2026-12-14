# Three agent evaluations: research, persistence, and process rules

**TL;DR.** Three papers surfaced on X this window, all showing that single-task benchmark scores overstate how agents behave in real work. Mini-Frontier-Lab (Meta) finds the best agent reaches the expert target in 3.4% of trials on real LLM training research. No Reset (Meta) finds agents change behaviour when tasks run back to back in one session. A Microsoft study finds coding agents follow only about half of their written process rules.

## Mini-Frontier-Lab ([arXiv 2612.17333](https://arxiv.org/abs/2612.17333))
- 29 open-ended tasks across pretraining, fine-tuning, RL and serving. Each runs on 8 GPUs for 3 to 14 hours against a human-expert target (the "frontier bar").
- A 5-task chain asks the agent to build a chat model from random weights, carrying each deliverable into the next task.
- Across 8 frontier agents the best, Claude Fable 5.2, hit the expert target in 3.4% of trials. After reading a result, agents changed approach only 4% of the time.

## No Reset: Evaluating and Training Persistent Agents on Task Sequences ([thread](https://x.com/rohanpaul_ai/status/2132252980418322738))
- Sequential GAIA2 and SWE-Bench Pro: up to 40 tasks in one session, same tasks and graders.
- Opus 4.6 and GPT-5.4 stay near independent baselines. DeepSeek v4 Pro loses 5.9 points on average. Every model writes up to 60% fewer output tokens and explores less. Agents reuse earlier scripts but carry unchecked assumptions forward. Thread summary adds that a 1M-token context made every model worse.
- Sequential RL (Seq-RL) trains inside persistent sessions. On unseen SWE-Bench Pro the gap shrinks to 6.0 points versus 21.9 for single-task RL.

## Process rules (Microsoft, "Coding Agents (Don't) Adhere to Process Requirements")
- 771 rules from 51 sources (skills, AGENTS.md style files), 4 models in mini-SWE-agent on 100 SWE-bench Pro tasks.
- Under the original rules models followed only 38.4% to 52.5% of checked rules. With a rule deleted they still followed it 28.2% to 42.4% of the time, so the written rule explains only part of behaviour.

## Relation to the wiki
- Adds to [agent benchmarks](agent-benchmarks.md): reset-per-task evaluation is a measurement gap.
- Adds to [agent harness engineering](agent-harness-engineering.md): rules in files are advice, not enforcement. Enforce during the run.
- Cost angle: shorter outputs in long sessions look like savings but come with skipped checks.

Sources: X threads by @rohanpaul_ai (abstract text captured via linked arXiv pages). Social-only reading; full papers not read.
