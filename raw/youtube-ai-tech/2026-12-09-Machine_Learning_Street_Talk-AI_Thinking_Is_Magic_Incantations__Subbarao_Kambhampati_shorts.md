# AI Thinking Is Magic Incantations | Subbarao Kambhampati #shorts

**Channel:** Machine Learning Street Talk
**Published:** 2026-12-09
**Source:** https://www.youtube.com/watch?v=kHl9EFwa5AY

## TL;DR
Kambhampati argues reasoning tokens are "incantations" the model learns because they raise the probability of correct solution tokens under a verifier, not human readable thoughts. That also explains why distilling from another model's traces works, and he sees an ethical asymmetry in labs training on public knowledge while keeping traces proprietary.

## Key Takeaways
- Intermediate tokens are optimized to help predict solution tokens that pass the verifier, with no requirement of meaning to a human.
- Trace distillation works because incantations transfer, tied loosely to the Platonic representation hypothesis (models converge to similar representations).
- If traces were declarative knowledge, withholding them while taking humanity's knowledge would be hypocritical. If they are incantations, they are less like knowledge.

## Architecture & Optimization Mechanics
- Implication for inference cost: if traces serve as learned compute scaffolding rather than semantic reasoning, then length and content are tunable. Pruning, truncating or compressing traces may preserve accuracy so long as the verifier signal is kept.
- Implication for distillation: student models can learn from teacher traces whose semantic validity is unchecked. Quality filtering should be by outcome, not narrative plausibility.

## Grounded Context (Web Enrichment)
This echoes two Kambhampati group papers: "Stop Anthropomorphizing Intermediate Tokens as Reasoning/Thinking Traces" (arXiv 2504.09762) and "Beyond Semantics: The Unreasonable Effectiveness of Reasonless Intermediate Tokens" (arXiv 2505.13775, NeurIPS 2026 poster). The second trained small transformers from scratch on verifiable planning traces, and models trained on corrupted, irrelevant traces performed comparably to correct traces and sometimes generalized better. GRPO raised solution accuracy without improving trace validity. Caveat: experiments are small models on maze/planning tasks, and extending this to frontier models like R1 is an inference, not a demonstrated result. The ethics argument is an opinion and legally contested, not an empirical finding. The "stealing traces" claim (the Platonic hypothesis link) is speculation here.

## Real-World Application / Actionable Step
- Run an ablation: train or prompt with shortened or shuffled traces and measure solution accuracy. If accuracy holds, cut thinking token spend and latency.
- In distillation pipelines, filter teacher traces by verifier outcome and test whether trace content (not just length) matters.
