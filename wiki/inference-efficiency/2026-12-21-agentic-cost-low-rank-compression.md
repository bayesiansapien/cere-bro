# LACE: low-rank compression quietly breaks agents by distorting attention

**TL;DR:** Low-rank factorization (replacing a weight matrix with two thin ones) cuts per-call compute and memory, and usually holds up on single-turn benchmarks. LACE, a new benchmark suite for five agentic abilities, shows it degrades all five, most on long-context and interactive tasks. The compressed agents stop reusing information already in their history and repeat failed actions despite error feedback. The cause is distorted attention from the compressed query/key projections.

## Key findings
- LACE covers workflow generation, tool use, complex instruction following, long-context understanding and interactive real-world tasks.
- Causal test: copying the full model's attention weights into an SVD-70 model at run time lifts its average AgentBoard progress rate from 17.2% to 35.8% (WebShop 27.2% to 67.5%). Shuffled attention drops it to 0.4%.
- Fix: AttnAlign aligns the compressed model's attention distributions with the full model's during recovery training. It beats longer recovery training and logit distillation in most settings, with no extra parameters or inference-time operations.

## How it relates to the wiki
- Adds an agentic failure mode to [quantization and compression](quantization.md): static benchmarks do not catch the loss, multi-turn history reuse does.
- Same lesson as the cache-aware pricing papers: the cost of a compression trick shows up in the loop, not the single call.

**Research angle:** does the same attention-distortion story hold for quantized KV caches and for pruned heads, or is it specific to low-rank query/key projections?

Source: [arXiv 2612.27611](https://arxiv.org/abs/2612.27611) (DAIR pick, Dec 16) · raw: `raw/dair/2026-12-21-180253-dair-academy.md`
