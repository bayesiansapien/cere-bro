# Speculative Decoding

## Addendum, 2026-12-27: early layers and early loops as drafters

Two more drafters that need no separate model: [LoFT](2026-12-27-flashpruner-vlm-token-pruning.md) trains a vision model's early layers plus token pruner (2x decode), and [the loop study](../llms-foundation-models/2026-12-27-do-loops-count-as-reasoning.md) drafts from early loops.

## Addendum, 2026-12-09: LoopMax and a drafter shipped with the flagship

**[LoopMax](2026-12-09-loopmax-looped-speculative-decoding.md) uses the target's own weights and final-loop KV cache as the drafter**, reporting 9.9x average decoding speedup on three looped models and mean acceptance above 16 tokens (abstract only). The Ergo serving post ([summary](2026-12-09-ergo-vera-rubin-serving.md)) shows the opposite choice, a separate ~3B DSpark drafter shipped beside a 1.1T model. Both confirm drafting as default, and differ on whether the drafter is trained separately or borrowed from the target.

A class of lossless acceleration techniques: a cheap "draft" produces candidate tokens (or blocks), an expensive "target" verifies them via exact rejection sampling, and the verified prefix is committed. The target's output distribution is preserved — quality is unchanged.

## Current State (as of 2026-09-09): the technique moves from serving to training, and the physics finally gets stated

**Two arrivals, and between them they change what this page is a page about.**

