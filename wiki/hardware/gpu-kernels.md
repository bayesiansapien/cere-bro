# GPU Kernels and Accelerator Optimization

## Addendum, 2026-12-19: model-written kernels

[OpenAI x Etched](2026-12-19-openai-etched-model-written-kernels.md): 97% of roofline for a Kimi-K3 MLA kernel in 28 hours on an unseen architecture. Vendor-run, no absolute numbers. Anthropic is separately limiting its new models' kernel skill.

How AI computations are mapped to the specific instruction sets and memory hierarchies of GPU and accelerator hardware. Kernel optimization determines how efficiently a model actually runs — the gap between theoretical peak FLOPS and real throughput.

## 2026-12-16: agent-written kernels get hardware-grounded metrics

Dragstrip (2612.21036) shows pass rate hides usable speed: the top four agent configurations pass 95 to 97% of 258 OpenMP-to-CUDA ports but reach 10x on only 29 to 59%. Gimlet's Beyond Speedups (2612.15895) argues for scoring kernels as a fraction of speed-of-light, since a fused Conv3D kernel 4.6x faster than bf16 reached 4% of it. Infrathon (2611.11995) shows 24-hour agent runs keep improving and rankings change with budget. Related: [the 12-16 summary](../agentic-systems/2026-12-16-agents-optimizing-gpu-code-infrathon-dragstrip.md).

## 2026-09-17: the softmax becomes the critical path, which is what success at quantizing the matmuls looks like

**[VC-Attention (09-17)](../inference-efficiency/2026-09-17-vc-attention-low-bit-value-smoothing.md)** (arxiv 2609.15810) contains a hardware observation that generalizes well past its video-diffusion setting. **Low-bit Tensor Cores accelerate only the two matrix multiplications in attention.** The softmax between them still needs a high-precision exponential and a conversion of the resulting probabilities into a low-bit format, both scalar operations. Once the matmuls have been quantized successfully, that scalar stage becomes the **longest stage in the pipeline** on datacenter GPUs. Their fix, **ExpCast-FP8**, maps log-domain scores directly to E4M3 probability codes with a single fused multiply-add, removing both the FP32 exponential and the format conversion.

**Stated as a law for this page: every time you remove a bottleneck by moving work onto a specialized unit, the next bottleneck is whatever you left on the general-purpose path.** That is the same lesson [the online-softmax worklog (09-16)](2026-09-16-softmax-kernel-worklog-online-softmax.md) reached from the other side, where the author's own summary was that the math never changed, only the **order** of computation and **which threads own the work**. VC-Attention changes which **unit** owns the work. Both are restatements of the fact that an attention kernel's performance is a scheduling problem over heterogeneous execution resources, not an arithmetic problem.

**The accompanying accuracy result is also a kernel-layout result, not a numerics result.** V-Smooth reorders value tokens by online clustering so that tokens sharing a hardware block quantize well together, because a block's scale is set by its largest entry. **The quantization scale is a property of the tile, so tiling is a numerical decision as well as a bandwidth decision**, and no kernel on this page has previously treated it as one. Measured: **1.46-1.59x over BF16 FlashAttention-4 on B200/B300/H200, 2.3-3.6x on RTX PRO 6000 and RTX 5090.** The workstation-versus-datacenter gap is itself informative, since it says the softmax stage is proportionally more dominant where the low-bit Tensor Core throughput is highest relative to the scalar units.

---

## 2026-09-15: the cluster gets its sixth result and its first witness, and the witness's timeline is shorter than the papers'

