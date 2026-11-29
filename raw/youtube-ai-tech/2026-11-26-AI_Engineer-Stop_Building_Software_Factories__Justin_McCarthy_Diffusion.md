# Stop Building Software Factories (Justin McCarthy, Diffusion)

**Channel:** AI Engineer
**Published:** 2026-11-26
**Source:** https://www.youtube.com/watch?v=1S4hx3wgvBE

## TL;DR
McCarthy built StrongDM's autonomous software factory (started July 2025 on Claude 4) and now runs Diffusion. His argument: agent loops only work when a strong feedback signal closes the loop. So point factories at **brownfield** systems, where customers, usage and support tickets already define the "promises," and give them an objective that needs no taste: **"same but faster, cheaper, safer."** Don't industrialize **greenfield** discovery, where you don't yet know what you want. Once code supply is near free, the bottleneck moves to demand. Engineers should build a **"demand factory"**: agent-driven market questioning, synthesis, experiment scheduling, and SKU and brand-envelope expansion. The demand-factory half is admittedly undeveloped ("I don't really know what a demand factory is").

## Key Takeaways
- **Promises as loop targets:** Features, price, security and performance are each a "promise" you never want to regress. Encode each one as a closed loop, input → output → feedback. Cut the feedback leg and, like an amplifier, you amplify noise.
- **Brownfield factory properties:** It's continuous (commits 24/7 with no daily or weekly seasonality), background, and self-stabilizing from runtime signal. He claims about **one week** to stand one up.
- **Factories simplify over time:** Skills get shorter and harnesses get more general as models improve. His analogy is SpaceX Raptor 1 → 2, more performance and fewer parts. If you can barely get it working today, the next model version will smooth it out.
- **"Better" doesn't belong in the factory.** Faster, cheaper and safer are Pareto-safe objectives. "Better" needs intent and taste, so it belongs to human-led discovery.
- **Too much working code is the new problem.** Customers wanted gross margin, customers and differentiation, not more buttons. Rate-match demand systems to production systems.
- **Demand factory:** Agents prioritize which market questions to ask, synthesize and re-rank answers overnight, and allocate finite experimental bandwidth (for example, price elasticity tests). Expand inside your "brand envelope": the energy-drink analogy works, motor oil doesn't. Then more SKUs → product lines → acquire competitors.

## Architecture & Optimization Mechanics
- **The core insight is control-theoretic.** Autonomous loops converge only when the objective is measurable and the feedback is dense. Latency, cost, security findings and regression suites qualify. Product taste doesn't. This is the same reason RL on verifiable rewards works and RL on vibes doesn't.
- **Optimization work is the ideal brownfield factory.** Inference serving has crisp promises: p50/p99 latency, tokens/s per GPU, $/1M tokens, accuracy on a golden set. "Same but faster and cheaper with no quality regression" is literally the spec for quantization, pruning, kernel tuning and routing-threshold sweeps.
- **The quality gate is the whole game.** StrongDM's factory treats code as opaque and infers correctness only from externally observed behavior (specs plus scenarios). If your eval only covers accuracy, an agent "optimizing" a model will happily trade calibration or tail-latency for throughput.

## Grounded Context (Web Enrichment)
The background checks out. McCarthy co-founded StrongDM and was its CTO. The StrongDM AI team formed **July 14, 2025**, building "non-interactive development where specs + scenarios drive agents that write code, run harnesses, and converge without human review." His public benchmark was provocative: "if you haven't spent at least $1,000 on tokens today per human engineer, your software factory has room for improvement." Diffusion as his new company is confirmed only by a conference speaker page so far. The talk is also partly a sales pitch ("we're standing by to help").

The "brownfield is safe" claim needs a caveat. 2026 empirical work shows that AI-generated code carries persistent debt. A March 2026 SMU study found over **100,000 AI-introduced issues** still unresolved in GitHub repos, mostly code smells. GitClear's 623M-change analysis found **duplication up 81%** and moved (refactored) code down from 21% of changed lines in 2022 to **3.8% in 2026**. A factory that optimizes "faster, cheaper" without a maintainability promise will rack up exactly this debt. Add maintainability as an explicit promise rather than assuming the runtime signal covers it. The one-week setup claim is anecdotal.

## Real-World Application / Actionable Step
- **Stand up a brownfield optimization loop on your serving stack.** Define promises as hard gates: golden-set accuracy within ε, p99 latency, $/1M tokens, plus a calibration check (ECE) for routers. Let an agent iterate nightly on quantization configs, vLLM flags and routing thresholds. Accept only Pareto-dominant changes.
- **Keep research ideas out of the factory.** New routing architectures or MoE pruning schemes are greenfield. Explore them by hand, then hand the winning config to the loop for hardening.
- **Track agent-induced debt.** Add duplication and complexity metrics to the gate, given the GitClear trend.

Sources: [EAIS Charlotte 2026 speaker page](https://eaischarlotte2026.sched.com/speaker/justin_mccarthy.29xiwcti), [StrongDM AI Software Factory](https://factory.strongdm.ai/), [N47: The builder's new superpower](https://n47.com/insights/the-builders-new-superpower), [StrongDM (Wikipedia)](https://www.Wikipedia.org/wiki/StrongDM), [arXiv 2603.28592: Debt behind the AI boom](https://arxiv.org/abs/2603.28592), [LeadDev on GitClear](https://leaddev.com/?p=34362), [The New Stack on GitClear](https://thenewstack.io/?p=22836704), [TechCrunch: coders refusing to work without AI](https://techcrunch.com/2026/05/29/coders-are-refusing-to-work-without-ai-and-that-could-come-back-to-bite-them/)