**[Online Draft Co-Training (09-09)](2026-09-09-online-draft-co-training-speculative-rl.md)** (arxiv 2609.07108, NVIDIA NeMo RL, [code](https://github.com/NVIDIA-NeMo/RL/issues/3698)) applies speculative decoding to **RL post-training rather than to serving**. Rollout generation dominates the cost of RL post-training, and speculative decoding accelerates it, but the RL setting breaks the assumption every other result on this page rests on: **the target is not frozen**. As the policy updates, a fixed draft goes stale, acceptance falls, and the speedup decays exactly as training proceeds. Co-training the draft online fixes that, and the paper's contribution is the distributed systems work that lets it run at scale. Two obstacles, both parallelism-layer rather than modelling: **context parallelism** has no branch attention (fixed by merging rank-local branch attention into packed load-balanced zigzag ring attention), and **pipeline parallelism** puts the target's intermediate features on other stages (fixed by **TapChannel**, a side transport that leaves the pipeline schedule untouched). Reported: co-trained drafts closely track the policy baseline, substantial rollout and end-to-end speedups **up to 122B**, strong scaling at **256K tokens** with significant memory savings over prior CP implementations.

**This is the third distinct position in three days on where the drafter comes from, and the only one that engages a moving target.** [Uno (09-07)](2026-09-07-uno-discrete-diffusion-lossless-speedup.md) deletes the drafter by training diffusion weights to sample the model's own autoregressive distribution in parallel. [Don't Drop Dropout (09-07)](2026-09-07-dont-drop-dropout-layer-sparsity.md) deletes it from the training side, so the model's shallow prefix drafts for itself. This one keeps a separate drafter and drops the frozen-target assumption instead.

**It also picks up a diagnosis this page has carried unaddressed since June.** [Bebop (06-11)](2026-06-11-bebop-mtp-rejection-sampling-rl.md) found multi-token-prediction acceptance is near-linearly bounded by model entropy, so **acceptance collapses during RL precisely when rollouts are most expensive**. That was a diagnosis with no system attached. Online co-training is a plausible treatment. Neither paper cites the other, and the composition (co-train against a total-variation objective rather than cross-entropy, per Bebop's fix) is untested and obvious.

**One caution the [07-31 audit](2026-07-31-lossy-verification-speculative-decoding.md) forces.** A drafter that systematically overshoots the target's probabilities is the named collapse condition for collaborative verification. A draft co-trained on the target's own current features is at **higher** risk of correlated overshoot than an independent drafter, not lower. Acceptance and speedup are reported; the overshoot diagnostic is not.

**[Chapter 3 of the inference-physics series (09-09)](2026-09-09-next-gen-speculative-decoding-mtp-eagle2-indexshare.md)** supplies the number that should preface everything on this page. During single-request autoregressive decode the GPU streams every active parameter from HBM for one matrix-vector product and discards it, giving roughly **1.0 FLOP per byte moved** against an H100 SXM5 roofline knee at about **295 FLOPs per byte** (989 TFLOP/s of 16-bit tensor-core compute against 3.35 TB/s HBM3). That is **under 0.35% of peak compute**. Speculative decoding is not an optimization layered on a well-used machine; it is the correction for a machine running at one three-hundredth of capability, and a 3x speedup moves utilization from 0.35% to about 1%.

**The chapter also grounds the batch-size argument this page made on 09-07 and could not explain.** That entry noted every acceleration number here is quoted at low batch, where free parallelism exists, and that Uno claiming a win at the largest batch the device supports was the first entry to assert its speedup survives the regime that matters. Chapter 3 explains why the regime differs: **as concurrency rises, weights amortize across requests, the roofline position moves, and the free parallelism speculative decoding exploits is already being consumed**, with production engines dynamically throttling speculative depth in response. The mechanisms it names: **DeepSeek-V4 MTP** (sequential draft heads with shared unembedding, trained as a pre-training auxiliary loss, therefore a zero-overhead drafter at inference), **EAGLE/EAGLE-2** (draft on the second-to-top hidden state rather than tokens, **+25% acceptance** over token-level drafts, with entropy-driven dynamic tree expansion and 2D tree attention masks), **Medusa heads**, and **Zhipu IndexShare** (decouple indexer memory from physical KV pages so rollbacks do not churn the allocator). *Caveat: everything past the roadmap is paywalled, so the rejection-sampling proof, the kernels and the concurrency derivation are announced rather than read.*

**Native MTP is the direct counterpoint to online co-training, and the comparison is the cheapest decisive experiment in this area.** If draft heads are trained as a pre-training auxiliary objective, they inherit the model's updates for free during post-training, which is exactly the staleness problem NVIDIA built a distributed system to solve for an external drafter. **Nobody has run a co-trained external draft against native MTP heads under the same RL run.**

---

## Current State (as of 2026-09-07): two groups delete the draft model on the same day, and one of them says the speedup survives large batch

**This page has spent the year on how to make drafters cheaper. Today two independent results say the drafter is optional, and they get there by opposite routes.**

**[Uno (09-07)](2026-09-07-uno-discrete-diffusion-lossless-speedup.md)** (arxiv 2609.04010, Institute of Foundation Models with UIUC, Cornell Tech, Harvard and Cerebras) splits the parameters in two. The **autoregressive weights define the model's distribution** and train under ordinary next-token prediction. A **lightweight set of diffusion weights, added by a short distillation phase**, draws several tokens in parallel *from that same autoregressive distribution*. Because the object being sampled is the autoregressive distribution itself, the speedup is **lossless without a verification pass**, and an existing open-weight model can be upgraded rather than retrained. Reported: **beats leading speculative-decoding methods at every evaluated batch size including the largest the device supports, up to 3x over the base model**, with the 8B Uno outperforming the 26B DiffusionGemma and the proprietary Mercury 2 on agentic tool use, coding and long-context reasoning.

**[Don't Drop Dropout (09-07)](2026-09-07-dont-drop-dropout-layer-sparsity.md)** (arxiv 2609.05275) arrives at self-speculative decoding from the training side. Pre-training with layer dropout on a tuned schedule produces a model that is robust to having layers removed, so **the model's own shallow prefix becomes the drafter** with no separate network at all. It reports **up to 1.5x inference speedup at negligible accuracy loss** from early exit, intermediate-layer skipping and self-speculative decoding combined, alongside up to 25% fewer training FLOPs.

**The batch-size claim is the one that should change how this page reads its own numbers.** Every acceleration result recorded below is quoted at low batch, where the accelerator has idle capacity and free parallelism exists. Production agentic serving runs at whatever batch the memory allows, and that is exactly where speculative decoding's advantage gets eaten by verification contention. Uno claiming a win **at the largest batch the device supports** is the first entry here to assert that its speedup survives the regime that matters, and it is the claim a follow-up should attack first.

**Two distinctions worth holding, because "lossless" now means two different things on this page.** A speculative decoder is lossless *because it checks*: exact rejection sampling verifies every draft token at runtime. Uno is lossless *because it was trained to be*: the diffusion sampler is trained to draw from the autoregressive distribution, and nothing at runtime confirms that it did. Those are different reliability guarantees, and they come apart precisely under distribution shift, which is where a serving system is least able to notice.

**Against [DraftExpert (08-03)](2026-08-03-draftexpert-moe-self-speculative-decoding.md), Uno sharpens rather than contradicts.** DraftExpert's durable structural claim was that once MoE weights are paged, **speculation and memory prefetch are the same computation**, because a drafter trained to agree with the target's router is a prefetch oracle you were already paying for. That argument requires a drafter with a router opinion. **Uno has none, so on a paged on-device MoE it supplies parallelism without supplying a prefetch signal**, and whether that is a net loss on memory-constrained hardware is untested and is the obvious composition experiment.

**The two of today's results are themselves composable and nobody has said so.** Layer-dropout pre-training and an Uno diffusion sampler operate on different axes (depth and sequence position), so an autoregressive model pre-trained for depth robustness and then upgraded with parallel diffusion sampling has two orthogonal parallelism sources. **Cerebras authors appear on both papers**, which makes the non-composition slightly more conspicuous rather than less.

**Practitioner context, same day.** An interactive NeurIPS Education Track tutorial on speculative decoding ("how it evolved, when it stays lossless, and what's next") circulated as the day's highest-scoring inference item on the reader's X feed, framing the technique as running under nearly every hosted LLM. That is the adoption baseline both of today's results are trying to displace.

---

## Prior State (as of 2026-08-03)

**The first number from the regime where the weights do not fit, and it is much smaller than the datacenter numbers below.** [DraftExpert (08-03)](2026-08-03-draftexpert-moe-self-speculative-decoding.md) (2607.24434, Kurate cs.LG #20) targets end-device MoE inference where routed expert weights exceed accelerator memory and are staged on demand from CPU RAM to a GPU or from Flash to a mobile NPU. Under that constraint the two assumptions this page has always relied on both break. **Growing the draft expert set improves accuracy but triggers extra expert loading**, so a better drafter is a slower one. And **verifying a k-token block activates the union of the experts those k tokens route to**, so verification is no longer close to one target step. The paper calls the second effect *expansion* and builds around bounding it.

Three mechanisms. A **fixed-footprint drafter**: one lightweight draft expert per layer resident on the accelerator, so the drafter is always shared experts plus top-1 routed expert plus the resident draft expert regardless of uncertainty. **Confidence-expansion truncation**, which stops drafting on a memory-traffic criterion rather than a probability one, and is the first concrete answer on this page to the long-standing *content-adaptive k* open question below, though with a different objective than anyone expected. And **target-expert prefetching**, made possible because the draft expert is self-distilled from the frozen target on residual, logit/token **and router-agreement** signals, so the drafter predicts which experts the target will pick. Results on DeepSeek-V2-Lite and Moonlight-16B-A3B across both offload paths: **1.45x average decode throughput, 84 to 87% draft acceptance, 86 to 88% prefetch hit rate**, output exactly verified and therefore lossless.

Two things to carry forward. **The gap between 1.45x here and the 2x-plus in the fits-in-memory results below is the price of paging**, and on-device MoE marketing quietly assumes it away. And the durable structural claim: once weights are paged, **speculation and memory prefetch are the same computation**, because a drafter trained to agree with the target's router is a prefetch oracle you were already paying for. Any on-device runtime running speculation without wiring the drafter's router output into its paging layer discards the free half. Caution on the acceptance figure: tinygrad's profile below measured long-context acceptance at 90.5% on repetitive synthetic prompts and roughly **64% on real code**, and DraftExpert reports no prompt-distribution breakdown. → [summary](2026-08-03-draftexpert-moe-self-speculative-decoding.md)

## Current State (as of 2026-08-01)

**Speculative decoding is now the stated mechanism behind frontier-lab pricing, which makes yesterday's audit urgent rather than academic.** OpenAI attributes its GPT-5.6 price cuts to infrastructure work rather than a new model: **speculative decoding raising token generation 15% and cutting GPU serving cost 20%**, cascading into an **80% price cut on GPT-5.6 Luna** (to $0.20 per million input, $1.20 per million output), 20% off Terra, and Auto-review in ChatGPT and Codex CLI moved to Luna for a **10x cost reduction**. AI Breakfast's aggregate framing is a **13x** drop for the same intelligence, since Luna now matches March's GPT-5.4 flagship at one-thirteenth the token price. Independently, tinygrad published a full serving profile for **DeepSeek-V4-Flash-0731 on two RTX Pro 6000 Blackwell GPUs** using DSpark K5 fixed-depth speculative decode with W4A8 kernels and an fp8 KV cache: **~245 tok/s sustained single-user**, median TPOT ~2.8 ms, TTFT ~0.4 s, beating the model's own runbook figure of 217 to 220 tok/s. → [summary](2026-08-01-speculative-decoding-in-production-openai-tinygrad.md)

**Neither party states whether its verifier is lossless**, which is exactly the gap the 07-31 audit opened. When speculative decoding was a 1.5x convenience, an unmeasured quality tax in the distribution tails was tolerable. It is now the mechanism behind the price of a frontier endpoint, so the distribution being silently rewritten is the distribution most production traffic samples from. The audit's two-question checklist (which family is your verifier in, and what is the draft-over-target overshoot) is unanswered by both the largest commercial deployment and the most detailed public practitioner profile.

**A new reporting failure this page should track: acceptance rate is workload-dependent by 27 points.** tinygrad's own footnote reports DSpark acceptance at **90.5% on repetitive random-token prompts and approximately 64% on real code**, same model, same scheme. Every speculative-decoding speedup on this page is a function of acceptance, and almost none of them state the prompt distribution acceptance was measured on. A minimal convention (acceptance on synthetic, code, natural prose, multi-turn chat) would cost nothing and would make the literature comparable for the first time.

**Open composition question.** W4A8 weights, an fp8 KV cache and a speculative draft all perturb the output distribution and every paper studies one at a time. The interaction that should matter most is between draft quantization and the acceptance test, because a quantized draft is systematically *miscalibrated* rather than merely noisier, and miscalibration in the draft-over-target direction is precisely the overshoot condition the 07-31 audit named as the collapse mode for collaborative verification.

## Current State (as of 2026-07-31)

**The lossy branch of this page has been audited, and the verdict is that it was being reported wrong.** [Revisiting Lossy Verification in Speculative Decoding](2026-07-31-lossy-verification-speculative-decoding.md) (2607.26627) analyses the distributions that lossy verification schemes actually sample from and finds two things the individual method papers did not report.

**First, the taxonomy collapses.** Every published lossy verifier reduces to one of **two families**: truncation-based (accept a draft token when its probability clears a threshold, meant to approximate top-p or top-k sampling from the target) and collaborative (blend draft and target probabilities). Methods presented as distinct mechanisms are superficially different and mechanically the same.

**Second, each family has one named failure.** Truncation-based schemes suffer distributional distortion severe enough that performance **can fall below the true truncation-sampling baseline**, which is the damning comparison: the method produces worse output than the exact version of the distribution it claims to approximate, so the trade is not speed-for-a-little-quality, it is speed for a bug. Collaborative schemes are governed by **overshoot**, the amount by which the draft's probability for a token exceeds the target's. Bound it and quality holds; leave it uncontrolled and output collapses. Critically, the degradation is described as **unstable**, meaning it appears on some prompts and not others, so a benchmark mean is the wrong instrument for detecting it.

**This answers the open question this page left on VIA-SD.** The 06-12 entry below closed with "Open question for review: whether the slim-verifier regeneration path is exactly lossless or an approximation." It is an approximation, and it is a collaborative-family mechanism, so the overshoot condition applies. VIA-SD's reported rejection-rate improvements of 0.10 to 0.22 and its 10 to 20% gain over strong SD baselines need re-reporting under this diagnostic before they can be read at face value.

**It also changes how this page should frame its own scope.** The page defines speculative decoding as lossless and then tracks four axes of generalization, three of which preserve the guarantee (GRAFT on the draft side, Draft-OPD on draft training, SPD on scheduling) and one of which does not. The correct framing going forward is that lossless SD and lossy verification are **two different techniques with two different accounting problems**, and lumping them together is what allowed lossy methods to be scored on a speedup number while their quality cost went unmeasured.

**Shared shape with [Bebop](2026-06-11-bebop-mtp-rejection-sampling-rl.md) (06-11).** Bebop found multi-token-prediction acceptance is near-linearly bounded by model entropy, so acceptance collapses during RL exactly when rollouts are most expensive, and fixed it by optimising total variation directly rather than cross-entropy. Both papers find that a speculative-decoding quantity everyone reports as a scalar is really a function of the output distribution's shape, and both fix it with a distributional correction. That is now two of the page's most useful results arriving by the same route, and it suggests the remaining unexamined scalars on this page (acceptance rate, block length, speedup) are worth re-deriving the same way.

**Cheapest available action for anyone serving a lossy variant:** log draft-probability minus target-probability for each accepted token and inspect the tail rather than the mean. One subtraction per token, and it is the statistic the paper names as the predictor of collapse.

## Current State (as of 2026-06-12)

**A fourth axis opens: graded verification cost via intra-model routing.** [VIA-SD](../ai-routing/2026-06-12-via-sd-intra-model-routing-speculative-decoding.md) (arxiv 2606.12243) observes that the accept/recompute binary is wasteful because many *rejected* tokens sit in a "middle zone" — wrong as drafted, but correctable by a model far smaller than the full verifier. It carves a slim verifier out of the full verifier via intra-model routing (no new model, no retraining) and inserts it as a middle tier: tokens route to accept (high confidence), slim-verifier regeneration (medium), or full recompute (uncertain), with the tiering grounded in a KL-divergence decomposition of verification. Result: rejection rates down 0.10–0.22, 10–20% over strong SD baselines, 2.5–3x over non-drafting decode, and it drops into existing SD frameworks without training changes. This is the verify-side mirror of [GRAFT](2026-05-20-graft-draft-less-retrieve-more-speculative-decoding.md) (05-20), which made the *draft* side cheaper by retrieving instead of generating — together they push SD toward "spend the minimum compute that preserves the target distribution at every step, on both sides." Open question for review: whether the slim-verifier regeneration path is exactly lossless or an approximation.

## Current State (as of 2026-06-11)

**The MTP-acceptance collapse during RL now has a mechanism, and it is an entropy bound.** [Bebop](2026-06-11-bebop-mtp-rejection-sampling-rl.md) (arxiv 2606.12370) studies why multi-token-prediction drafting — the embedded-drafter idea Nemotron 3 Super introduced (04-21) — loses its speedup when used to accelerate RL rollouts, the application opened by [Speculative Decoding for RL Rollouts](2026-04-30-speculative-decoding-rl-rollouts.md) (04-30). The answer: MTP acceptance is negatively, near-linearly bounded by model entropy, and RL deliberately raises entropy to explore, so acceptance falls exactly when the rollout stage is most expensive. Three fixes: (1) probabilistic rejection sampling of draft tokens absorbs the entropy disturbance far better than greedy draft sampling; (2) a new end-to-end total-variation (TV) loss directly optimizes the multi-step rejection-sampling acceptance rate, where cross-entropy/KL are suboptimal, lifting acceptance to up to 95% (~10% gain); (3) train the MTP head *once before RL* — pre-RL TV-loss training holds acceptance steady across the whole run, so no costly online MTP updating. Up to 25% extra throughput and up to 1.8x end-to-end async-RL speedup on Qwen3.5/3.6/3.7. The deeper implication: rollout speed and policy-stability tuning are coupled — anything that holds entropy down (e.g. a tighter trust region like [DRPO](../llms-foundation-models/2026-06-10-drpo-divergence-regularized-policy-optimization.md), 06-10) should *raise* MTP acceptance for free.

## Current State (as of 2026-06-02)

Two same-day papers move speculative decoding past the "build a better draft architecture" era (EAGLE3, DFlash) into **better training objectives** and **better system scheduling**.

**Training axis: on-policy distillation for the drafter.** [Draft-OPD](2026-06-02-draft-opd-speculative-draft-distillation.md) (arxiv 2605.29343) diagnoses that SFT-built draft models plateau because of an offline-to-inference mismatch: the drafter trains on fixed target trajectories but is judged on the blocks it proposes under its own policy. Naive on-policy distillation fails because draft models cannot roll out reliably alone, and target-assisted rollout destroys the on-policy signal. Draft-OPD's fix: target-assisted rollout for stable continuations, but replay drafting from the verification-exposed error positions, so the drafter learns from target feedback on both accepted and rejected proposals. Over 5x lossless acceleration for thinking models, +23% over EAGLE-3, +13% over DFlash. This is the same covariate-shift lesson the wiki logs in TA-OPD (06-01), DRIFT (06-01), and DAgger-for-LLM-agents (05-14), now applied to the drafter — see [knowledge-distillation.md](knowledge-distillation.md).

**System axis: pipeline-parallel, zero-bubble speculation.** [SPD](2026-06-02-spd-speculative-pipeline-decoding.md) (arxiv 2605.30852) replaces multi-token prediction (whose difficulty escalates with depth and adds serial drafting latency) with pipeline parallelism: partition the target into n stages, process n tokens in parallel, and aggregate intermediate features across pipeline depths to predict the next token in parallel with the target's pipeline step. Result: bounded prediction difficulty, higher acceptance, and zero latency bubbles (no idle stages) in single-sequence decode. Draft-OPD improves draft *quality*; SPD removes draft *latency*. Together they show the field's gains are migrating from architecture to objective and scheduling.

## Current State (as of 2026-04-30)

Speculative decoding has crossed three axes of generalization in April 2026:

| Axis crossed | Paper | What it added |
|---|---|---|
| Inference → Training | NVIDIA / NeMo-RL (04-30) | RL post-training rollouts, lossless under policy drift |
| Text → Video | SDVG (04-22) | Token-level rejection replaced by image-quality routing |
| External draft → Embedded MTP head | Nemotron 3 Super (04-21) | The target *is* its own drafter via MTP heads |

The pattern is now: **wherever a generator has a slow target and a credible cheap proposer plus a verification signal that preserves target behavior, speculation applies**. The draft does not need to be exactly compatible with the target's architecture or even produce the same kind of output (e.g., SDVG's drafter produces video blocks, not tokens) — it only needs to produce candidates that the verification signal can accept or reject.

## Key Papers

**Nemotron 3 Super (2026-04-21)** — Embedded Multi-Token Prediction heads as the speculative drafter. The target model is its own drafter: an MTP head proposes future tokens during the same forward pass that produces the next token, eliminating the external draft model. → [summary](2026-04-21-nemotron3-super-hybrid-moe.md)

**SDVG (2026-04-22)** — Speculative decoding for autoregressive *video* generation. Token-level rejection replaced by ImageReward-based quality routing. 1.3B drafter proposes blocks; accepted blocks enter the 14B target's KV cache directly. 1.59–2.09× speedup at 95.7–98.1% quality. → [summary](2026-04-22-sdvg-speculative-decoding-video.md)

**Speculative Decoding for RL Rollouts (2026-04-30, NVIDIA)** — Lossless integration of speculative decoding into NeMo-RL + vLLM for RL post-training. Target policy is the verifier; log-probs and policy gradients are computed against target. Draft alignment to rollout distribution is the dominant variable; sweet spot at k=3. 1.77× generation, 1.41× per-step at 8B; 2.5× end-to-end projection at 235B on 2048 GB200s. → [summary](2026-04-30-speculative-decoding-rl-rollouts.md)

## Key Concepts

- **Lossless acceleration**: target's output distribution is preserved; no quality regression.
- **Draft alignment**: the draft must approximate the target's distribution well; misaligned drafts (e.g., chat draft for a math rollout) lose most of the speedup. The draft *initialization* matters more than online adaptation once aligned.
- **k = speculation depth**: number of tokens the draft proposes per round. Higher k = higher upside per accept, but also more wasted draft work on rejection. Empirically k=3 is the sweet spot at 8B reasoning workloads; k=5–7 can be net-negative.
- **Verification signal**: exact rejection sampling (text), quality router with worst-frame aggregation (video), policy-target log-probs (RL rollouts). The signal must be cheap relative to the target generation cost.
- **MTP head as embedded drafter**: a small head on the target model that produces multi-token proposals. Eliminates the external draft model and stays automatically aligned because it is part of the target.
- **Speculation under policy drift**: in RL training, the target policy moves with each gradient step. Weight synchronization between target and draft is required to keep alignment.

## Open Questions

- **Content-adaptive k**: empirically the optimal k varies with rollout phase (predictable math rollouts vs branchy reasoning). A learned k-schedule would beat the fixed-k regime.
- **Biased speculation**: current methods preserve losslessness. A drafter that deliberately proposes near *high-reward* regions (rather than approximating the current policy) could trade losslessness for sample efficiency in RL training.
- **Cross-modal speculation**: SDVG showed the verification signal does not have to be probability matching. The next test is whether speculation works for audio diffusion (worst-window quality routing?) or 3D synthesis.
- **Composition with consumer-GPU pipeline parallelism (RoundPipe, 05-01)**: NeMo-RL spec dec is a generation-during-training optimization; RoundPipe is a training-loop optimization for consumer hardware. Combining them on a consumer cluster could shrink small-lab post-training cost dramatically.
- **Composition with token-level value modeling (LenVM, 05-01)**: LenVM tells the model when to stop generating; speculative decoding makes each step cheaper. They should multiply — but no paper has measured the combined effect.

## Related Pages

- [KV Cache](kv-cache.md) — speculation populates the target's KV cache cheaply
- [Knowledge Distillation](knowledge-distillation.md) — drafts can be distilled, MTP heads can be co-trained
- [RL for LLMs](../llms-foundation-models/rl-for-llms.md) — rollout cost dominates, speculation is the answer

## 2026-09-18: the draft model becomes optional

**[Uno (09-18)](2026-09-18-uno-diffusion-augmented-lossless-speedup.md) (arXiv 2609.04010) keeps this page's defining guarantee and deletes its defining cost.** Every technique catalogued here improves the draft, the verification, or the acceptance rate, and all of them presuppose a separate draft model that must be trained against the target, kept in sync when the target updates, and held resident alongside it. **That operational burden, not the acceptance rate, is what has kept speculative decoding out of many serving stacks.**

Uno **decouples parameters into autoregressive weights trained with ordinary next-token prediction and lightweight diffusion weights** learned in a short distillation phase. The diffusion pathway proposes several tokens in parallel, and a sampler family called **Ψ-Spec** accepts them in a way that provably reproduces the autoregressive model's own distribution. **Same losslessness guarantee this page has always required, no second network.** The released checkpoint is an Apache-2.0 LoRA adapter over an existing 7B base, so adoption is an adapter load rather than a migration, and the paper states Uno can be trained from scratch or retrofitted onto existing open-weight autoregressive models.

**The claim that deserves the most scrutiny is the one the abstract underplays: higher throughput than leading speculative-decoding methods at EVERY evaluated batch size, including the largest the device supports, with up to 3x over the base model.** Most decode-acceleration on this page loses its advantage as batching improves GPU utilization, because the spare capacity speculation exploits disappears. A method that holds its gain at maximum batch is behaving differently from everything else here, and that is either the most important result in the paper or a measurement artifact. **It is the first thing to check in a reproduction.**

**Evidence quality: a vendor announcement plus an abstract, reaching the wiki through the X home feed as the day's top-ranked post.** No independent reproduction. Note also a discrepancy worth carrying: the announcement quotes up to 2.2x and the abstract up to 3x, against different baselines (diffusion methods versus the base autoregressive model), so neither number should be cited without saying which.

**Composition nobody has tried.** Uno reduces the number of sequential decode steps; [DeepSeek-V4.1-Flash (09-18)](2026-09-18-deepseek-v41-flash-kv-cache-compression.md) reduced the bytes per step to 890 per token by compressing precision, tokens and layers at once. **Orthogonal axes, and they should multiply.**

## 2026-09-30: the draft model is the model's own early loops

[WaveFront Decoding (09-30)](../llms-foundation-models/2026-09-30-wavefront-decoding-tah2-looped.md) is training-free self-speculative decoding for looped LMs. Intermediate loop outputs are the drafts; weight sharing lets drafts at shallow depth and verification at full depth run in one batched recurrent call along a diagonal wavefront, so drafting and verification overlap instead of alternating. 2.42x on Ouro-2.6B, 3.54x on Huginn-3.5B, 4.81x with cross-recurrence KV sharing, across six Spec-Bench categories. The looped architecture gives speculative decoding a free draft model and a free batching trick.

---

## 2026-10-03: the draft is the agent's own history

[AgSpec (10-03)](2026-10-03-agspec-retrieval-speculative-decoding.md) is retrieval-based speculative decoding tuned for coding agents: drafts are copied from the session trajectory, workspace files indexed in the agent's output format, and a global corpus; draft length is capped per agent offline and adapted online. Up to 4.37x throughput at batch 1 and 4.76x at batch 16 over autoregressive decoding, beating EAGLE-3 in most settings. Third draft-model-free route in three weeks (09-18 optional draft, 09-30 WaveFront early loops, now retrieval from the agent's own text).

---

## 2026-10-09: skip verifications while the draft is confident

[DLoop (10-09)](2026-10-09-dloop-looped-speculative-decoding.md), NAVER. Run several drafting stages before one verification while the drafter stays confident; loop-aware training lets parallel drafters condition on their own hidden states for unverified tokens. +5-41% wall-clock across EAGLE-3, DFlash, Domino, DSpark and MTP modules, lossless. **Partial answer to this page's "content-adaptive k" open question**, and the first adaptive-depth method for parallel drafters. Open: does the gain hold at high batch?


## 2026-10-10: speculation in diffusion LMs, and token routing as its general case

SpecFold reuses parent computation across near-identical draft branches in diffusion-LLM multi-branch verification (up to 1.99x over vanilla) ([shorts](2026-10-10-efficiency-shorts.md)). [TokenRouter (10-10)](../ai-routing/2026-10-10-tokenrouter-token-level-routing-serving.md) serves token-level routing, where the small model's tokens are kept rather than only verified; its parked-KV design is what a speculative engine would need to let draft and target swap roles.


## 2026-10-13: repairing parallel drafts, prefetching samplers, and rollback for SSMs

[Speculation shorts (10-13)](2026-10-13-dcoco-presto-speculation-shorts.md). **DCOCO** keeps top-k candidates per slot of a diffusion drafter's block and scores neighbour compatibility in parallel: up to 6.6x over vanilla, +6-23% over the best rival at 4-32 concurrent requests. **PreSTO** applies speculation to power sampling's Metropolis-Hastings chain (1.71-2.33x median, distribution provably unchanged). **Entropy/CKA layer selection** beats EAGLE-3's default target layers. **[ReplaySSM (10-13)](2026-10-13-replayssm-cache-inputs-not-state.md)** closes this page's hybrid-model gap: SSM rollback becomes a buffer truncation, 1.85-2.10x speculative throughput on 120B-class hybrids. Open: does DCOCO's gain stack with DLoop's (10-09) verification skipping?

## 2026-10-16: DFlash2 ships with Muse Spark Open

[Muse Spark Open](../llms-foundation-models/2026-10-16-muse-spark-open-and-nemotron-35.md): NVIDIA's DFlash2 drafts a 7-token block in one non-causal pass with a pairwise path selector over top-k candidates. Acceptance length 3.73 greedy / 3.01 at t=1 on MT-Bench, 3.30 / 2.78 at 32K input, 2.16 on high-entropy prompts. Confirms the recurring finding that acceptance drops on long, high-entropy agent contexts. [Next-Concept Modeling](2026-10-16-compression-shorts.md) is a non-autoregressive alternative (10-31x faster than diffusion LMs at small scale).

## 2026-10-17: depth-conditioned parallel drafting, and speculation over agent steps

- **DSpine** (Tencent, [page](2026-10-17-dory-looped-lm-and-dspine.md)): parallel drafter where each position receives its predecessor's predicted feature at every draft layer, so causality unfolds through depth. Qwen3-8B average acceptance 7.83 vs 7.55 (DFlash2) and 7.44 (DSpark) at T=0; 6.98 vs 6.53 at T=1. Acceptance only, no wall-clock under batching.
- **SpecAgent** ([page](../ai-routing/2026-10-17-weak-drafts-strong-review-specagent-edgewise-leash.md)): the draft-then-verify pattern lifted to tool-calling steps. Weak model drafts grounded steps, strong model verifies the segment in one prefill. The verifier decodes only verdicts.
- **Still open from 10-16:** acceptance on long agentic traces.

## 2026-10-20: the drafter's context, three ways

[DLite, ReaDy, FlashMap, Speculators v0.9](2026-10-20-speculative-drafting-dlite-ready-flashmap.md).
- **DLite** answers the 10-16/10-17 open question: drafters lose up to 80% of acceptance length on long agentic contexts; dropping drafter history (reuse target hidden states, local prediction, light sequential head) gives acceptance 2-6, up to 70% over DSpark.
- **ReaDy** reads hybrid-linear-attention recurrent states per draft position: 3.16x over AR on Qwen3.8-27B on one B200, +8.5% acceptance over DSpark.
- **FlashMap** (X, 2610.24365): flow-map drafter generates the block in one pass while modelling inter-token dependence; up to 6.1x lossless on Qwen3-8B, +7% average over matched DFlash.
- **Tension:** DLite removes history, ReaDy adds (compact) history. Reconciled if the cost is the drafter keeping its own KV, not context access.
- **Tooling:** vLLM Speculators v0.9: fused loss kernel up to 2x faster drafter training forward; FP8 hidden-state storage halves disk.


## 2026-10-22: drafters under load, and drafts as a prefetch oracle

[Specter, DScout, ECHO, Lafa](2026-10-22-specter-dscout-echo-lafa-speculation.md) and [drafters under load](2026-10-22-drafters-under-load-eagle4-dspark-ubtree.md).
- **Crossover number:** EAGLE-4's table (via X): DSpark and DFlash 2 at 2.6-2.8x at batch 1 fall below vanilla at 512 requests on 4x B300 (14.2K/16.6K vs 21.2K tok/s). EAGLE-4's load-adaptive tree: 3.59x low load, 1.34x high. Liquid's DSpark drafter: 2.38x / 2.69x / 1.71x at concurrency 1 / 32 / 256.
- **Specter:** a quantized on-GPU draft predicts future expert IDs so offloaded MoE experts are fetched ahead; 1.50x (up to 1.88x) TPOT, single GPU.
- **DScout:** throughput = accepted tokens / per-round latency; acceptance-weighted diffusion-drafter training, 3.84x/4.14x on Qwen3-4B/8B.
- **ECHO:** backbone's own last layer predicts every horizon; model is its own drafter, holds alignment on high-entropy text (answers the 10-16 open question from the training side).
- **Lafa:** 8B blockwise flow LM from AR checkpoints with <30B tokens; self-speculative 2.54x.
- **UBTree** (Ling-3 drafter, lab watcher): bigram-selected draft trees beat DSpark by ~0.3-0.7x end-to-end.
- **Production:** DeepInfer defaults to DSpark with draft length 5; Google's TPU engines ship five drafter types; Red Hat's suffix-decay curve (87.5% to 39.5% acceptance by token 6).
- **Open:** a load-aware draft controller as a routing problem.

## 2026-10-23: acceptance length decides whether drafting survives load

Red Hat's DFlash2 drafter for Gemma 4 31B (5-layer Qwen3 backbone, trained with Speculators) drafts up to 7 tokens and has 4-7 accepted on average, keeping about 1.4x throughput at high concurrency on coding/math ([model card](https://huggingface.co/RedHatAI/gemma-4-31B-it-speculator.dflash2)). Against the 10-22 EAGLE-4 table (DSpark and DFlash 2 slower than plain decoding at 512 requests), the reconciliation is acceptance length: long accepted runs amortize verification under batching, short ones do not. MiniMax's M3.1 Flash talk adds the accounting rule: count draft, verify and rejection cost, then retries and tool calls ([summary](2026-10-23-serving-operator-gap-semianalysis-minimax.md)).

## 2026-10-25: flow-map LMs as drafters (social signal)

Sander Dieleman (DeepMind) highlighted flow-map language models as speculative drafters: they capture token dependencies in 1-2 passes, so one pass drafts a coherent block. He also flagged another 8B blockwise continuous diffusion LM adapted from an AR checkpoint with flow-map distillation and self-speculative decoding (same recipe as Lafa, 10-22). Inception's Mercury 2.5 diffusion LLM is now on OpenRouter. No paper links captured; track for numbers under load.


## 2026-10-26: protect acceptance length as context grows

[RIFT (10-26)](2026-10-26-rift-draft-model-kv-compression.md): compressed drafter KV caches go stale over long outputs; refresh plus compressibility training keeps >98% acceptance length at an 8K budget on 32K inputs. Opposite design choice to DLite (10-20), which drops the drafter's own history. No head-to-head yet.

## 2026-10-27: leniency is a second dial

[Speculative diffusion (2610.31819)](2026-10-27-speculative-diffusion-two-tradeoffs.md): jointly tuning diffusion-drafter effort and verifier acceptance leniency extends the speed-quality Pareto frontier past single-step diffusion drafting. Contrasts with RIFT and EAGLE-4, which keep verification lossless. No numbers under load yet.

## 2026-10-28: tree drafting at batch 1

[uzu](2026-10-28-local-decode-uzu-lfm3-ling.md): DFlash drafter (16 positions) + 56.7M Weaver tree adapter, ~7.5 accepted tokens per verifier pass; Qwen3.5 9B at 92 tok/s on a base M5 vs 22 (llama.cpp). NVIDIA's DGX Spark recipe: built-in MTP accepts 3.90 tokens/round on Ling-3.0-flash. At batch 1 the deepest tree wins, the opposite of the 10-22 load-aware finding for servers.


## Update 2026-10-29

SPOT ([summary](2026-10-29-spot-diffusion-lm-speculative-decoding.md)) brings lossless speculative decoding to diffusion LMs: a 0.62M drafter predicts the commit *order* (tokens are already right at 90%+ of positions), the target verifies a tree in one pass, and coupled Gumbel noise keeps it exact at any temperature. Up to 6.8x fewer passes, 3.4x throughput on SDAR-8B. Practitioner note the same day: CUDA Graph padding makes verify cost a staircase (121 tokens pay for 128), so verify batch sizes should land on captured graph sizes ([summary](2026-10-29-kv-cache-on-disk-and-cache-engineering.md)).

## Update 2026-10-31

Drafter quality moves into pretraining. Soft-MTP ([summary](2026-10-31-soft-mtp-kl-gradient-recovery.md)) shows the MTP cross-entropy gradient is exactly a KL self-distillation term (MTP head toward the model's own next-token distribution, which is what acceptance rate needs) plus a low-SNR residual that grows more harmful with scale; a one-line straight-through trick keeps only the KL part with fused CE kernels intact. Better perplexity and faster speculative decoding at every scale from 167M to 1.2B. Nemotron 3.5's post-training MTP boosting (+21.8% acceptance length) chases the same target after the fact ([summary](../llms-foundation-models/2026-10-31-nemotron-35-report-and-4bit-serving.md)). Open: does Soft-MTP's advantage grow at 100B+ as predicted?

## Update 2026-11-03

MoE no longer kills low-batch speculation ([summary](2026-11-03-speculative-decoding-fine-grained-moe.md), Cohere, 2610.38981). Across 10 MoEs (30B-1T, 8-512 experts) on H100, fine-grained models get their best speedup at low batch: adjacent tokens share 20-45% of experts (vs 4-12% independent), and L2 absorbs repeated expert reads. Qwen3-235B FP8 verify pass at 89% of decode-step speed vs 52% predicted. NVIDIA Cosmos NIM ships speculative decoding with KV-cache-aware routing for ~2-3x on H200.


## Update 2026-11-04

Roles reversed ([ProVe](2026-11-04-prove-proposer-verifier-decoding.md), 2610.27815). The *target* is fine-tuned to propose a 16-token block in one pass, and a second pass verifies it, either with itself (lossless, 2.5x on a 32B) or with a 3B AR model (2.7x, -2.6 points). Average AR-matching prefix is 6.6 tokens on GSM8K. Extends the self-drafting line (MTP heads, Soft-MTP 10-31) with no draft head at all. Untested on MoE, where the 11-03 Cohere expert-locality result is the relevant check.


## Update 2026-11-05

SpecPilot (2611.02501): an agent loop with a cost model and token-forcing anti-hack check lifts parallel-drafter speedup from the stock 4.46x to 10.87x at batch 1 and 1.94x to 3.93x batched, finding a lossless 12-bit weight format and tree verification for hybrid recurrent targets. Released systems reach under half their attainable speedup. Adversarial Speculative Reasoning (2611.05345): speculative decoding is not behavior-neutral over long agent traces (verification-window noise shifts outputs after ~30 steps); training the drafter to be rejected at critical points improves agent success. Together plans per-request "shape-shifting" speculative decoding. [Summary](2026-11-05-agents-optimize-inference-together-compiler-specpilot.md).


## Update 2026-11-06

[D3D and SpecOPD](2026-11-06-speculative-decoding-specopd-d3d.md) remove the remaining sequential steps. D3D (2611.06425), a diffusion drafter with no target hidden states, drafts during verification: 5.00x and 5.71x on Qwen3-8B and 32B against DFlash's 4.03x and 3.67x, with 5 of 36 layers prunable at over 99% acceptance. SpecOPD (2611.02846) collects on-policy supervision from independent branches packed into trees: up to 41.45% longer acceptance and 16.09x supervised-token throughput across full, linear and sparse targets. Part of SpecPilot's (11-05) "stock systems reach under half" gap now has an algorithmic explanation. Behavior on long agent traces remains untested.


## Update 2026-11-09

DFlash is now the baseline everyone beats. [ChainFlow](2026-11-09-chainflow-speculative-listening.md) (2611.08669): flow-matching drafter conditioned on target hidden states, 1-2 steps, +39% vs EAGLE-3 and +11% vs DFlash in vLLM. [DSpine](2026-11-09-dspine-and-flux-klein-blackwell.md) (Tencent, open): 5-layer parallel drafter, 2.71-3.84x on agents vs DFlash2 2.33-3.17x. Speculative Listening (2611.06982): speculate on *input* in duplex speech, 95.3% of chunks unchanged under a silence guess, 73% lower response delay. Open: ChainFlow (leans on hidden states) vs D3D (ignores them) head to head.

[MMFlash (11-17)](2026-11-17-mmflash-multimodal-speculative-decoding.md) adds a modality axis to content-dependent acceptance: diffusion-drafter acceptance falls from 46% to 22% as a token's dependence on the image rises (KL with vs without the image). Upweighting image-dependent, badly drafted tokens plus sparse attention for long video gives up to 3.58x lossless, +17.1% over DFlash and up to +195.4% over EAGLE-3. Open: batch-size curve and probe cost.

## Update 2026-11-18: drafts for loops, drafts tuned on traffic, drafts that are free for the indexer

[Shorts](2026-11-18-looped-and-speculative-decoding-shorts.md): LoopFill (2611.19649) merges suffix drafts with shallow-loop predictions in one tree for looped Transformers, 5.85x over greedy on Ouro-2.6B, training-free and exact. Sciforium's traffic-tuned drafter makes 7-token drafts pay: DeepSeek-V4.1-Flash at 1,129 tok/s P90 on 4 MI355X. NVIDIA's [indexer post](2026-11-18-nvidia-sparse-attention-indexer-codesign.md): D+1 draft rows are nearly free for a sparse-attention indexer until they overflow one Tensor Core tile (~200-256 rows). K2-Horizon ships Uno diffusion adapters (2.2x) and Hy4 flash a built-in 0.85B DFly2 drafter.


## Update 2026-11-19: fix the drafter's view of the target

[DNeo (2611.21925)](2026-11-19-dneo-parallel-drafter-feature-encoding.md): parallel diffusion drafters (DFlash, DSpark) condition on target hidden states, but the encoding is lossy ("residual mixing"), memory-less, and samples layers uniformly. Mixture-of-Features Attention with a rejection memory, 2-tap causal convs, prefix-only cross-attention and non-uniform layer choice gives 1.3x over DFlash-2 at the same drafter size. Third drafter-conditioning result in three days (MMFlash 11-17 image dependence; Sciforium traffic-tuned drafts 11-18): acceptance is limited by what the drafter sees, not its size. DSpark is in production (RadixArk recommends SGLang + DSpark for DaisyRose-27B); Red Hat's Speculators maintainers are presenting what moves acceptance rates at vLLM office hours.

## Update 2026-11-21: the drafter can be thinner than the target
- **NarrowSpec** ([summary](2026-11-21-narrowspec-and-vspark-speculative-decoding.md)): DFlash and EAGLE-3 drafters run at half or quarter hidden width with acceptance largely kept; 1.13-1.44x end to end on DGX Spark (GB10), 1.06-1.12x on B200, up to 1.21x at large batch, NVFP4/MXFP4 targets. With DNeo (11-19, drafters need better target features), the signal lives in the target's hidden states, not the drafter's capacity.
- **VSpark**: speculative decoding for robot VLAs, 1.28-2.10x lossless, using noisy-action rollouts, hidden-feature alignment and reuse of the target's predictions along rejected drafts.

## Update 2026-11-22: drafters that borrow the target's cache
- **G-MTP** ([summary](2026-11-22-g-mtp-gemma-4-multi-token-drafter.md), Google, 2611.25813): one shared MTP drafting head built into Gemma 4, with target activation injection, zero-copy cross-attention on the target's KV cache (no drafter prefill) and a clustered vocabulary projection. Up to 3.1x server, 2.3x small model on H100, 2.2x on a phone GPU; co-distilling the drafter under domain shift needs up to 1.83x fewer target passes. Fourth result in a week (DNeo 11-19, MMFlash 11-17, NarrowSpec 11-21) saying drafter value comes from what it borrows from the target.
- **LoopCache** ([summary](2026-11-22-loopcache-looped-speculative-decoding.md), 2611.24301): wave self-speculation for looped models reads up to R loop caches per step; rotating to one loop cache per step plus confidence-refreshed drafts gives 10.25x over WaveFront Decoding and 14.56x over LoopSpec. Open: no common baseline with LoopFill (11-18) and Late Entry (11-20).

## Update 2026-11-25: drafts for feedback models, and two production drafters
- [Feedback Shortcut](2026-11-25-feedback-shortcut-and-dflash2.md) (2611.28227): latent feedback Transformers pass each position's top-layer state into the next position's input, which breaks verification because the needed state does not exist when the draft is checked. State alignment trains a projection from MTP-head states to the stand-in without touching base training; pipelined correction re-checks each draft with its predecessor's true state **inside the next verification pass**, so the fix is free. 2.4-2.8x at 135M and 780M, within 1e-4 bits/byte of the exact-decoding ceiling, about 2% extra training compute. At large batch, dropping correction keeps Transformer speed and 80%+ of the feedback gain.
- **Fifth result in eight days** (MMFlash 11-17, DNeo 11-19, NarrowSpec 11-21, G-MTP and LoopCache 11-22) saying acceptance is set by what the drafter can see of the target, not by the drafter's capacity. Feedback Shortcut is the limit case: the needed target state is not computable yet, so the method engineers the best available substitute and then repairs it.
- **Production:** Red Hat AI released DFlash2 drafters for Qwen3.8-27B (5-layer draft off target layers 5/19/33/47/61, up to 7 tokens/step, 4.5 accepted on HumanEval and 6.0 on math, up to 2.76x summarization and 2.68x RAG throughput, vLLM-ready) and, with Inferact, for Meta's NVFP4 Muse Spark Open 816B-A42B (over 3x on SPEED-Bench on the same 4x B200, with acceptance reported out to 1M context). This partly answers the 11-22 prediction that built-in MTP heads would displace separate drafters: at the top end, separate drafters still win.

## Update 2026-12-02: cheaper drafter training and a better first token
- [SpecZip, DMTP, UBTree, DFly2](2026-12-02-speczip-dmtp-ubtree-speculative.md). SpecZip trains DFlash drafters from a 16x-compressed hidden-state cache on one node (99-101% acceptance kept, 1.95-3.25x online throughput), the first result here on drafter **training** cost. DMTP lets the native MTP head choose token one and DFlash draft the rest: up to +35.64% accepted length over DFlash2. UBTree (inclusionAI) and uzu's Weaver add a selector that links DFlash candidates into a tree (6.55 vs 4.52 acceptance on Qwen3.8-27B; 7.5 tokens per pass on an M5 MacBook in a practitioner demo). DFly2 drafts from the sparse target's own KV and position selection.
- Partly answers the 11-22 "MTP heads displace separate drafters" prediction: DMTP says use both.

## Update 2026-12-03: speculation reaches GUI agents, laptops and watermarks
[Summary](2026-12-03-speculative-decoding-edges-specgui-weaver-keyrings.md). SpecGUI drafts the easy action phase with a schema and the hard reasoning phase with hybrid drafting (up to 3.35x), and uses drafter attention to prune 90% of old screenshot tokens at 96.8% accuracy. Weaver (one-layer tree selector over DFlash, shipped in Mirai's uzu) gave ~7.5 tokens per pass on an M5 Mac, partially resolving the 12-02 prediction (still not in vLLM/SGLang). Mistral's Keyrings watermark runs under speculative decoding via a shared-noise relay with Lean-checked guarantees. Kurate's #4 cs.AI pick (2612.00081) adds workload-aware control over when to keep speculating versus update the drafter.

## Update 2026-12-05: drafters without a draft cache
[Summary](2026-12-05-dstreamer-spancast-speculative-drafters.md). DStreamer puts a single-pass diffusion adapter inside the target, reuses the target KV cache, trains it on accepted length with RL, beats DFlash and EAGLE-3 from 64 to 1,024 concurrency (up to 3.8x over autoregressive) and gives 1.93-2.15x RLVR speedup. This addresses drafter staleness from the 09-09 online co-training result. Spancast replaces the drafter Transformer with a recurrent state channel and tree drafting for code. NVIDIA NIM profiles now ship EAGLE3, MTP and built-in draft heads ([NIM tuning](2026-12-05-nim-agentic-tuning-and-tensor-flop-utilization.md)).

## Update 2026-12-06: pricing the drafter's retraining
[Summary](2026-12-06-when-to-speculate-when-to-learn.md). A controller (vLLM, ported to SGLang) decides when to speculate, how much GPU time to spend training the drafter and when to stop, in output-token terms. Saturated throughput +18.0% to +87.7% over static speculation on three workloads, training duty cycle 16.0% to 6.7% on dense code. First result here that prices online drafter training against serving; complements DStreamer (12-05, drafter with no own KV cache) and the 09-09 online co-training line. vLLM v0.34 also moved suffix decoding fully onto the GPU (1.19x to 1.33x over the old version, up to 1.64x over no speculation on templated workloads).

## 2026-12-20: fine-tuning drifts the drafter

[Drafter realignment](2026-12-20-dflash2-drafter-realignment.md): a base-model DFlash2 drafter gave only +15% on a fine-tuned 35B MoE; re-distilled on the tuned model's traces it reached 112.7 tok/s from a 66.9 baseline (single-author, one DGX Spark, greedy). Second drafter failure mode after long-context decay (10-20 DLite).

## Update 2026-12-24

[FuseSpec](2026-12-23-fusespec-self-speculative.md) verifies the current draft and writes the next one in a single target pass, using a LoRA active only on drafting rows. It averages 2.90 to 3.63x over plain decoding on 8B to 27B targets, and its lead over DSpark grows with context length. Measured at concurrency one only. Third self-drafting design this month after LoopMax (12-09) and OmegaLoop (12-22).

## Update 2026-12-25

[VECD-MoE: repairing low-bit experts at runtime in MoE self-speculative decoding](2026-12-25-vecd-moe-runtime-quantization-compensation.md): MoE (mixture-of-experts) models can draft with low-bit copies of their own experts and verify with full-precision weights. Low-bit drafts get fewer tokens accepted. This paper finds about 90% of the remaining gap is arithmetic error inside the experts, not wrong routing, and patches it at runtime from what the verifier computes. VECD-MoE keeps a temporary low-rank correction per expert. It cuts draft-to-target KL divergence by 48 to 50% with zero permanent extra bits. Caveat: Diagnostic and headline results are on Granite-3.1-3B-A800M. No wall-clock speedup over a separate drafter is in the abstract.

## Update 2026-12-25

[GLM-5.4-DFlash2: a released drafter for the looped 754B flagship](2026-12-25-glm-54-dflash2-drafter.md): Red Hat released a 1.92B draft model for GLM-5.4, trained with the vLLM project's Speculators library. It proposes seven tokens per step. Mean acceptance length 6.41 on GSM8K, 5.98 on HumanEval, 3.87 on MT-Bench. Caveat: These are acceptance figures, not end-to-end speedups.

## Update 2026-12-26

Ling-3.3-flash ships a [DSpark drafter](../llms-foundation-models/2026-12-24-ling-33-flash.md) on release day (accepted length about 4.6 on math and code).


## Update 2026-12-30

[LEND](2026-12-30-lend-long-context-speculative.md) separates drafting from long-context reading. Frozen copies of one target head group read the target's KV cache, so a drafter trained at 4K tokens holds up to 1M (4.91 accepted tokens per step, drafter cache fixed at 2.5 MiB). Open: reasoning mode and targets above 15B.

## Update 2026-12-31

AWS trains an EAGLE 3 draft model inside a serving-config search ([page](2026-12-31-sagemaker-serving-config-search.md)). On a 3B Llama it cut peak throughput from 6,467 to 3,310 tokens per second (23% acceptance). A better dataset (44%) gave 13% more at 4 requests and 4% less at 40. ZeroLattice reports 2.47 accepted tokens per step on agent coding runs.