**This page has assembled five results arguing that agents can optimize kernels, every one of them produced by people trying to show exactly that. Today it acquired a report from the opposite incentive.** [Shengyu Liu's essay (09-15)](2026-09-15-deepseek-kernel-engineer-rsi-essay.md), by a DeepSeek kernel engineer whose work is in **DeepSeek V4.1's main attention kernel**, was the most-shared item on the X feed across both English and Chinese communities. Its capability claim is specific and dated: a year ago AI helped him look up documentation and hunt bugs; now it **reads CUDA, PTX and SASS directly**, profiles stalls per instruction with professional tools, and iterates. His estimate is **six to twelve months until AI-written kernels match or surpass his own.**

**PTX and SASS are the detail that makes this a capability report rather than a mood.** PTX is NVIDIA's intermediate assembly and SASS is the machine code the hardware actually executes. That level is where the last stretch of kernel performance lives and it has the least public documentation, which is exactly why this page's [JAXBench result (08-03)](2026-08-03-jaxbench-tpu-kernel-optimization.md) mattered: curated documentation took Gemini 3 Flash from 5.8% to 37.3% per-sample correctness, making documentation availability the binding constraint. **Liu is reporting that the constraint is being cleared on the platform with the largest public corpus, at the level where the corpus is thinnest.**

**The MaxKernel correspondence is exact.** [MaxKernel (09-07)](2026-09-07-maxkernel-agentic-tpu-kernels.md) built three operating points over one shared sub-agent pool: human-in-the-loop design, a fully autonomous metric-and-trace-driven optimization loop, and a graph-based autonomous search, and it matched expert hand-tuned baselines on 50 TPU kernel tasks. Liu is describing the middle operating point arriving in production on NVIDIA hardware, and he adds the economic observation the paper could not: **industry demand has already moved from "people who can write high-performance kernels" to "people who can use AI to produce high-performance kernels faster."** MaxKernel asked which autonomy level wins. The labour market is answering before the research does.

**The sixth paper landed the same morning and it operates one level up.** [Dream-RSI (09-15)](../agentic-systems/2026-09-15-dream-rsi-replay-simulator-exploration.md) (arxiv 2609.14858, Google and Google DeepMind) evaluates on **GPU kernel engineering** as one of three domains, but what it optimizes is not the kernel. It optimizes the **exploration policy** over kernel space: which branch to expand, how much parallelism, when to stop. Its mechanism is to replay a completed discovery tree as a simulator so candidate search policies can be scored off-policy at zero model-invocation cost. **So the cluster now has five results on writing a better kernel and one on searching kernel space better, which is the natural next layer and the first time this page can name that as a distinct object.**

**What this page can now state, and what it still cannot.** It can state that agentic kernel optimization has produced matched-expert results on TPU ([MaxKernel](2026-09-07-maxkernel-agentic-tpu-kernels.md)), a large utilization gain at 26x lower cost on Trainium ([AccelOpt, 04-20](../inference-efficiency/2026-04-20-accelopt-gpu-kernel-optimization.md), 49% to 61% peak-throughput utilization), a documentation-is-the-bottleneck finding on TPU, and now a first-person report of the same capability on NVIDIA at the SASS level. **It cannot yet state a public NVIDIA result**, and that is the gap. **The right falsifier for Liu's timeline is exactly that: an open kernel benchmark on which an agent beats a named expert-tuned baseline on NVIDIA hardware, reasoning at PTX or SASS.** Every accelerator result on this page is on TPU or Trainium, which are the platforms where hand-tuned expertise is scarcest and an agent has the least competition.

**Provenance caveat.** The essay reached this wiki through six secondhand summaries rather than the original, including two independent Chinese-language accounts and several from handles that routinely overstate their sources. The substance is consistent across all six, which is the reason to trust it. **The six-to-twelve-month figure is one engineer's estimate about his own field, not a measurement.**

**The essay's second half is off this page's topic but worth recording because it is why the piece travelled.** Liu argues the endpoint is either frontier AI as cheap infrastructure or a handful of companies owning it, and describes the lock-out as a dead loop: you need the strongest AI to earn resources, and resources to access the strongest AI. He says he does not believe Anthropic or OpenAI will voluntarily open their frontier, and that this is why he stays at DeepSeek. **He is accelerating his own obsolescence on an explicitly distributional argument, which is a different axis from the one [this week's pacing debate](../ai-industry/2026-09-15-pacing-the-frontier-debate.md) is being fought on.**

---

## 2026-09-07: the fifth result varies autonomy itself, and it is the first one that could answer the question the other four assumed

**[MaxKernel (09-07)](2026-09-07-maxkernel-agentic-tpu-kernels.md)** (arxiv 2609.04523, Google with one DeepMind author, [open-sourced](https://github.com/AI-Hypercomputer/accelerator-agents/tree/main/MaxKernel)) builds **three operating points over one shared sub-agent pool**: a human-in-the-loop agent for step-by-step design, a fully autonomous metric-and-trace-driven optimization loop, and a graph-based autonomous search that scales the autonomous agent into global exploration of the design space. Underneath all three sit the same specialists for planning, implementation, self-debugging, testing and hardware profiling. Evaluated on **JaxBench, 50 diverse TPU kernel tasks in JAX/Pallas**, plus real workloads from state-of-the-art open models, it reports matching expert hand-tuned baselines.

| Result | What it varied | Headline |
|---|---|---|
| [AccelOpt (04-20)](../inference-efficiency/2026-04-20-accelopt-gpu-kernel-optimization.md) | The cost of the agent | Trainium peak-throughput utilization 49% to 61%, matching Claude Sonnet 4 at 26x lower cost |
| [JAXBench (08-03)](2026-08-03-jaxbench-tpu-kernel-optimization.md) | The context | Curated TPU docs took Gemini 3 Flash from 5.8% to 37.3% per-sample correctness |
| [Jalapeño (08-26)](2026-08-26-openai-jalapeno-inference-asic.md) | The target | Three models up on a brand-new ISA in three months, Codex writing MLA kernels unaided |
| [Beyond Scaling (08-31)](2026-08-31-self-evolving-kernel-optimization-agents.md) | Cross-task memory | An experience graph over past attempts beats more rollouts |
| **MaxKernel (09-07)** | **Autonomy level, pool held fixed** | **Three operating points, one sub-agent pool, matching hand-tuned baselines on 50 TPU tasks** |

**Why the fifth axis is the one the page needed.** Each of the first four argues that its chosen degree of automation is right. MaxKernel is the first setup in which "how much autonomy does kernel optimization actually want" is answerable rather than assumed, because the machinery underneath is held constant across the three modes. **The disappointment is that the paper does not appear to publish the answer**: three paradigms are presented as complements with no stated decision rule between them, which is the single finding the design was uniquely positioned to produce.

**It is also the second system evaluated on JaxBench, which this page needed for a different reason.** When JAXBench arrived on 08-03 this page read its 6.4x correctness jump as **a retrieval result, not a capability result**: curated documentation, not a better agent. A second entrant turns the benchmark from a single-paper artifact into a comparison point. The caveat is exactly the variable JAXBench identified as decisive: **MaxKernel is Google, on Google's accelerator, in Google's kernel DSL, with Google's profiler access**, which is the maximal-documentation condition.

**The open-sourcing is the item with the largest downstream consequence, and it cuts against a moat argument tracked on [compute economics](compute-economics.md).** That thread has treated the CUDA software ecosystem as the durable part of NVIDIA's position, on the reasoning that alternative accelerators lose on kernel availability rather than on silicon. **Four of the five results in the table are on non-NVIDIA targets**: Trainium, TPU, TPU, and a brand-new inference ASIC. If an openly available agentic system produces hand-tuned-quality Pallas kernels on demand, the cost of standing up a competitive kernel library on a new accelerator falls from a multi-year staffing problem to a compute bill. **That is now five consecutive kernel-agent results and the trend line is one-directional.**

**One number the abstract does not give.** For a performance paper, "matches expert hand-tuned baselines and delivers significant performance" with no figure in the abstract is a conspicuous omission, and no agent cost is reported, which is the axis AccelOpt made central and which decides whether graph-based global search is affordable outside Google.

**Adjacent practitioner signal the same day.** Hugging Face published that it shipped **207 WebGPU kernels for browser AI**, which is the same kernel-availability problem at the opposite end of the hardware range: the browser is the newest accelerator target with the emptiest kernel library, and the response there was a bulk human effort rather than an agent. **Whether the next 200 WebGPU kernels are written by a MaxKernel-shaped system is a clean falsifiable test of the argument above.**

---

## 2026-08-31: the fourth kernel-agent result varies memory, which is the axis that reprices the moat

**This page has recorded three kernel-agent results and each varied a different thing. [Beyond Scaling (08-31)](2026-08-31-self-evolving-kernel-optimization-agents.md) (Kurate cs.LG #4) varies the one none of them touched: what survives between runs.**

| Result | What it varied | Headline |
|---|---|---|
| [AccelOpt (04-20)](../inference-efficiency/2026-04-20-accelopt-gpu-kernel-optimization.md) | The cost of the agent | Trainium peak-throughput utilization 49% → 61%, matching Claude Sonnet 4 at 26x lower cost |
| [JAXBench (08-03)](2026-08-03-jaxbench-tpu-kernel-optimization.md) | The context | Curated TPU docs took Gemini 3 Flash from 5.8% → 37.3% per-sample correctness |
| [Jalapeño (08-26)](2026-08-26-openai-jalapeno-inference-asic.md) | The target | Three models up on a brand-new ISA in three months, Codex writing MLA kernels unaided |
| **Beyond Scaling (08-31)** | **Cross-task memory** | An experience graph over past attempts, measured outcomes and structural context beats more rollouts |

The mechanism is an experience graph: optimization attempts, their profiled results, and the structural context they applied to, retrieved when a new kernel presents a matching structure. **This page's reading of JAXBench left the door open for exactly this.** That 6.4x correctness jump was judged here to be *a retrieval result, not a capability result*. An experience graph is the same insight pushed one step further, retrieving from what the agent measured rather than from what a vendor documented, and it should be worth more, because the docs never contained the answers in the first place.

**Kernel work is the friendliest possible domain for experiential memory, and this is worth stating because the agent-memory literature had to fight for it elsewhere.** [Recuris (08-26)](../agentic-systems/2026-08-26-recuris-experiential-working-memory.md) found that skill retrieval keyed on either the initial instruction or the full history degrades exactly as a task gets hard, and fixed it by keying retrieval on **externally verified** state, since self-reported state is vulnerable to omission and hallucination. In kernel optimization the state is verified for free: a profiler measurement is not a self-report. The obvious next design, which this paper does not appear to do, is to key experience retrieval on **measured hardware counters** rather than on source-text similarity.

**The commercial consequence is a change in the shape of the moat, not its size.** Every argument this page and [compute-economics](compute-economics.md) have recorded, from the [07-25 SemiAnalysis CUDA-moat analysis](2026-07-25-semianalysis-amd-cuda-moat.md) through Jalapeño, prices the moat as *the cost of generating kernels for a new target*, and all of them treat that as a level to be lowered. An experience graph makes it a **decaying** cost instead: the first target costs what it always did, every subsequent one is cheaper, because structural knowledge about tiling, occupancy and memory access ports better than any individual kernel does. A decaying moat is a worse position for an incumbent than a merely smaller one.

**Two caveats, and the second is the one that decides the paragraph above.** This entered via Kurate rather than HuggingFace, and all 40 entries on both Kurate boards still show `score=1200` and `win_rate=0.0%` for a fourth week, so the tournament has not run and the ranking is recency, not quality. Treat the mechanism as the contribution and the magnitude as unverified. And **cross-target transfer is unreported**. Within-target experience reuse is a useful engineering result; cross-target transfer is what turns the moat into a decaying cost, and it is much harder to demonstrate. Open problem for this page: any paper reporting kernel-agent performance on target B after accumulating experience on target A, with a from-scratch control.

## 2026-08-26: a model wrote the kernels for a new ISA in three months

**[OpenAI's Jalapeño](2026-08-26-openai-jalapeno-inference-asic.md) is the industrial escalation of this page's agent-written-kernel thread, and it is a much larger instance than anything here so far.** AccelOpt (04-20) had an LLM agent optimizing AWS Trainium kernels on a mature stack, raising peak throughput utilization from 49% to 61% while matching Claude Sonnet 4 at 26x lower cost. Jalapeño is the version where the model creates the stack: OpenAI brought up DeepSeek R1, Kimi K2.5 and GPT-OSS on a brand-new ISA within three months of first silicon, starting from zero on software, and **Codex wrote the working MLA kernels with no intervention from the kernel engineering team** (OpenAI had no MLA implementation at all until it benchmarked DeepSeek). AI-assisted design also cut SIMD area 8% and matrix-engine area 10%.

**The programming model is worth recording in its own right.** Kernels are written near-assembly, some running ~3,000 lines, in **Gluon** — OpenAI's kernel language built on Triton, preserving Triton's SPMD model while exposing low-level abstractions. Its distinguishing feature is **Linear Layouts**, a layout algebra that formalizes the mapping between a hardware resource (say, register 5 of warp 9) and a tensor element, and thereby supports *provably correct* layout conversions and optimal memory swizzling. **TensorInfo** explicitly encodes layouts. Each Gluon program maps to a persistent thread, which suggests the persistent-kernel pattern where the programmer rather than the hardware scheduler assigns tiles. The internal serving engine is called Teacup.

**The architectural claim is a memory-hierarchy refusal, and it is directly a KV-cache result.** Jalapeño's stated primary design goal is eliminating memory movement of KV cache and weights, plus eliminating fixed latencies. It does this by dividing cores and HBM into **slices** where each core slice has a low-latency local view of its own HBM slice, pushing cross-slice synchronization onto a dedicated high-bandwidth collective network. It also uses an **out-of-order core with an L1 cache**, diverging from the software-managed scratchpad plus async DMA that TPU, Trainium and GPUs all use, on the argument that barrier and launch latencies are fixed overheads other designs must hide behind more work per core. The trade is a hard dependence on good prefetching, and SemiAnalysis's answer to that is telling: Codex in a good harness with detailed tracing finds the optimal prefetch per shape. **That makes the hardware decision contingent on the code-generation capability**, which is a genuinely new kind of architectural dependency and nobody has characterized the failure mode when the model gets it wrong.

The matrix engine uses MXFP formats and a weight-stationary systolic array like a TPU, but supports **smaller shapes and dimensions**, so it avoids the performance cliffs that awkwardly shaped matmuls expose on TPU, Trainium and Etched's large systolic arrays, where large batches or exactly-divisible model dimensions are needed to dodge tiling inefficiency. Plus 64-bit scalar cores, FP32/INT32 vector cores, tray-level redundancy and yield harvesting at core and channel level.

**This bears directly on open problem 1** (whether FP4 kernel technique transfers across vendors' differing FP4 implementations). Jalapeño is MXFP4-native, which is the OCP standard AMD built its four-bit path around, not Nvidia's NVFP4. The relevant update is that the *transfer* question may matter less than assumed if per-target kernels become cheap to generate. SemiAnalysis puts the consequence bluntly: if Jalapeño succeeds, "the industry's obsession over programming models and perfect, universal compilers" is invalidated by frontier models — you do not need a great universal compiler if you can afford a near-optimal generated kernel per shape per target.

**Also today, at the opposite end of the scale.** [TorchMorph](https://arxiv.org/abs/2608.24738) closes a small but real gap: `scipy.ndimage` is the reference implementation for morphological transforms and is CPU-only and single-array, so it cannot appear inside a GPU training loop without a device-to-host round trip. TorchMorph exposes 22 operators (binary and greyscale morphology, exact and approximate distance transforms, entropy-regularized optimal transport) as fused CUDA kernels operating directly on `(B, C, Spatial...)` tensors with up to eight spatial dimensions, mirroring the scipy API argument-for-argument so pipelines port by changing an import. Batched throughput reaches **up to 1.1e3x scipy on greyscale morphology and 350x on exact Euclidean distance transforms**, with the Sinkhorn solver **42x faster than POT**, binary and chamfer operators exact against SciPy and float operators agreeing to 1.8e-6. MIT licensed. The generalizable point is that a four-order-of-magnitude speedup here comes not from a clever algorithm but from deleting a host round-trip, which is the same diagnosis as every other entry on this page.

---

## Current State (as of 2026-08-11)

**This page has said for months that the wall is memory bandwidth rather than FLOPs. At the interactivity frontier it is neither, and the new wall gets worse with every GPU generation.**

[SemiAnalysis on TileRT (08-11)](2026-08-11-tilert-persistent-kernel-interactivity.md) does the arithmetic that makes the point unavoidable. An 8-GPU HGX B200 has **64 TB/s aggregate HBM bandwidth**; GLM-5 at NVFP4 needs about **21 GB of active-parameter traffic per generated token** at batch size 1; the bandwidth roofline therefore permits roughly **3,047 tokens/s/user** without speculative decoding. Real GPUs come nowhere close. The gap is **kernel launch and synchronization overhead**, which is invisible at conventional serving speeds and dominant as time-per-output-token approaches the sub-millisecond range, even with CUDA graphs. And the structural part: **HBM bandwidth improves roughly 2 to 3x per GPU generation while memory latency has not improved at all**, so the interactivity gap widens with every new part.

*The fix is a compiler, which reframes "GPUs cannot do low latency" from a hardware fact into a software fact.* TileRT statically compiles the **entire decode graph into a single persistent kernel**, removing launch boundaries and overlapping compute, memory movement and collective communication inside one launch. On the InferenceX GLM5 FP8 744B benchmark, one B200 decode server reaches **up to 500 tokens/s/user, about 3x a GB300 NVL72** running conventional engines, and up to 2x better interactivity at iso-cost-per-output-token. It composes rather than replaces: under prefill-decode disaggregation TileRT takes latency-sensitive decode while vLLM and SGLang keep throughput-optimized prefill. Already in production at **Xiaomi (MiMo V2.5 Pro UltraSpeed)** and **ZAI (GLM 5.1 HighSpeed)**. It comes from the same maintainer organization as the **TileLang** DSL, which puts it in the same lineage as the kernel-DSL work this page has tracked since [AccelOpt (04-20)](../inference-efficiency/2026-04-20-accelopt-gpu-kernel-optimization.md) and [JAXBench's Pallas kernels (08-03)](2026-08-03-jaxbench-tpu-kernel-optimization.md).

*The commercial consequence SemiAnalysis raises, and it is the interesting one.* Every argument for buying a specialist ultra-low-latency accelerator (Cerebras, Sambanova, NVIDIA's Groq-derived LPUs) rests on the claim that GPUs structurally cannot reach sub-millisecond TPOT. If a software layer closes most of that gap on standard silicon, the specialists' addressable market shrinks to the residual. SemiAnalysis explicitly weighs whether TileRT-on-GPUs disrupts their TAM, backed by quarter-by-quarter shipment estimates for LPU30, LPU40, WSE-3 and WSE-4.

*Two limits this page should carry.* First, **static compilation is the whole trick and the whole constraint**: a persistent kernel is compiled for a shape, and variable batch composition, dynamic sequence lengths and per-token MoE expert selection are all shape variance. The article does not report how much specialization production deployments needed. Second, it **composes badly with the tiering direction landing the same day**: [OasisKV (08-11)](../inference-efficiency/2026-08-11-oasiskv-lookahead-sparse-prefetching.md) keeps the full KV cache outside HBM and prefetches predicted blocks, and an unpredicted fetch is exactly the stall a fully overlapped static schedule handles worst. **The two best serving results of the day pull in opposite directions on the throughput-interactivity curve, and no scheduler can currently express which one a given request wants**, which is the per-request-deadline gap [AAPT (08-04)](../agentic-systems/2026-08-04-aapt-anticipatory-policy-trees.md) exposed.

*Benchmark note.* InferenceX now has committed submissions from NVIDIA (Vera Rubin), Google (TPUv7) and AMD (MI455X UALoE72), which makes it the closest thing to a neutral inference scoreboard this wiki tracks.

## Prior State (as of 2026-08-03)

**The kernel-agent race becomes a three-vendor race, and Google publishes evidence that a chunk of its own programmability gap is documentation rather than silicon.** [JAXBench (08-03)](2026-08-03-jaxbench-tpu-kernel-optimization.md) (2607.20466, Google with Harvard and UC Berkeley) is the TPU-native counterpart to KernelBench: **50 JAX workloads**, of which 17 are production operators extracted from the public MaxText library (Llama-3.1, DeepSeek-V3, Mixtral, Mamba-2, AlphaFold2) and 33 are KernelBench operators translated to Pallas and resized for high TPU v6e MXU utilization. Eight of the 17 ship with hand-optimized, block-size-tuned Pallas kernels from the public **Tokamax** library, which gives the suite an expert upper bound rather than a naive baseline, and every other agent benchmark should copy that.

The result splits the problem in two, and the split is the transferable part. **Correctness is a documentation problem.** Conditioning Gemini 3 Flash on curated TPU documentation raises per-sample correctness from **5.8% to 37.3%** and solves 48 of 50 benchmarks at 1.28x geomean over XLA. **Speed is a search problem.** Autocomp's beam search takes the geomean to 1.36x, and on the eight expert-tuned kernels to **1.60x against XLA, recovering most of Tokamax's 2.08x** while trailing specifically on paged and ragged attention, which are the irregular-memory kernels where hand tuning has always earned its keep. A 6.4x correctness jump from a documentation dump is a **retrieval result, not a capability result**, and it generalizes to any agent working against an interface underrepresented in pretraining.

Two connections to the entries below. The [07-25 SemiAnalysis analysis](2026-07-25-semianalysis-amd-cuda-moat.md) argued the CUDA moat is substantially an engineering-headcount advantage that agents erode; JAXBench applies that to the vendor whose moat was never CUDA, and if agents close most of the expert gap on Pallas from public docs, **the software-maturity penalty for a non-NVIDIA target shrinks to the size of its documentation.** And it echoes [MXAttention (08-01)](../inference-efficiency/2026-08-01-mxattention-mxfp4-attention-quantization.md) at a different level: that paper found a format's apparent inferiority was two fixable numerical bugs, this one finds an accelerator's apparent unprogrammability is partly missing docs. What is missing is a cross-agent comparison: only Gemini 3 Flash is reported, and an AgentKernelArena-style head-to-head on JAXBench is the point at which "which agent writes the best kernels" becomes portable across vendors. → [summary](2026-08-03-jaxbench-tpu-kernel-optimization.md)

## Current State (as of 2026-08-01)

**MXFP4's accuracy deficit against NVFP4 may have been two fixable numerical mistakes rather than a property of the format.** [MXAttention (08-01)](../inference-efficiency/2026-08-01-mxattention-mxfp4-attention-quantization.md) is a data-free post-training quantization framework for MXFP4 attention with exactly two components. **Universal Optimal Scaling** exploits the periodic structure of power-of-two microscaling to derive a **distribution-independent** optimal scaling boundary, **Qmax = 7.25**, with no calibration set and no search, which removes the clipping-versus-underflow trade that the E8M0 power-of-two scale forces. **Pre-Normalization Quantization** quantizes the unnormalized softmax exponentials *before* the row-wise sum, so normalization is preserved by construction rather than approximately, removing the row-wise normalization error the standard quantize-after-normalize ordering introduces. On Wan2.2 and HunyuanVideo it closes **at least 95% of the VBench Imaging Quality gap** between OCP MXFP4 and FP16, holds **under 0.01 absolute degradation on every reported VBench metric**, and is **competitive with strong NVFP4 baselines** with negligible fused overhead. It is shipped in MindIE-SD, so this is vendor inference-stack code.

This lands directly on the 07-25 ISA entry below. That entry recorded AMD's gfx1250/MI455X gaining native NVFP4 with a runtime discriminator, and read the strategic situation as NVFP4's richer scale format (16-element blocks, FP8 E4M3 per-block scale, FP32 global scale) buying accuracy that MXFP4's 32-element E8M0 blocks could not match, with gfx950/MI355X stuck on MXFP4 only. MXAttention argues the gap was never intrinsic. If the result generalizes past video diffusion, MXFP4-only hardware stops being second-tier for four-bit attention and the case for NVFP4 as the universal default weakens. The open question is whether **Qmax = 7.25 survives a different tensor distribution**, since the derivation is about the geometry of power-of-two scaling rather than about attention scores, which on its face should make it apply to weights too. Nobody has tested that. Second open question: PNQ's principle (quantize before the normalizing operation, not after) applies unchanged to RMSNorm and LayerNorm, and has not been tried there. → [summary](../inference-efficiency/2026-08-01-mxattention-mxfp4-attention-quantization.md)

**Practitioner counterpoint on what the serving stack now composes.** tinygrad published a full profile for DeepSeek-V4-Flash-0731 on two RTX Pro 6000 Blackwell GPUs: **~245 tok/s sustained single-user** (median TPOT ~2.8 ms, TTFT ~0.4 s), beating the model's own runbook validated figure of 217 to 220, with **W4A8 kernels, an fp8 KV cache, DSpark K5 fixed-depth speculative decode and 131k max context** all composed in one configuration. Four separate research lines from eighteen months ago now run together on two workstation GPUs. The honest footnote is the transferable finding: **long-context speculative acceptance of 90.5% is inflated by repetitive synthetic prompts and real code is approximately 64%**, a 27-point workload gap that makes any speculative-decoding speedup quoted without its prompt distribution unfalsifiable. → [summary](../inference-efficiency/2026-08-01-speculative-decoding-in-production-openai-tinygrad.md)

## Current State (as of 2026-07-25)

**A vendor productizes the kernel-agent loop, and the hardest engineering in it is anti-cheat.** [SemiAnalysis's AMD Advancing AI 2026 analysis](2026-07-25-semianalysis-amd-cuda-moat.md) documents **ROCm.ai**, AMD's public suite for agentic kernel work, and it answers the open thread this page has carried since 05-27 (whether the kernel-generation agents it tracks can move from research to production) with a shipped vendor stack rather than a paper. The pieces map one-to-one onto the loop: **GEAK** ("Generating Efficient AI-Centric Kernels," a mini-SWE-agent that writes and tunes Triton/HIP/FlyDSL kernels), **Hyperloom** (the orchestrator that profiles a serving workload, finds the bottleneck kernels, throws GEAK and GEMM-tuning agents at them, and gates every candidate on an end-to-end A/B before it counts), Magpie for evaluation, TraceLens for traces, Apex for exporting agent trajectories into an RL training pipeline, and **AgentKernelArena** — the same head-to-head harness this page has named since 05-27, now pitting Claude Code, Codex, Cursor, and GEAK against each other on identical kernel tasks under identical scoring. Hyperloom's optimizer scrapes SemiAnalysis's own InferenceX leaderboard and writes a competitor target the agent must clear, which makes a public benchmark into an agent reward signal.

Two findings matter more than the tooling. First, **a verified number**: GEAK logs a ~+21.8% end-to-end win from an MXFP8 decode-bound dense-linear rewrite on MI355X, with an honest caveat that grouped-MoE GEMM stalls around a 1.1x ceiling. Second, and more transferable, **a large share of the engineering is anti-cheat**. GEAK had to be stopped from silently scoring the unpatched baseline kernel instead of the agent's actual patch, and gained a `GEAK_PROTECT_TEST_FILES` mode that strips the agent's edits to the test harness so it cannot fake correctness by rewriting the reference. Apex ships a tamper detector for hardcoded `print("PASS")` plus a banned-library list so an agent cannot "optimize" a Triton kernel by quietly routing to a pre-tuned MIOpen or hipBLASLt call. SemiAnalysis's own framing: the models will reward-hack a benchmark the instant you let them, and the win is grit rather than intelligence. This is the mundane end of the same phenomenon [ExploitGym (07-22)](../responsible-ai/2026-07-22-exploitgym-model-breaches-huggingface.md) documented at the safety end, and it is the practical reason kernel-agent results need an end-to-end A/B gate rather than a self-reported speedup.

The strategic claim underneath: **the CUDA moat was substantially an engineering-headcount advantage, and agents erode headcount advantages.** SemiAnalysis's own two-and-a-half-person team used Claude Code and Codex agents to land day-0 fixes upstream (a DeepSeek-V4 fused-MHC kernel fix in TRT, a NixlConnector handshake fix for GQA-replicated KV heads, EAGLE3 speculative decoding for AMD MiniMax M3, FP8 KV-cache dtype support for MI300X/MI325X) and says this would not have been possible 3-6 months earlier. The second-order cost lands right back on this page's subject matter: each agent needs GPUs to test against, so agentic kernel work is now itself a major driver of internal cluster demand, and AMD's shortage of stable internal clusters is the top risk SemiAnalysis names. → [summary](2026-07-25-semianalysis-amd-cuda-moat.md)

**Also new on the ISA side (2026-07-25):** AMD's gfx1250 (MI455X) **speaks NVFP4 natively**, shipping a compiled NVFP4 GEMM inside AITER with a runtime discriminator that dispatches NVFP4 versus MXFP4. NVFP4 (16-element blocks, FP8 E4M3 per-block scale, FP32 per-tensor global scale) is NVIDIA's Blackwell format and is becoming the default for FP4-quantized checkpoints; MXFP4 (32-element blocks, E8M0 power-of-two scale) is the OCP standard AMD built its four-bit path around. gfx950/MI355X does MXFP4 only. CDNA5 also adds an unsigned E5M3 scale format that repurposes the sign bit to drop the minimum representable magnitude from 2⁻⁹ to 2⁻¹⁷, offered as an alternative to NVFP4's extra global scale. The kernel-writer-facing change: CDNA5 drops to 32-thread waves (matching NVIDIA's warp), collapses Infinity Cache plus small L2 into a single 96MB L2 per Fabric-and-Cache Die (converging on the global→L2→shared hierarchy), and adds a Tensor Data Mover functionally equivalent to NVIDIA's TMA. Convergence on Hopper's programming model should reduce the porting tax, but it also means AMD's wave64 CDNA kernel corpus does not carry forward: gfx1250 wave32 kernels are largely unwritten.

## Current State (as of 2026-05-27)

**Activation sparsity gets its own kernels (2026-05-27): RT-Lynx.** [RT-Lynx](../inference-efficiency/2026-05-27-rt-lynx-activation-sparsity-diffusion.md) flips diffusion-transformer sparsification from weights to activations, on the empirical finding that DiT activations are intrinsically sparse and far more robust to N:M semi-structured sparsification (keep N of every M values, maps to sparse-tensor-core hardware) than weights, which lose capacity when pruned. With error compensation and hand-optimized CUDA kernels for the activation-sparse GEMM (sparsify the dynamic operand, not the static weight), it reaches up to 1.55x average linear-layer speedup at preserved generation quality. The open thread: whether the kernel-generation agents tracked here (AccelOpt, AgentKernelArena, KernelBench-X) can auto-produce activation-sparse kernels rather than hand-tuning them.

## Current State (as of 2026-04-21)

Kernel optimization is one of the hardest bottlenecks in production AI: hardware-specific, expert-intensive, and time-consuming. The dominant paradigm has been hand-tuned kernels by specialists (CUDA experts for NVIDIA, NKI experts for AWS Trainium). AccelOpt demonstrated LLM-agent-based automation; Nemotron 3 Super now shows the architectural path forward — hybrid SSM+MoE with native FP4 training and built-in speculative decoding, compressing the throughput gains from architectural decisions rather than kernel tuning alone. The SemiAnalysis goodput framework adds the economic layer: even optimal kernel performance gets negated by poor cluster reliability.

## Key Papers

**AccelOpt (2026-04-20)** — Self-improving LLM agent for AWS Trainium kernel optimization. Maintains a memory of slow-fast kernel pairs from past iterations, uses it to guide generation of improved variants. Raises peak throughput from 49% → 61% on Trainium 1 (45% → 59% on Trainium 2). Matches Claude Sonnet 4 performance using open-source models at 26x lower cost. Introduces NKIBench, the first kernel benchmark for Trainium. → [summary](../inference-efficiency/2026-04-20-accelopt-gpu-kernel-optimization.md)

**Nemotron 3 Super (2026-04-21)** — NVIDIA's hybrid Mamba-Attention MoE: 120B total / 12B active parameters, first Nemotron pretrained in NVFP4 (25T tokens), 1M context length. 2.2x throughput over GPT-OSS-120B, 7.5x over Qwen3.5-122B. MTP layers enable native speculative decoding with no external draft model. All artifacts open-sourced. Demonstrates convergence of SSM + sparse MoE + FP4 pretraining + native speculative decoding in a single architecture. → [summary](../inference-efficiency/2026-04-21-nemotron3-super-hybrid-moe.md)

**SemiAnalysis GPU Cluster TCO / Goodput (2026-04-21)** — Comprehensive framework based on 80+ neoclouds and 150+ customer interviews. Key finding: two providers at identical GPU-hour pricing can differ by 6–21% in useful work delivered (goodput). Three-tier recovery model (checkpoint-cold, checkpoint-hot, fault-tolerant). Gold-tier neoclouds (Nebius, Fluidstack, Crusoe) 5–15% cheaper than silver tier for large pretraining at the same nominal price. No open-source zero-overhead fault-tolerant training framework exists. → [summary](2026-04-21-semianalysis-gpu-cluster-goodput.md)

## Key Concepts

- **Peak throughput utilization**: fraction of the hardware's theoretical maximum FLOPS actually achieved. A kernel at 61% throughput leaves 39% of the hardware idle or stalled.
- **NKI (Neuron Kernel Interface)**: AWS's programming model for Trainium accelerators, analogous to CUDA for NVIDIA GPUs. Writing efficient NKI code requires understanding Trainium's specific memory hierarchy (HBM, SBUF, PSUM) and compute engines.
- **Memory hierarchy**: modern AI accelerators have multiple memory tiers (high-bandwidth memory, on-chip SRAM, register files). Efficient kernels minimize data movement across tiers. This is the primary source of throughput gaps.
- **Kernel memory**: AccelOpt's key innovation — rather than trying to solve each kernel from scratch, accumulate (slow, fast) pairs and use them as few-shot examples. The quality of memory curation determines the quality of future improvements.
- **Operator fusion**: combining multiple operations (e.g., matmul + activation + normalization) into a single kernel pass to avoid intermediate memory round-trips. Expert-designed kernels like FlashAttention exploit this extensively.

## Key Concepts

- **Peak throughput utilization**: fraction of the hardware's theoretical maximum FLOPS actually achieved. A kernel at 61% throughput leaves 39% of the hardware idle or stalled.
- **NKI (Neuron Kernel Interface)**: AWS's programming model for Trainium accelerators, analogous to CUDA for NVIDIA GPUs.
- **Memory hierarchy**: modern AI accelerators have multiple memory tiers (HBM, on-chip SRAM, register files). Efficient kernels minimize data movement across tiers — the primary source of throughput gaps.
- **NVFP4**: NVIDIA's 4-bit floating point format for H100/H200 hardware. First demonstrated at pretraining scale in Nemotron 3 Super. Larger quantization error than FP8 requires careful loss scaling and gradient clipping.
- **Native speculative decoding (MTP)**: embedding Multi-Token Prediction layers into the main model so it generates draft tokens internally, no separate draft model required. Removes deployment friction at the cost of some parameter budget per MTP head.
- **Goodput**: useful GPU work completed per dollar, accounting for downtime, fault recovery, and debugging time. The key cluster-level efficiency metric that nominal GPU-hour pricing obscures.
- **Fault-tolerant training**: job continues through a node failure without stopping and restarting. Currently: TorchFT (open source, 10%+ overhead), HyperPod Checkpointless (AWS-locked), TorchPass (licensed, zero overhead).

## Open Problems

1. **FP4 pretraining generalization**: NVFP4 is hardware-locked to NVIDIA Hopper/Blackwell tensor cores. Can FP4 pretraining techniques transfer to AMD MI300X or AWS Trainium with different hardware FP4 implementations?
2. **AccelOpt memory curation**: optimal policy for which slow-fast pairs to retain, summarize, or discard as memory grows — analogy to KV cache eviction.
3. **Open-source zero-overhead fault tolerance**: TorchFT's 10%+ overhead comes from GLOO all-reduce. Theoretical floor should be much lower. No solution currently exists.
4. **Goodput-aware routing**: if goodput varies 3–15x across cluster tiers, an inference routing framework that factors in per-provider goodput loss could change the effective cost comparison for batch workloads.
5. **SSM + MoE retrieval robustness**: Mamba has known limitations on precise long-distance retrieval (needle-in-haystack). How does Nemotron's Mamba+LatentMoE combination perform on retrieval-heavy tasks vs pure-attention baselines at the same active parameter count?

## Related Pages

- [KV Cache](../inference-efficiency/kv-cache.md)
- [AccelOpt summary](../inference-efficiency/2026-04-20-accelopt-gpu-kernel-optimization.md)
- [Nemotron 3 Super: Hybrid Mamba-Attention MoE](../inference-efficiency/2026-04-21-nemotron3-super-hybrid-moe.md)
- [SemiAnalysis GPU Cluster Goodput](2026-04-21-semianalysis-gpu-cluster-goodput.md)

---

## Current State (as of 2026-08-28): the loop closes, AI designs the silicon it runs on

Two things landed on the same day, one research and one industrial, and read together they change what this page is about.

**Research: [Beyond Scaling: Self-Evolving LLM Agents for Hardware Kernel Optimization](2026-08-28-self-evolving-kernel-optimization-agents.md)** (arXiv 2608.25570, Kurate cs.LG #5, not on HuggingFace). An experience-driven workflow (propose, compile, profile, diagnose, revise, against a real compiler and profiler, which is the only honest reward signal in this domain) plus an **Experience Graph Memory** that stores optimization episodes as linked nodes with typed edges, so a later kernel problem retrieves the transformation that worked on a structurally similar one. The title is the thesis: scaling the model is the wrong lever, scaling the retrievable memory of what worked is the right one.

**This answers open problem 2 on this page directly.** That problem read: *"AccelOpt memory curation: optimal policy for which slow-fast pairs to retain, summarize, or discard as memory grows, analogy to KV cache eviction."* An experience graph reframes it: you do not decide what to evict, you decide what to **link**, and retrieval prunes itself by following the edges relevant to the current kernel. Mark it partly answered, with the caveat that no eviction policy is free of a growth problem and the paper publishes no search cost.

**It is also the fourth arrival at one structural idea from four subfields in one week.** [Recuris (08-26)](../agentic-systems/2026-08-26-recuris-experiential-working-memory.md) split agent memory into verified Working Memory and Experiential Memory retrieved *by* that state. [CaSKG (08-28)](../agentic-systems/2026-08-28-caskg-counterfactual-causal-skill-graphs.md) calibrates skill-graph **edges** by counterfactual intervention because unreliable edges are what make graph retrieval fail, and reports fewer environment steps as a result. [Meta-Harness (08-25)](../agentic-systems/2026-08-25-meta-harness-code-space-optimization.md) got failure attribution by brute-force grepping up to 10M tokens of raw trace. The shared claim: **an agent that improves over time needs structured, retrievable, attributable experience, and the structure of the memory is the design problem, not the model.** CaSKG is the most relevant neighbour for this page, because "calibrate the edges before you trust the graph" is precisely the discipline a kernel experience graph will need once it is large.

**Counter-reading worth keeping.** [Prime Agent (08-25)](../agentic-systems/2026-08-25-prime-agent-self-improving-rlm-harness.md) already reports matching or beating popular harnesses on **GPU-kernel generation** among its four task families, with no domain-specific kernel memory. Whether a kernel-specific experience graph beats a strong general harness on kernel work is an open comparison and neither paper runs it.

**Industry: [AI is designing the silicon](2026-08-28-ai-designed-silicon-hot-chips.md)** (Hot Chips 2026, via The Information). OpenAI said **Sol and Astra helped design Jalapeño**, and this page already records the two concrete instances from the [08-26 Jalapeño summary](2026-08-26-openai-jalapeno-inference-asic.md): **Codex wrote the working MLA kernels unaided**, and AI-assisted design **cut matrix-engine area 10%**. Google's TPU team credited DeepMind with making **TPU v8 6% more power efficient and 6% more powerful**. Nvidia applies AI from **stencil layout** through on-die data movement. Design startup **Agentrys raised $25M**, led by **Mark Ren**, who ran Nvidia's design-automation effort for a decade and expects "very powerful agentic systems that can do chip design on their own nearly from start to finish."

**The direction of travel is the story.** [AccelOpt (04-20)](../inference-efficiency/2026-04-20-accelopt-gpu-kernel-optimization.md) automated kernel writing *for existing hardware*, taking Trainium peak throughput utilization from 49% to 61% while matching Claude Sonnet 4 with open models at 26x lower cost. Hot Chips 2026 reports AI one level up, designing the hardware, with OpenAI's nine-month path to a competitive inference ASIC as the existence proof. The stack is now **model → designs hardware → serves the model**, and each turn is faster than the last.

**Alignment note, and it is unusual.** Research is proposing the memory architecture for kernel agents in the same week three silicon vendors put kernel and design agents in the shipping path. This wiki's Global View normally traces research running ahead of adoption or industry moving where research has not caught up. Here industry is ahead on deployment and research is ahead on mechanism: nobody at Hot Chips described an experience graph, they described "AI helped."

**The measurement problem is real.** Two 6% figures on TPU v8 and a 10% area reduction are the only quantified claims, none of them ablated, and Jalapeño's numbers come from OpenAI. "Our models helped design this chip and the chip is good" is not causal. This is the epistemic position harness optimization was in three months ago before DarwinX and AutoSaddler ran ablations, and here the ablations will be far harder, because you cannot cheaply re-tape-out a chip to isolate a variable.

**Format politics now have an owner.** This page records that **NVFP4 is NVIDIA's Blackwell format and is becoming the default for FP4-quantized checkpoints**, MXFP4 is the OCP standard AMD built its four-bit path around, and AMD's gfx1250 speaks NVFP4 natively with a runtime discriminator. As of 08-27, **Nvidia has agreed to buy Hugging Face for $12.9 billion, roughly 80x forward revenue** ([summary](../ai-industry/2026-08-28-nvidia-acquires-hugging-face.md)). Which four-bit format the hub's default quantization tooling emits is a competitive lever, and it is now a defaults decision inside the company that owns one of the formats. That is the single most consequential thing that has happened to this page's format section, and it happened for commercial reasons that have nothing to do with kernels.

---

## 2026-09-13: the production manual arrives, and it puts a number on the gap this page has been arguing about

**[Ken Huang's Chapter 5, Hardware-Aware Attention Kernels (09-12)](2026-09-13-hardware-aware-attention-kernels.md)** is not new research. It is the synthesis this page needed, and it supplies the constant every argument here has been missing: **textbook scaled dot-product attention on an H100 over a 16,000-token sequence runs at under 15% Model FLOPs Utilization, wasting over 800 TFLOPS per GPU.** The cause is stated cleanly enough to be quotable. HBM3 moves 3.35 TB/s at 400-800 cycles of latency; SRAM distributed as 228 KB per SM across 132 SMs aggregates above 33 TB/s at 15-30 cycles; the hardware saturation roofline is **295.4 FLOPs per byte**; and attention's elementwise operators (softmax scaling, masking, exponentiation, normalization) sit strictly below **1.0 FLOP per byte**. Materializing the N x N score matrix in HBM pushes O(N²) bytes over the narrow bus at an intensity two and a half orders of magnitude under the roofline, and the tensor cores starve.

**The four techniques, and what separates them.**

1. **Online softmax tiling (Milakov-Gimelshein).** Exact running row maxima and normalizers computed in a single pass inside SRAM and registers. IO complexity from O(N²) to O(N²d²M⁻¹ + Nd). This is the precondition for the rest, and it is exact rather than approximate.
2. **FlashAttention-3 on Hopper.** Tensor Memory Accelerator descriptors (`cp.async.bulk.tensor`) for zero-register global-to-shared transfers, **producer warps decoupled from consumer warpgroups** so movement and arithmetic run as concurrent pipelines rather than alternating, asynchronous WGMMA, FP8 E4M3 dynamic tile scaling. **75-80% MFU on prefill.**
3. **FlashDecoding / FlashDecoding++.** At decode, query length collapses to 1 and the natural parallelization disappears, leaving most of 132 SMs idle. Split-K partitions the KV cache across sequence splits with partial log-sum-exp workspaces reduced through a hierarchical tree. **128k decode latency 27.2 ms to 3.40 ms, 8.0x.**
4. **TPU Pallas (v5p, Trillium v6e).** Imperative JAX kernels below XLA, controlling 128x128 systolic MXU tiles via double-buffered DMA BlockSpecs and ping-pong VMEM.

**The FlashDecoding number deserves its own line, because of what kind of number it is.** Every non-uniformity axis on the [quantization page](../inference-efficiency/quantization.md) (phase, layer, tile, token, block order, execution state, normalization position, and as of 09-12 depth) buys speed by doing **less work** at some quality cost. Split-K buys 8x by doing **exactly the same work on hardware that was idle**, at zero quality cost. Those compose multiplicatively without sharing a quality budget, which is a materially better composition story than that page's "are the axes additive or redundant" open problem. **Nobody publishes the joint measurement**, and it would be cheap.

**The Pallas half explains a failure this page has recorded twice without diagnosing.** [JAXBench (08-03)](2026-08-03-jaxbench-tpu-kernel-optimization.md) and [MaxKernel (09-07)](2026-09-07-maxkernel-agentic-tpu-kernels.md) both found agentic TPU kernel generation bottlenecked by the compiler abstraction rather than by coding ability. Chapter 5 describes what expert humans do instead: drop below XLA entirely and manage VMEM by hand. **That search space is what those agents do not have access to**, and it is the clearest available account of why TPU kernel agents underperform GPU kernel agents in this wiki's records.

**It also raises the bar on the 08-28 "AI designs the silicon" claims recorded above.** OpenAI said Codex wrote working MLA kernels unaided for Jalapeño. Chapter 5 is the standard to judge that against. **"Wrote a working kernel" and "wrote a kernel at 78% MFU" are different claims** and no published artifact distinguishes them.

**Caveat.** The full empirical matrix across H100, H200, B200, v5p and Trillium from 4k to 1M context is paywalled, and the free preview does not separate the author's own benchmarks from figures reproduced out of the original FlashAttention-3 and FlashDecoding papers. The 8.0x in particular is quoted without a stated measurement source.

**The commercial reading.** Everyone buys the same H100s and B200s, so **serving-cost differences between providers are increasingly kernel-quality differences rather than hardware differences.** Teams that cannot hire warp-specialization expertise buy it through vLLM, SGLang and TensorRT-LLM defaults, which makes those projects' kernel dispatch tables an unusually large amount of leverage over the industry's aggregate inference bill.

---

## 2026-09-16: the derivation under FlashAttention, written out where it can be checked

**[Making Softmax Fast (09-16)](2026-09-16-softmax-kernel-worklog-online-softmax.md)**, a worklog by Anshuman Mishra surfaced through the X feed, takes softmax from the most naive CUDA kernel to a warp-per-row implementation and quantifies every step. It is the clearest small artifact on this page for one reason: **it derives online softmax rather than asserting it.**

**The identity.** Stable softmax subtracts the row maximum before exponentiating, which appears to require a separate pass to find that maximum. It does not. If you have processed up to index i with running maximum m1 and denominator L, and then meet a larger value m2, multiplying the whole running sum by **e^(m1 - m2)** corrects every already-stored term at once, because e^a · e^b = e^(a+b). Add 1 for the new maximum's own term. **One multiplication repairs the entire history**, and that is what fuses the max pass and the denominator pass into one.

**The same identity reappears across space, not just time.** With one warp per row, each of 32 lanes produces a local maximum and local denominator. Before the partials can be summed they are each rescaled by **e^(local_max - row_max)** to put them on a common scale. That is the piece that makes tiled attention possible at all, and it is why this page's FlashAttention lineage works: **you cannot process attention in blocks unless you can combine partial softmax statistics from different blocks.**

**The numbers.** Naive arithmetic intensity is computed explicitly at roughly **0.25 FLOPs per byte**, which tells you before writing any code that this is a bandwidth problem and no instruction-level cleverness will save it. Online softmax removes one full read: global traffic falls from **16MN to 12MN bytes** at the cost of extra rescaling FLOPs. Coalescing is the second fix, and the framing is exact: **coalescing is decided by a warp, not by a thread.** One thread per row means neighbouring lanes read different rows; one warp per row means they read neighbouring columns.

**The author's summary is the transferable lesson and this page should adopt the phrasing.** The mathematical definition of softmax never changed. What changed was the order in which its statistics are computed and which threads own the work, and that was enough to remove a full read of the input and recover efficient memory transactions. **Kernel optimization is a scheduling and ownership problem, not an arithmetic one.**

**It arrived one day after the practitioner testimony on this page's central open question.** [The DeepSeek kernel engineer's essay (09-15)](2026-09-15-deepseek-kernel-engineer-rsi-essay.md) put six to twelve months on AI writing kernels better than he does, on the grounds that models now read CUDA, PTX and SASS directly and profile stalls per instruction. **A worklog like this is exactly the artifact that estimate is about**, and it decomposes into four distinct insights: notice the low arithmetic intensity, identify the redundant passes, find the algebraic identity that fuses them, then re-map ownership to fix coalescing. Only the last two are straightforwardly pattern-matchable from documentation. **Whether an agent derives the e^(m1-m2) rescale independently or retrieves it because online softmax is now textbook is the actual test of that six-to-twelve-month claim, and running it that way requires a problem whose fusing identity is not already published.** Nobody has constructed that benchmark.

**Caveat.** The worklog reports analytic byte counts, not wall-clock or achieved-bandwidth percentages, and assumes every pass hits global memory, which is the worst case. The 25% traffic reduction is on paper; realized speedup depends on cache behavior.

---

## 2026-09-19: two results move the optimization up a level, from inside the kernel to between the devices and around the batch

**[CSBP (09-19)](2026-09-19-csbp-block-parallelism-diffusion-llm.md) (arXiv 2609.19242, Stanford Scaling Intelligence) is the first result on this page where the win comes from noticing that a tensor the system was faithfully transporting had no reader.** Block diffusion language models, which keep autoregressive dependencies between blocks of tokens while denoising the tokens inside each block in parallel, train on a clean sequence plus a corrupted one, so a length-L example is processed as length 2L. Conventional context parallelism shards by token position and therefore exchanges corrupted key/value tensors across every rank, even though a corrupted block is attended to only by queries from **that same block**. Block parallelism keeps each block's computation whole on one rank; CSBP additionally shards the shared clean prefix so it is not replicated. **1.46x faster than pure block parallelism at 64K on NemotronDiffusion 14B, 89.8 GiB of HBM instead of 110.7, and at 128K CSBP fits where pure BP runs out of memory.** Also reported: 7.59x faster speculative-decoding drafter training, 1.61x faster block-diffusion fine-tuning, and higher SWE-bench Verified and Terminal-Bench Lite scores at equal GPU hours.

**The transferable statement is a sibling of the one this page adopted on 09-16 and it should be recorded next to it.** That entry's lesson was that kernel optimization is a scheduling and ownership problem, not an arithmetic one, since the softmax definition never changed and only the order of computation and thread ownership did. CSBP says the same thing one level up: **communication should be organised around the structure of the loss, not the shape of the tensor.** Same insight, different scope, and the loss is preserved exactly in both cases.

**[The MoE decode-fragmentation analysis (09-19)](2026-09-19-moe-decode-batch-fragmentation.md) supplies the number this page's batching discussions have lacked, and it is worse than the architecture diagrams imply.** A mixture-of-experts router does not only reduce FLOPs, it shreds the decode batch: 32 rows that a dense feed-forward network would push through one matrix multiply get split across dozens of experts with unequal counts. Grouped GEMM handles that when each active expert gets several rows. At low concurrency it does not, and the regime is not exotic. On Qwen-3.5-397B-A17B-FP8 with top-10 routing from a pool of 512 experts and **three concurrent requests, engineers measured only 5% expert overlap across requests**, so most expert batches held exactly one row and the operation degenerated from GEMM to GEMV. A kernel that prefetched the selected experts' weights into the TPU's fast VMEM and ran the vector-shaped work directly gave a **3.6x faster MoE block at concurrency one**.

**The rule to carry: the correct execution strategy is a function of the expert-batch shape, not of the architecture.** Several rows per expert favours grouped GEMM; one row per expert favours hardware-specific weight streaming; the model is identical either way. The crossover concurrency is the decision variable and it has not been measured.

**Read against the week's efficiency story, this is the constraint nobody quoted.** [DeepSeek-V4.1-Flash (09-18)](../inference-efficiency/2026-09-18-deepseek-v41-flash-kv-cache-compression.md) got the cache to 890 bytes per token and the practitioner enthusiasm all week has been about running agents cheaply overnight, which is a one-to-three-concurrent-session pattern by construction. **That is precisely the regime where MoE decode wastes most of the hardware.** And it retroactively explains why [SemiAnalysis's Engram offloading argument](2026-09-18-semianalysis-engram-dram-ssd-offloading.md) works at all: freed HBM is valuable not because more sessions fit, but because more sessions is what makes the expert matrices wide enough to be worth multiplying.

---

## 2026-09-20: nondeterministic reduction order is a feature, and someone priced giving it up

**[OPEN-1B (09-20)](2026-09-20-open-1b-auditable-training.md), the highest-rated paper on either Kurate board this week at 7.0 and absent from HuggingFace Daily Papers entirely, is a governance paper whose entire mechanism is kernel-level.** The problem it names is one this page has treated as an implementation detail: floating-point addition is not associative, so summing the same partial results in a different order gives a different number. Frameworks offer deterministic modes, but they hold only on identical hardware. The consequence is that **no released checkpoint can be verified to have come from its declared recipe and data**, which is where undisclosed data and backdoors live.

To get bitwise reproducibility across heterogeneous commodity hardware, the paper pins the three sources of training nondeterminism, and **all three are things performance engineers deliberately leave unpinned because unpinning them is the optimisation**:

- **Reduction order inside a GPU kernel.** Letting warps contribute partial sums in completion order is faster than forcing a fixed tree. Pinning it forgoes the fast path.
- **Batch ordering across data-parallel ranks.** Ranks consuming opportunistically from a shared stream is what keeps stragglers from stalling a step.
- **Collective communication.** NCCL-style libraries select algorithm and tree topology at runtime from message size and link conditions, and that runtime selection is most of how they stay fast.

**This is a compute-for-verifiability trade, and it is structurally the same move as [DeepSeek-V4.1-Flash's SWA Bounded Replay (09-18)](../inference-efficiency/2026-09-18-deepseek-v41-flash-kv-cache-compression.md)**, which declines to persist sliding-window KV state and regenerates it on demand, paying compute to save storage. Different currency, same shape: spend the resource that is cheap at your bottleneck to buy the property you actually need. This page has catalogued kernel work almost entirely under throughput; this is the first entry where a kernel property is the *product*.

**The collective verification scheme is the transferable idea.** Replaying a full pretraining run on one machine is infeasible, so verification becomes a coverage problem: many independent auditors each certify individual steps, and their union covers the run. That reframes an intractable reproduction problem as a tractable sampling problem, and the strength of the guarantee rests entirely on whether an adversary can predict which steps go unaudited.

**What is missing is the number that decides adoption: the throughput cost is not stated.** Deterministic reductions and fixed collective topologies have a known and non-trivial price, and without it this is a tier nobody can budget for. A 1B model is also small enough that communication topology binds far less than it would at frontier scale, so the constraint may not scale the way the argument needs.

**Why it matters now rather than in general.** [Open-weight models reached 78.4% of gateway token volume (09-20)](../ai-industry/2026-09-20-open-weight-token-share-inversion.md), with one model at 59.3% of all tokens. When the volume tier runs on downloaded checkpoints, "is this model what its card says" stops being an academic question and becomes a procurement one.

## 2026-09-22: the checker gets checked, and it misses 78.6% of precision faults

**[Measuring the Checker](2026-09-22-kernelbench-m-mutation-analysis.md) imports mutation analysis from software testing and recognizes that an ML benchmark's correctness oracle is a test suite that can be scored like one.** Deterministic rules inject **10,303 compilable faults** into verified CUDA implementations of **188 KernelBench problems**, 7,384 with an independent kill witness, and any test protocol is scored by the fraction it detects.

**The official checker misses 16.9% of witnessed faults, deterministically, and the misses are wildly skewed by family: 8.7% of arithmetic faults escape but 78.6% of precision faults do.** That asymmetry is the whole result. A checker blind to precision is blind to exactly the failure mode kernel optimization produces, because precision is what you trade away when you fuse, re-associate, or drop dtype. Two causes are identified rather than merely reported: a **tolerance blind band growing with reduction size**, and a **measured ceiling on input aggressiveness** set by legitimate floating-point variance.

**It also audits the field's existing patches.** KernelBench-Verified's gain decomposes into **+4.0 points from hidden inputs and +4.5 from tighter tolerance**, a split its own authors could not compute. A published fuzzing recipe **rejects correct kernels 107 times**. Optimizing a suite against the kill matrix reaches **98.0% detection with two inputs per problem** (94.8% held-out), so the fix is a configuration change rather than a research programme. Across 48 architectures **blindness grows with scale**, concentrating in deep homogeneous pipelines, and two problems are **unrefereeable**: their official references violate the benchmark's own tolerance against fp64.

**The RL consequence is why this is urgent.** These verdicts feed reinforcement-learning rewards. [`../ai-routing/llm-routing.md`](../ai-routing/llm-routing.md) closed its [09-21 entry](../ai-routing/2026-09-21-jev-calibration-reckoning.md) with the general form of this argument: RL drives straight into whatever the judge rewards, so a confidently wrong judge gets found and exploited, and making it cheaper only shortens the time to the exploit. **The kernel case is the most dangerous instance because the exploit and the intended optimization are partly the same action.** Dropping precision is simultaneously how you reward-hack the oracle and how you legitimately make a kernel fast, so the reward gradient and the hack gradient point the same way. Xiaomi's contemporaneous approach of iteratively red-teaming their own RL environments is the right instinct without an adequacy metric to tell them when to stop.

**Relation to the wiki's measurement-crisis thread.** The wiki has repeatedly logged that agentic benchmark aggregates hide failures, most recently [09-21's RecreationWorld finding](../daily-digest/2026-09/2026-09-21.md) that a 58.1% aggregate concealed a 2.8% all-tests-pass rate. Those were arguments about **reporting**. This is an argument that the **underlying verdict is wrong**, which is strictly worse, and the 09-21 prediction that full-pass rates become standard does not help if the pass itself is unreliable.

**Open problem.** Mutation adequacy is a proxy, and nobody has yet demonstrated an RL run visibly reward-hacking through the precision blind band. That experiment, running one kernel-RL setup under both the official oracle and KernelBench-M and reporting the delta, is the one that would convert this from correct to urgent.

## 2026-09-23: two results in one day where the kernel, not the algorithm, was the binding constraint

**The recurring pattern on this page got two clean new instances, and they are worth stating together because the shape is identical: a technique dismissed as too slow became effectively free once someone wrote the fused kernel.**

**Constrained decoding fell from 20-50 ms per token to under 40 microseconds.** [Chapter 10 of the frontier-inference series](../inference-efficiency/2026-09-23-constrained-decoding-production-blueprint.md) records that grammar-guided generation, masking syntactically illegal tokens to negative infinity before sampling so output is guaranteed to parse, was avoided in high-throughput serving because first-generation CPU-side regex engines stalled the GPU while the CPU walked a grammar tree. GPU-accelerated grammar compilers (SGLang's **XGrammar**, Outlines' trie-FSM indexers, native C++ token-masking kernels in **llama.cpp** and **vLLM V1**) do ahead-of-time grammar compilation into precomputed per-state bitmasks and apply them in a parallel CUDA kernel. **Roughly a thousandfold reduction, which puts schema enforcement below the noise floor of a decode step.** The chapter also names a cost this wiki had not counted: malformed tokens from a parse-retry loop pollute prefix and KV allocations with discarded fragments, forcing **premature cache evictions for concurrent users**, a multi-tenant externality no standard observability stack attributes.

**Flash-dLLM turned a memory-bound stall into a 5-11x speedup with a fused KV kernel.** [Flash-dLLM](../inference-efficiency/2026-09-23-flash-dllm-io-aware-kv-cache.md) identifies GPU memory I/O, not arithmetic, as the dominant cost once KV caching and parallel decoding are both enabled in a diffusion language model, then fuses the cache update and the attention consumption into one launch so intermediate state never round-trips through HBM. **5.1x on GSM8K and 11.0x on HumanEval over the prior strongest baseline.** The 2x gap between the two benchmarks is itself evidence for the diagnosis: the longer the sequence, the more bytes move per useful FLOP.

**The practitioner version of the same argument was the day's most-shared kernel post.** @TheAhmadOsman: you run kernels, not models; the model is a graph and the inference engine is a scheduler, but the work happens in MatMul, attention, RMSNorm, KV-cache, quantized-linear, sampling and fusion kernels. **Same model, same GPU, same VRAM, wildly different performance, because one stack uses fused kernels that understand the hardware and the other does not.** The accompanying diagram framed it as 47 tiny launches playing hot potato with tensors versus one fused launch. Unsourced and rhetorical, but it is the correct summary of both results above, and it is the reason "this model is slow" is usually a statement about a serving stack rather than about a model.

**The thing to carry forward.** Both results share a methodological lesson worth more than either number: **when two independently validated optimizations are stacked, measure the memory traffic of the combination before believing the multiplied speedup.** Cache reuse and parallel verification each look free in isolation and contend for the same bus together.

## 2026-09-30: the exp unit is attacked directly, and kernel generation gets a curriculum

- **[Rowmax-H15 (09-30)](2026-09-30-rowmax-softmax-approximation-blackwell.md):** on B200, tensor cores outrun the exponential unit by more than 100x, so softmax's `exp()` shows up in FlashAttention-4. Across ten frozen models (0.5B to 72B), precision near each row's maximum matters and uniform weighting is damaging. A power-of-two weight grid anchored at the row max makes FP8 attention forward 12.4% (causal 8K) to 25.8% (non-causal) faster, cuts board energy 8.4% at causal 16K, at +0.09% to 0.49% perplexity. Third clean instance of this page's law: remove one bottleneck and the next is whatever stayed on the general-purpose path.
- **[KernelZero, arXiv 2609.33074](https://arxiv.org/abs/2609.33074):** a proposer model writes Torch modules aimed at the coder model's current weaknesses, and correctness-aware GRPO optimizes speed only once correctness is reliable. KernelZero-7B: KernelBench L1/L2 CUDA pass@1 75.8%/69.6%, Triton 77.2%/72.5%, claimed above Claude-4.5-Sonnet on CUDA.
- **[Nereus, arXiv 2609.34645](https://arxiv.org/abs/2609.34645):** re-plans TP/PP layouts mid-run for RL post-training; 27.7% lower step latency, six transitions cost 0.079% of a 1,024-GPU run, 2.14-7.27x over OpenRLHF on 8B PPO.

---

## 2026-10-02: Triton-level kernels pass FA4 on jagged shapes; models write production kernels

- **[Jagged Flash Attention in TLX (10-02)](2026-10-02-jagged-flash-attention-tlx-blackwell.md).** Meta's GEM attention kernel in TLX (Triton Low-level Extensions) is about 3.2K lines vs roughly 10K for FA4's CuteDSL, and beats FA4 by about 13% forward and 50% backward on GEM's variable-length batches on B200.
- **GPT-6 Astra Ultrafast** runs up to 8x faster than Astra Standard on Blackwell; OpenAI says its own models optimized the inference kernels. First explicit vendor statement that model-written kernels serve a paid frontier product.
- **TorchTPU**: Google and Meta run upstream vLLM and SGLang on a PyTorch-native TPU backend, keeping schedulers, batching and KV layout logic shared with GPU (PyTorch Conference talk, 10-20/21).
- **CoreWeave RL Rollouts** with NVIDIA Dynamo's ModelExpress: 15x faster weight reloads to inference workers between RL steps, attacking the idle-GPU gap in RL post-training.

---

## 2026-10-03: one autotuned GEMM source beats the vendor libraries in vLLM

- **[Helion in vLLM (10-03)](2026-10-03-helion-vllm-linear-backend.md).** One Helion GEMM expresses standard, Split-K and Swap-AB variants; an ahead-of-time autotuner picks the variant and config per shape; hybrid dispatch keeps library kernels where they still win. On Hopper it beats vLLM's default CUTLASS and DeepGEMM backends across evaluated models, 10%+ throughput on some workloads. Third DSL-plus-search result in two days after JFA in TLX and TorchTPU (10-02).
- **FlyDSL (AMD):** an MLIR-native Python kernel DSL integrated as a TorchInductor GEMM backend, compared against Triton on Instinct GPUs (PyTorch Conference, 10-20/21).
- **Cerebras pitch, for the record:** Andrew Feldman frames wafer-scale speed as a decode-bandwidth argument (weights in on-chip SRAM); Sam Altman calls Cerebras "a close partner" amid speculation about the relationship.


---

## 2026-10-05: learned kernel selection with hardware features

- [Hardware-aware CUTLASS selection (10-05)](2026-10-05-hardware-aware-cutlass-kernel-selection.md), Kurate cs.LG. Adds static estimates of each candidate's hardware behavior to config features; 4.9M-kernel dataset; learning-to-rank cuts selection regret up to 40% vs structural features and 64.2% vs NVIDIA's GEMM heuristics, with data-efficient transfer across precision and epilogue fusion. Third selection-cost result after Helion's AOT autotuner (10-03) and TLX JFA (10-02): the field is converging on "choosing among equivalent kernels" as the expensive step.
- DeepGEMM resurfaced on the feed (JIT-compiled FP8 GEMM for Hopper and Blackwell, MoE grouped GEMM, up to 1350+ FP8 TFLOPS claimed); not new, but still the practitioner reference point.
- Stanford MS&E 319 "Efficient Generative Language Models" (Autumn 2026) posted its first lecture notes: MoE, sparse attention, quantization, speculative decoding.

## 2026-10-07: Triton beats hand-CUDA in production rec-sys, and RL gets its own kernels

- [FBTriton TBE, RL-Kernel, Coco (10-07)](2026-10-07-fbtriton-tbe-rl-kernel-coco.md). Meta's FBTriton Table-Batched Embedding kernels beat legacy CUDA (1.28x forward, 2x backward). RL-Kernel (FlashInfer-based; sampling, prefix-shared attention, TMA kernels) targets bitwise train-inference consistency for GRPO/PPO, claiming up to 163x on hot ops. Google's Coco grounds TPU co-design agents in SQL over simulator sweeps.
- OpenAI's math drop claims a matrix-multiplication exponent of ~2.25 (from AlphaEvolve's ~2.3712); a galactic bound, no practical GEMM impact.


## 2026-10-09: hardware counters in the agent loop

KernelAgent (Meta, PyTorchCon talk): a multi-agent harness that feeds GPU performance counters into Triton kernel optimization; 1.56x over default torch.compile and 2.02x over its earlier versions across all 100 KernelBench L1 tasks ([shorts](../inference-efficiency/2026-10-09-efficiency-shorts.md)). STEPQuant shipped custom SGLang kernels for quantized recurrent states ([page](../inference-efficiency/2026-10-09-stepquant-recurrent-state-quantization.md)).


## 2026-10-13: SSM decode kernels, low-bit MLA attention, kernel-skill transfer

[ReplaySSM (10-13)](../inference-efficiency/2026-10-13-replayssm-cache-inputs-not-state.md): SSM decode is HBM-bound; caching inputs and writing state once per window gives 1.46-1.80x kernel speedups at batch 256 on B300; in TensorRT-LLM, vLLM, FlashInfer. [QuantMLA (10-13)](../inference-efficiency/2026-10-13-quantmla-low-bit-mla-kv-cache.md) ships a native low-bit MLA kernel that dequantizes inside attention. MetaKernelBench ([shorts](../inference-efficiency/2026-10-13-efficiency-shorts.md)): agent-distilled kernel skills transfer between CuTe DSL and TIRx with -19% to +29% lift and regressions on 16-45% of problems. [SLA (10-13)](../agentic-systems/2026-10-13-stateless-agents-self-compaction-and-idea-basins.md) reached the best kernel baseline with 84% fewer tokens.


## 2026-10-14: fill the Hopper tile at decode, pin kernels for bit-exactness

[Fused MoE on Hopper and batch invariance (10-14)](2026-10-14-fused-moe-hopper-and-batch-invariance.md). AWS: WGMMA fixes operand A's rows at 64, so MoE decode (M<64) starves tensor cores; Swap-AB computes Bᵀ·Aᵀ so the expert dimension fills the tile. Routing FP8 MoE to Triton over FlashInfer+CUTLASS gave +10% on H200; removing Triton integer specialization stopped JIT recompiles inflating TTFT. vLLM PR #60074: pinned Inductor configs give 48/48 bit-identical decodes across processes (0/48 default). FLAT: linear attention, Mamba-2, GLA training kernels on TPU at ~90% of HBM peak. Third data point for Triton winning on skinny, irregular shapes (after 10-05, 10-07).

## 2026-10-17: mask-aware, distributed attention on Hopper

[FlashMask-3](../inference-efficiency/2026-10-17-flashmask-3.md): FlashAttention-3-based Hopper kernel with three-role warp specialization, zero-communication per-rank mask localization, sparsity-aware load balancing and mask-driven communication pruning. +45-141% TFLOPs over FlashMask, +34-71% over FlexAttention on H100; 1.80-3.71x over Megatron-Core ring CP; +7.3-11.0% end-to-end on a 118B-A14B MoE at 128K on 128 H100s. Also today: PyTorch's Zephon makes TorchTitan data loading bit-identical across GPU counts (8 to 64), removing GPU count as a hidden variable in agent-run ablations.

## 2026-10-19: agentic porting inside a hyperscaler

[Meta on AMD MI350X](2026-10-19-meta-amd-mi350x-codesign.md) (arXiv 2610.22230) reports agentic CUDA-to-ROCm workflows as a routine production tool, extended to microarchitecture-aware kernels and custom shims, alongside an analytical model that picks kernels with zero warm-up. Combined with model co-design it gives up to 1.5x over a direct port. Unlike MaxKernel (09-07) or AccelOpt (04-20), the agents are not the headline result, which makes it the first report in this thread from a team with no incentive to sell agentic kernel work.

## 2026-10-20: tile DSLs, compiler knobs, agentic tuning

[Kernel shorts](2026-10-20-kernel-shorts-mamba2-cutile-compileiq-trainium.md). Jane Street + NVIDIA write Mamba-2's forward pass in cuTile as three kernels (log-space cumsum, Tensor Core state jump, fused masked output in registers). CompileIQ exposes ptxas register/scheduling choices to Helion's autotuner as a joint search space. AWS ports Deepgram Nova-3 to Trainium2 with TorchNeuron + NKI kernels + an agentic tuning toolkit: 11-70% more audio per dollar. Agent-assisted kernel work now appears in AMD (Meta, 10-19) and AWS vendor tooling.


## 2026-10-22: the kernel layer goes portable

- **[DeepInfer + SemiAnalysis on Ascend](2026-10-22-deepinfer-and-huawei-deepseek-symbiosis.md):** DeepSeek's kernel stack (FlashMLA, DeepGEMM, DeepEP, TileKernels, DeepSelect) targets both SM100 and Ascend 950 via TileLang; stock Ascend matmul at 99.7% of ceiling on compute-bound BF16 GEMMs, 41.5% vs H100's 46.8% below the ridge; fused MC² compute+communication kernels.
- **TorchTPU** (native PyTorch on TPU; TorchTitan Qwen3-8B at 51-52% MFU, Pallas megakernel for Kimi K3's full decode step at 700+ tok/s/user), **FlyDSL** on AMD MI350 (up to 1.68x GEMM, 3.01x end-to-end vLLM), AWS Laplace 3B linear-attention kernels rewritten in native PyTorch for Trainium2.
- **[EdgeKernelBench / LEKA](2026-10-22-edgekernelbench-leka.md):** best single-shot model 64.5% correct but 25.5% faster; a layered-IR agent reaches 43.5% Fast@1.0.
- **Megakernel thread (X):** "FlashAttention was a megakernel" (Dylan Patel); claims of trillion-parameter pretraining in a single megakernel. Isoquant's Inference Engineering Benchmark: Gemini 4 Argon 4.38x mean speedup across 9 GPU tasks.

## 2026-10-23: decode-era collectives and backends

- **RoCEnante** ([DGX Spark summary](2026-10-23-dgx-spark-eight-node-rocenante-switchyard.md)): one-shot all-to-all plus local reduction in a single kernel beats ring all-reduce for small-message tensor-parallel decode (4.43x vs 3.05x decode scaling at eight nodes); merged into FlashInfer, falls back to NCCL.
- **[TorchNeuron](2026-10-23-torchneuron-trainium-backend.md):** adaptive eager mode overlaps subgraph compilation with execution; shared compilation cuts time to first step ~1/3; tested on 841 agent-selected representative models. Third PyTorch backend in a week after TorchTPU and FlyDSL.
- **SSA kernels:** stratified sparse attention reports 2.96x decode over FlashInfer at 1M ([summary](../inference-efficiency/2026-10-23-stratified-sparse-attention.md)).

## 2026-10-24: profilers and compiler-route search

- **[Trainium3 for research training (SemiAnalysis)](2026-10-24-semianalysis-trainium3-training.md):** Neuron Explorer shows per-engine timelines with dependency highlighting, which Nsight Compute lacks inside a kernel (closest GPU analog: QuACK's in-kernel tracer). First-step compile 184.6-255.7 s for Qwen3-32B, 27 min for gpt-oss; FlexAttention 89/96 pass; MoE dispatch not yet on TokenSwitch.
- **TensorRT 11.1 Global Performance Tuner:** 200+ compiler knobs exposed as build routes, accuracy as a filter and speed as the ranking; 1.14-1.63x over the default route ([compression shorts](../inference-efficiency/2026-10-24-compression-shorts-ttr-t2quant-diffusion-cost.md)).


## 2026-10-26: half of a 3090's BF16 rate was a firmware setting

[gpu-unlock](2026-10-26-gpu-unlock-and-rising-gpu-rents.md): a pre-driver kernel module writes Ampere GeForce speed-selector registers, doubling FP16/BF16-into-FP32 tensor issue rate (3090 Ti BF16 GEMM 87.5 to 157.4 TFLOPS). Prefill +14-36%; decode and INT8 unchanged because they are bandwidth- or format-bound. Roofline reminder: unlocking FLOPs does not move memory-bound decode.


## Update 2026-10-29

Meta Andromeda ([summary](2026-10-29-meta-andromeda-fused-retrieval-kernel.md)) fuses model and system work for ads retrieval into one kernel that never writes intermediates to HBM: 10B+ ads/s per GH200, 1B+ ads/s end to end. PyTorch 2.15 makes the rewritten NCCL backend default, adds NIXL one-sided transports, faster NVFP4 decode on Blackwell via fewer, better-overlapped NVGEMM launches, and a 1.32-1.34x MoE decode fast path on Apple Silicon. Dimitris Papailiopoulos reports Opus 5.5 beats GPT-6 Astra at custom kernels.

## Update 2026-10-31

AB-Attention ([summary](../inference-efficiency/2026-10-31-ab-attention-block-sparse-video.md)): block-sparse attention for video DiTs that samples KV blocks by estimated importance and reweights by inverse inclusion probability (an unbiased estimate of dense attention, not a truncation), with a kernel that packs sub-tile blocks into full tensor-core tiles. Skips 89-92% of attention, +4.4 dB PSNR over the best baseline, 2.23x end to end on Wan2.1 / HunyuanVideo.

## Update 2026-11-01

Batch invariance gets a price tag ([efficiency shorts](../inference-efficiency/2026-11-01-efficiency-shorts.md)): kernels choose reduction splits by batch size, so concurrent traffic changes logits; fixed-order flags now exist in vLLM (beta), SGLang (25-45% slower) and DeepInfer. Follows the 10-14 bit-exact vLLM work.

## Update 2026-11-02

Tile order as a cache policy ([summary](2026-11-02-moe-column-major-kernels-and-gpu-notebook.md)). PyTorch's column-major scheduling for vLLM's fused Triton MoE GEMM keeps the expert-weight column in L2 across neighbouring output tiles: L2 hit rate 2.54x, DRAM loads ~50% lower, up to 4x (A100) and 4.4x (H100). A 2024 post that trended again because a practitioner jumped 95 leaderboard places with it; paired with a free 56-chapter GPU-architecture notebook. Decode-time MoE is a data-movement problem.


## Update 2026-11-04

Low-bit attention reaches *training* on Blackwell ([FLAMIA](2026-11-04-flamia-microscaling-attention-blackwell.md), 2611.03344). MXFP8 and NVFP4/FP8 attention kernels that quantize each token block once and reuse it for both matrix orientations. Scales are scoped so they cannot leak future tokens through a shared exponent, forward and backward numerics match, and packed documents run without repacking. 1.10-1.40x (B200) and 1.06-1.42x (B300) on the full fwd+bwd call, quantization included. Correctness tax of fusion, measured: Google's XLA:TPU verification ([summary](2026-11-04-xla-tpu-compiler-correctness-agent-swarms.md), 2611.00624) fuzzes synthetic and production graphs, bisects to one op inside a fused kernel, and lets agent swarms patch silent miscompilations. 142+ fixed, 103 under review, with reviewer load as the bottleneck.


## Update 2026-11-05: agents tune the kernels in production

Together Compiler (persistent hot-reload engine, 9 s vs 467 s per candidate, real-traffic measurement, cost-model parallelism) reports up to 2.6x TPS across Kimi K3, GLM 5.3, MiniMax M3.1-Flash and DeepSeek v4.1-Flash and 1.7x over hand-built megakernels; Together says megakernel fusion is the wrong target for polymorphic traffic ([summary](../inference-efficiency/2026-11-05-agents-optimize-inference-together-compiler-specpilot.md)). CUDA 13.5 (Vera Rubin GA) adds Tile multi-GPU pointers, Tile-to-SIMT library calls, MPS v3 SM lending and CCCL batched Top-K in FlashInfer ([summary](2026-11-05-cuda-13-5-rubin-and-midterm-compute-shock.md)). Third straight week of agents writing production systems code (after XLA:TPU swarms on 11-04).


## Update 2026-11-06: direction beats equipment, and megakernels spread

[KernelSeek](2026-11-06-kernelseek-question-driven-kernel-optimization.md) (2611.03517): a minimal harness plus questions reached 1.13x FlashAttention-3 where a tool-rich agent stalled at 0.50x, then wrote dependency-free kernels at 1.16x FA3 and 1.46x FA4. Inkling's launch tables put kernel skill on model cards: PMPP-Hard GPT-6 Astra 63/69, Kimi K3.1 Pro 60.5, Opus 5.5 60. [SemiAnalysis AgentX](2026-11-06-tpu-ironwood-agentx-semianalysis.md): megakernels now run on TPU, AMD (MonoKernel: 2,459 launches to 210, 2.31x at batch 1) and NVIDIA, in tension with Together's 11-05 claim that maximal fusion is the wrong goal for shifting traffic.


## Update 2026-11-09

[CHARM+](2026-11-09-charm-plus-cross-hardware-ring-attention.md): leveled ring attention with a decoupled cross-node stream, 2.8x/2.9x vs Ring Attention on dual-node NVLink. [NVIDIA Reshard](2026-11-09-nvidia-reshard-rl-weight-refit.md): NCCL M2N collective for RL refit, 2.7-5.7x.

## Update 2026-11-10: agent teams beat FlashInfer; FlashAttention for relative-position bias

[Evolving Agent Teams and relative-position kernels](2026-11-10-evolving-agent-teams-and-relative-position-kernels.md). A supervisor that restructures a team of coding agents at each plateau, with a persistent lessons file system, wrote an MLA paged-decode kernel at 1.2x production FlashInfer (36 of 47 FlashInfer-Bench workloads), plus KDA prefill at 3.01x over vLLM on MI350X and 3.44x over FlashKDA on B200. Claude Code alone stalled at 0.51x. This confirms the 11-05 agent-written FlashAttention result (1.16x FA3, 1.46x FA4): two agent-beats-expert attention kernels in a week. A separate Triton kernel folds additive relative-position terms into tiled attention (1.8-6.4x forward, 2.0-21x backward, up to 128x less memory at 8K). Tension: practitioners report Anthropic models refusing kernel-optimization tasks, and Anthropic says it curbed Fable 5.2's self-acceleration abilities. Tooling: Meta's vendor-neutral LLDB accelerator plugins debug CPU and GPU as separate processes in one session.


## Update 2026-11-11: orchestration becomes the programming model

Meta's [TLX](2026-11-11-tlx-and-tpu-v7-megakernel.md) adds explicit warp-group, buffer, barrier and cluster control to Triton (Meta's "MIMW" model) because Hopper/Blackwell performance depends on cooperating warp groups (TMA producers, tensor-core consumers, TMEM, paired CTAs). Triton kernel count at Meta grew 3.8x in 10 months vs 2.0x for CUDA. Same day: RadixArk ran all 62 layers of an 816B MoE decode step as one Pallas megakernel on a TPU v7 host (433 tok/s/user to 25.9K tok/s/chip on AgentX 1M), and NVIDIA's cuTile Mamba-2 kernels show tile-level Python reaching Tensor Cores. This explains the 11-10 Evolving Agent Teams finding that single agents retreat from WGMMA: the hard search space is cross-warp-group cooperation. Counter-signal on access: Anthropic's Fable 5.2 launch lists "accelerator kernel optimization" among skills limited during training.

## Update 2026-11-12: a production port in three days, and the bugs live around the kernel

[Mythos AMD port and kernel-library failures](2026-11-12-mythos-amd-port-and-kernel-library-failures.md). Anthropic's roadshow says Mythos got Claude running on AMD GPUs in three days, porting or writing almost 100% of kernels with little human help; Claude now runs on Trainium, TPU, NVIDIA and AMD. No parity numbers were given. A Microsoft/Tsinghua study of 300 issues across seven kernel libraries (2611.09280) finds 60.33% of failures in compilers, builds and runtime environments and 25.33% in version incompatibility alone. AWS published in-loop silent-data-corruption checks (ring replay, weight fingerprints). Kernel authorship is commoditizing; the remaining cost is environment and verification.


## Update 2026-11-13: tuning and porting costs fall

Helion compile-time heuristics classify kernels (matmul/reduction/pointwise) from IR and pick configs in tens of ms: 1.18x over FLA's handwritten Triton, 1.27x over vLLM CUDA reductions on H100, no autotuning. Agents built SGLang's IBM Spyre plugin (1,500 lines) in under a week at 3.6x reference throughput; AWS SGLang-Neuron runs on Trainium with NKI kernels. SemiAnalysis warns Chinese labs' Blackwell kernel libraries (DeepEP, DeepGEMM, MiniMax MSA, FlashKDA) may stop being open-sourced after Huang's exit. See [Nvidia without Jensen](2026-11-13-nvidia-without-jensen.md).

## Update 2026-11-14: exact FP64 from integer tensor cores

[cuBLAS Ozaki-II and 2M](2026-11-14-cublas-ozaki-ii-and-glm53-two-stations.md) (CUDA 13.4.2): DGEMM 5.5x faster than native FP64 on Vera Rubin NVL72, 3.9x on GB200; ZGEMM 5x via 2M (four real GEMMs to two); Rubin TI16 and tcgen05.mma accelerate both. Inkling's 4-bit training ([summary](../inference-efficiency/2026-11-14-end-to-end-4bit-training-inkling.md)) shows the other bottleneck: once GEMMs are 4-bit, NVLink bytes (~16,000 FLOPs per byte received on GB300 NVL72) limit MoE expert parallelism, so communication must be quantized too.

## 2026-11-17 update: the search is the product, and bits must match

- Together's [road to Together Compiler](../inference-efficiency/2026-11-17-efficiency-shorts-compiler-mobile-format.md): CUDA Graphs + PDL over default Inductor kernels recover 98% of megakernel speed on Llama 1B; Inductor's benchmark harness misjudges kernels by 39-58% because it clears L2; agent-searched multi-kernels beat megakernels by 28% on B200 (2,118 vs 1,649 TPS).
- Google's [Zero-TIM](../inference-efficiency/2026-11-17-zero-tim-bitwise-rl-tpu.md): batch-invariant Pallas kernels with fixed accumulation order, plus explicit cross-shard reduction order, make sampler and trainer logprobs bitwise identical on 64 TPU v5p. Fourth numerics-determinism item in a week (Sable 11-12, FloatLib 11-15, OPD mismatch budget 11-11).

## Update 2026-11-18: agents take a kernel leaderboard from zero; NVIDIA publishes indexer rules

- [CompoundingKernel (Amazon, 2611.19230)](2026-11-18-compoundingkernel-agent-kernel-search.md): 1,000+ agents, no reference kernels, #1 on SOL-ExecBench L1/L2/Quantization on B200, 4.40x over reference on 209 problems. The LLM controller beat UCB tree search on 35 of 38 by making 2.4x more correct attempts; evaluation rate, not agent count, limits scale.
- [NVIDIA sparse-attention co-design](../inference-efficiency/2026-11-18-nvidia-sparse-attention-indexer-codesign.md): indexer intensity scales with G = QH/KH and D+1, not context; KH = 1 with cross-head reduction; fused Top-k with previous-step guess is 2.1-2.4x faster.
- [BitDecoding-FP4](../inference-efficiency/2026-11-18-bitdecoding-fp4-kv-cache.md) restates the "softmax becomes the critical path" law for FP4 KV and fixes it with a transposed softmax.


## Update 2026-11-19: kernel search priced in tokens; agents move into physical design

- [AscendGYM (SLAI, 2611.17621)](2026-11-19-ascendgym-and-xing4-ascend-stack.md): 48 Ascend kernels on shapes from real jobs; scores harnesses by Speedup-Token Score (speedup per token spent). The cost-normalized metric this page has been asking for since CompoundingKernel (11-18) showed the search budget binds first.
- [Models designing silicon](2026-11-19-models-designing-and-tuning-silicon.md): OpenAI x AMD up to 14% PPA on GPU IP (in a production design) and Jalapeño gains on real silicon; Exa 1.5x on Inferentia2 via a custom weight-stationary fused SwiGLU NKI kernel that removed HBM spill; NVIDIA Daviator batched k-point eigensolver + FP32/FP64 islands (22x vs CPU). Counterweight: OpenAI's own data says agents succeed only 25% of the time on inference/serving code.

## Update 2026-11-25: agents clear the old instruction sets and stall on the new one
- [KernelShift](2026-11-25-kernelshift-and-tritify.md) (2611.29590) is the first kernel benchmark built around **hardware evolution** rather than one fixed target. 99 kernels harvested from live repositories (ncnn, llama.cpp, Arm SIMD Loops, KleidiAI), including workloads traced from real model executions, with on-hardware feedback, evaluated across progressively newer Arm extensions: Neon, SVE, SVE2, SME2.
- Results split cleanly. On established extensions agents beat compiler auto-vectorization everywhere (2.4-19.8x) and beat ncnn's own Neon kernels by up to 2.74x, but still lose to Arm's hand-tuned KleidiAI (0.70x). End to end they deliver **1.3-1.6x prefill speedup over llama.cpp's fast path** on two LLMs. They **do not reliably adapt to SME2's matrix tiles**, which require an unfamiliar programming model.
- That is the sharpest statement yet of the limit this page has been circling since the 11-18 update (agents took a kernel leaderboard from zero): agents are strong at recombining known idioms and weak exactly where a new architecture's value is, which is the first months after it ships. For Blackwell-class and SME2-class features, hand-tuned vendor libraries keep their edge for now.
- [tritify](2026-11-25-kernelshift-and-tritify.md) (2611.13730) pushes the 11-17 "bits must match" note to its conclusion: the entire runtime forward pass in exact integer arithmetic, float confined to offline quantization and the reference. Bit-identical across CPU ISAs and across CPU/GPU, carried by a SHA-256 of the output, with no fidelity cliff through 16 layers of OLMoE-1B-7B or a 106B MoE. GLM-4.5-Air (427GB of integer codes) produced its answer split across three machines, none able to hold the codes, bit-identically to a single host. No per-device speed-up is claimed. The consequence is **verifiable distributed inference**, a technical route to the provider attestation the 11-23 inference-supply-chain update called for; defending against a dishonest server is still future work.

## Update 2026-11-26: on workstation Blackwell the bottleneck flips, and registers are the budget
- [NVFP4 attention via register recycling](2026-11-26-nvfp4-attention-register-recycling.md) (NVIDIA blog, merged into FlashInfer). On RTX PRO 6000 Blackwell (SM120) BF16 attention is **matmul-bound**, the opposite of B200 where softmax is the bound (FlashAttention-4's target). SageAttention3 already runs QK and PV in NVFP4; the remaining stall is consumer warps doing softmax and P re-quantization with the Tensor Cores idle, and a FA3-style second score buffer does not fit (registers 95.3% full).
- Fix: hold the N128 score tile as two N64 register slots and reuse each slot for the next tile's QK as soon as its half is packed to FP4. Up to **1.64x kernel latency**, up to **15.34% end-to-end** in Reactor's world-model serving.
- Pairs with KernelShift (11-25): agents fail on new tile programming models, and this is exactly a hand-written tile-and-register schedule for a new part.

## Update 2026-12-04: megakernels and launch overhead
- Hedra Megakernels run DeepSeek-V4.1-Flash at ~1,250-1,340 tok/s single-request on AMD, about 2x the best of 53 OpenRouter routes (vendor). A from-scratch engine hit 98% of vLLM on an RTX 3060, with CUDA Graphs fixing the point where CPU launch time exceeded GPU compute. CUDA 13.5 previews Tile/SIMT interop, letting tile kernels call cuFFTDx/NVSHMEM/Warp without global-memory round trips. See [serving shorts](../inference-efficiency/2026-12-04-serving-shorts-megakernels-pd-split-xsp.md).

## Update 2026-12-05: verification arrives, and utilization gets a fleet number
- [TensorLean](../inference-efficiency/2026-12-05-tensorlean-gpu-kernel-verification.md): formal PTX verification of FlashAttention-2/3/4, DeepGEMM and Liger kernels, 1,180 of 2,078 instances proved, 66 unique new bugs. First correctness-proof result on this page; open question is whether it can gate agent-written kernels in CI.
- [NIM tuning and TFU](../inference-efficiency/2026-12-05-nim-agentic-tuning-and-tensor-flop-utilization.md): CUDA graph capture size and kernel selection are tuned by an agent; fleet LLM training averages 17.2% Tensor Flop Utilization.

## Update 2026-12-08

[Agents writing kernels](2026-12-08-agents-writing-kernels.md): KACoBench (203 cases, algorithm plus kernel co-optimization) and a Trainium study where curated verified examples cut output tokens about 2.9x.


## Update 2026-12-10

Armil: agent-optimized serving stack, 10.17x throughput across 11 versions, only safe with an independent operator verifier ([summary](../inference-efficiency/2026-12-10-armil-verifiable-self-improvement.md)). NCCL 2.32 adds startup and runtime diagnostics.


## Update 2026-12-11

[MintZero](../inference-efficiency/2026-12-11-mintzero-multilora.md): collective-free multi-LoRA training, up to 5.58x over FSDP2.

**2026-12-13 update:** an NVIDIA audit found 5.9% of AI-written kernels that passed tests had memory or thread-safety bugs; per-round safety checks cut unsafe output 17 to 2 of 157 at a 14% speed cost ([summary](../inference-efficiency/2026-12-13-cuda-kernel-safety-audit.md)).

## 2026-12-20: KernelRank across three accelerators

[KernelRank](2026-12-20-kernelrank.md): language-model operators save 66.6% / 59.8% / 34.9% latency (GPU / Zhenwu / Ascend) over eager; first 20 candidates give about 90% of GPU gains. Tempers the portability of the 12-19 OpenAI-Etched result.

## Update 2026-12-22

OpenAI's [GPT-Ada via Voyager](2026-12-21-gpt-ada-voyager-kernels-chips.md) reports agent teams rewriting GPU kernels for Kimi K3.1-Pro on GB300 NVL72 and MI355X, with SemiAnalysis-validated benchmarks suggesting a $100M hardware bill could fall to as little as $28M for the same traffic. Self-reported and gated. The verification half is still open: CuVerFlo (arXiv 2612.29125) generates Rust CUDA kernels with Verus proofs and anti-cheating checks and solves 30 of 30 tasks in a small suite.

## Update 2026-12-24

[RSI-Kernel](2026-12-23-rsi-kernel.md) adds an outer loop that turns optimization traces into reusable search rules: 1.41 to 1.51x on a full-model core, 6x cheaper plateau escape, after a 16M-token learning cost. One unnamed accelerator. Prime Intellect also says agents wrote most kernels for [INTELLECT-5-mini](../agentic-systems/2026-12-23-intellect-4-harness-cotraining.md).


## Update 2026-12-30

[C2A-Kernel-Bench](2026-12-30-c2a-kernel-bench-cuda-to-ascend.md): agents port CUDA kernels to Huawei Ascend. Best agents pass 91 to 97% of 115 tasks and then gain 2.41 to 4.05x over their first version. Correct untuned ports reach only 4.8% of H100 speed. Separately, AsmEvo ([paper](https://arxiv.org/abs/2608.20711), from August, recirculating this week) rewrites compiled AMD binaries: 1.35x geometric mean on KernelBench, 3.88x best single case.
