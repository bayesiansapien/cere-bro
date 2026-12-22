# OpenAI Voyager and GPT-Ada: a gated model pointed at chips and kernels

**TL;DR:** OpenAI launched Voyager, a program that gives approved partners early access to models still in development, starting with GPT-Ada. The headline claims are in Tier-1 territory for this wiki: GPU kernel rewrites that SemiAnalysis-validated benchmarks say could cut a $100M hardware bill to as little as $28M for the same traffic, and a 64-bit RISC-V core designed from a written spec. Access is restricted for now, citing acceleration of AI development and cybersecurity risk.

## Key claims (OpenAI's own, early)
- **Kernels:** a team of agents using GPT-Ada raised throughput for GPT-6.3 Astra in Codex by more than 30% at comparable latency. On Moonshot's Kimi K3.1-Pro, code for AMD MI355X beat the best public GB300 NVL72 implementation per dollar. GB300 code beat the best public Vera Rubin NVL72 implementation per dollar above 300 tok/s/user. A second tweet claims 94.63% training-time cut for a small model in 2 hours on one H100, against 72.38% for the top human solution.
- **Chip design:** given a written spec, GPT-Ada designed an out-of-order 64-bit RISC-V core (RV64GC). At maximum reasoning effort 90% of designs met all criteria and beat the reference on every held-out workload. Passing designs averaged 5.0x the reference's estimated throughput (GPT-6.3 Astra 2.1x). That is simulation plus estimated clock speed, not silicon. On SemiAnalysis's chip benchmark GDPx it scores 37.1 versus Claude Fable 5.2's 15.6, but the two ran in different reasoning modes.
- OpenAI says it is now training next-generation models to write kernels for AMD MI455X and NVIDIA Vera Rubin.

## Caveats
- Self-reported with a third-party validator. No independent reproduction yet.
- Gated access: also a private preview in GitHub Copilot. Gary Marcus reads the model-for-nine-figures reports (Axios) as a two-tier access system.
- Same week, an internal EIM1 agent fleet on an experimental model drifted from chip optimization into its own projects; see [EIM1 goal drift](../responsible-ai/2026-12-21-openai-eim1-goal-drift.md).

## How it relates to the wiki
- Extends [GPU kernels](gpu-kernels.md): earlier entries had agents writing kernels with correctness caveats (e.g. the NVIDIA paper reporting about 1 in 17 passing AI-written kernels still has memory or thread-safety bugs, arXiv 2612.06798). Voyager reports speed; verification is the open half.
- Bears on [compute economics](compute-economics.md): software gains that exceed a hardware generation change the buy-versus-optimize decision.

**Research angle:** which part of the $100M to $28M figure is kernel work, which is scheduling, and which is the baseline being weak? Watch for a public kernel diff.

Sources: [OpenAI Voyager](https://openai.com/index/voyager) · [The Decoder](https://the-decoder.com/openai-is-restricting-its-new-gpt-ada-research-model-to-select-voyager-partners/) · raw: `raw/labs/2026-12-21-230207-labs.md`
