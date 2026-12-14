# Reasoning Models Are Already NeuroSymbolic (Subbarao Kambhampati, NeurIPS 2026 NEMO workshop)

**Channel:** Subbarao Kambhampati
**Published:** 2026-12-12
**Source:** https://www.youtube.com/watch?v=FRaOSnUkTs0

## TL;DR
LLMs, reasoning models, and agents are already external neurosymbolic systems: symbolic in, symbolic out. Reasoning models are best understood as LLM-Modulo (LLM generator plus external verifiers) with the verification loop distilled into the weights through post-training on verified synthetic data. Internal reasoning need not be symbolic.

## Key Takeaways
- Two senses of neurosymbolic: internal symbolic reasoning vs external symbolic interface. Humans are the second kind. LLMs already are.
- Base LLMs fail planning even on Blocks World, and badly on obfuscated variants (renamed actions, random strings), showing completion, not planning.
- LLM-Modulo: generate, then test with external verifiers (VAL for PDDL plans, Python interpreter and unit tests for code, Lean for proofs, learned or rubric verifiers as partial checks). Gives guarantees modulo the verifiers.
- LLMs cannot reliably self-verify. Self-critique can worsen answers. Complexity arguments that verification is easier than generation often fail for LLMs because difficulty tracks training distribution.
- Marvin Minsky framing: intelligence is moving test into generate. Post-training does this offline: generate problems, solve via generate-test, keep verified traces, fine-tune. RLVR is LLM-Modulo plus learning.
- The architecture did not change. Models become better generators, so fewer test-time iterations are needed.
- Agents interleave think and tool-call blocks. Tool calls are sensing or causative actions in a possibly non-ergodic world, so a bad call can be irreversible. Benchmarks are mostly ergodic, which hides the safety issue.

## Architecture & Optimization Mechanics
- Compute tradeoff: test-time generate-test loop buys accuracy and guarantees at latency. Post-training amortizes the loop into weights but only on the training distribution.
- Short companion (Empty Mazes, separate page): token length tracks distance from training distribution, not problem difficulty.
- For distillation and routing: verifier-filtered traces are the high-value data. A cheap verifier is what lets a small model be trusted on a class of tasks.

## Grounded Context (Web Enrichment)
The position matches Kambhampati's "Stop Anthropomorphizing Intermediate Tokens" paper (arXiv 2504.09762, ICML 2026 proceedings), which argues intermediate tokens are not faithful thinking traces and frames verification methods under LLM-Modulo. The talk is a synthesis, not new evidence. The claim that "RLVR is LLM-Modulo plus a learning stage" is a clean framing but glosses over exploration dynamics and reward hacking. His ergodicity point about agent safety is the most underappreciated and testable idea.

## Real-World Application / Actionable Step
- For routing: route to the cheap model only where an external verifier (tests, schema check, solver) can catch failures, and escalate on verifier failure.
- For distillation: build teacher traces with generate-test and keep only verified ones.
- For agents: classify tools as reversible or not, and gate irreversible calls behind verification.
