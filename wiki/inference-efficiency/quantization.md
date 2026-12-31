# Quantization

## Addendum, 2026-12-19: 4-bit reasoning models think longer

A Huawei paper (secondhand, via X) reports 4-bit Qwen3.6-27B writing 40% more tokens on GPQA because the stop-thinking token gets buried; forcing it at a budget cut output 23.6%. Measure tokens per answer, not only tokens per second.

*Concept page. Created 2026-09-11, prompted by a lint gap: this wiki carries twelve dated quantization summary pages and had no page synthesizing them, and by [Why Does Post-Training Quantization Work? (09-11)](2026-09-11-why-post-training-quantization-works.md), the first entry that explains the mechanism rather than exploiting it.*

Quantization is storing and computing a model's numbers at reduced precision: 16-bit weights become 8-bit, 4-bit, sometimes 2-bit or ternary. The saving is not primarily arithmetic. It is **bytes moved**, which is why quantization is the dominant lever on this wiki's cost pages: a decode step is overwhelmingly memory-bound, so halving the bit width roughly halves the time spent waiting on memory.

---

## 2026-12-16: low precision enters the RL training loop

Stochastic rounding at each weight sync (2612.18291) lets RL post-training run end to end in NVFP4 and MXFP8: Inkling 2 Mini matches 16-bit training on held-out agentic terminal tasks with 2.75x less rollout weight memory and about 2x faster decode, because round-to-nearest erases small RL updates at 4 bits. Tinker's KL0 (identical trainer and sampler numerics) is the companion fix for kernel mismatch. Red Hat shipped Qwen4-35B-A3B in MXFP4xFP8 (Hopper, about 44% smaller on disk) and NVFP4 (Blackwell) builds, near-lossless against BF16. See [the 12-16 summary](2026-12-16-kl0-low-precision-rl-and-rollout-engines.md).

## 2026-09-17: the error budget inside an attention kernel gets measured, and it was on the value side the whole time

**[VC-Attention (09-17)](2026-09-17-vc-attention-low-bit-value-smoothing.md)** (arxiv 2609.15810, MIT / Nunchux AI / CMU / Berkeley / Stanford, with Song Han) does the decomposition that two years of low-bit attention work skipped. Every prior method in this family (INT-FlashAttention, the SageAttention line, FlashAttention-3) attacks outliers in the **query and key** matrices with channel centering, scaling or Hadamard rotation. VC-Attention measures what is left afterwards and finds that on Wan2.2 the **value** term accounts for roughly **82% of the remaining output error**. The field optimized the smaller term.

**The reason it was missed is structural and it is the transferable idea on this page.** Query and key outliers live in a **small number of fixed channels shared across tokens**, which is exactly the shape a channel-wise transform fixes. Value outliers live in **individual tokens**, and the affected channels move between heads, between layers, and between denoising steps. No fixed transform catches a moving target, and in a block quantizer a single large token sets the scale for its whole hardware block and compresses every other token in it into a narrow range of representable values. **V-Smooth's answer is not a transform at all: reorder value tokens by cheap online clustering so that similar-magnitude tokens co-locate in a block, quantize only the residual after subtracting the block mean, and recover the mean from the row sum online softmax already maintains.** Training-free, no calibration data, no extra pass.

**The second half of the paper is a statement about quantized kernels in general and it should be read as one.** Once both matmuls run on low-bit Tensor Cores, the **high-precision FP32 exponential inside softmax becomes the longest pipeline stage** on datacenter GPUs. ExpCast-FP8 deletes it by mapping log-domain scores straight to E4M3 probability codes with one fused multiply-add. **Generalized: when you succeed at making the matrix multiplications cheap, the scalar transcendental you left in the middle becomes the critical path.** Measured across B200, B300, H200, RTX PRO 6000 and RTX 5090: **1.46-1.59x over BF16 FlashAttention-4 on datacenter parts, 2.3-3.6x on workstation parts**, 1.13-1.70x end to end.

**Against [Why Does Post-Training Quantization Work? (09-11)](2026-09-11-why-post-training-quantization-works.md) this produces a cleaner rule than either result alone.** That paper explained why quantized pretrained weights survive: the error a layer newly introduces tends to **oppose** the error it inherits, so the full-precision and quantized passes diverge slowly, and LM-head geometry preferentially preserves the scores of high-ranked tokens. That is error that cancels over depth. VC-Attention's error is created inside one fused kernel by a block-scale decision and has no residual stream to cancel in. **So: quantization error that flows through the residual stream gets attenuated by pretraining; quantization error created by a block quantizer's scale choice does not, and must be fixed where it is made.** [Directional decomposition (09-16)](2026-09-16-directional-decomposition-compression-error.md), which splits compression error into a component along the hidden state and a component across it and found the perpendicular part separates methods best, is the diagnostic that would test this: block-scale error should be overwhelmingly perpendicular, and nobody has checked.

**The open question this page should now carry.** Every KV-cache quantizer in the wiki assumes outliers are channel-structured, because that is the assumption inherited from weight quantization. If KV outliers are instead **token**-structured, as value outliers are in video DiTs, then reordering rather than transforming is the right fix, and no KV quantizer does it because reordering breaks positional layout. Nobody has published the decomposition for an autoregressive LLM. **The answer decides whether KV-cache quantization has a factor of two sitting unclaimed.**

---

## The mechanism: why it works at all

Until 2026-09-11 this page's prior entries all took the empirical fact for granted. [Why Does Post-Training Quantization Work? (09-11)](2026-09-11-why-post-training-quantization-works.md) (Tsinghua + Bosch, Kurate cs.LG #10, absent from HuggingFace) measures it and names two mechanisms.

1. **Counteracting residual interaction.** Decompose the error at a layer's output into the part inherited from its input and the part its own quantized weights just introduced. In a pretrained model those two components are **anti-correlated**: the fresh error systematically opposes the inherited one, they partly cancel, and the full-precision-versus-quantized gap grows slowly instead of compounding. A randomly initialized model with *comparable weight reconstruction error* does not have this and its hidden states diverge fast. So the robustness is **acquired during pretraining**, not a consequence of the perturbations being small.
2. **LM-head geometry.** Whatever hidden-state error survives is projected through the output head, and that projection preferentially preserves the scores of high-ranked tokens. The error lands in the long tail of the vocabulary, reordering tokens that were never going to be sampled.

The practical consequence, which no method on this page currently uses: **the error budget is not uniform**, so the regions where neither protection applies are the ones worth spending bits on.

---

## The organizing finding: uniform precision is the wrong default

Every result below is an answer to the same question, *along which axis is sensitivity non-uniform*, and the axes keep multiplying.

| Axis | Result | Claim |
|---|---|---|
| Inference phase | [Mix-Quant (05-21)](2026-05-21-mix-quant-phase-aware-quantization.md) | NVFP4 for prefill, BF16 for decode. Prefill is empirically robust; decode error compounds across a long autoregressive trajectory. Up to 3x prefill speedup. |
| Layer sensitivity | [MXSens (07-27)](2026-07-27-mxsens-mixed-precision-quantization.md) | Measure which parts degrade under low precision, spend the bit budget accordingly. |
| Geometric tile of the score matrix | [TileMix (08-25)](2026-08-25-tilemix-tile-centric-mixed-precision-attention.md) | Dispatch each tile group through an FP16 or INT8 path, both updating one shared online-softmax state. Recovers the INT8-KV-cache quality tax. |
| Semantically selected tokens | [HyQuant (09-11)](2026-09-11-hyquant-hybrid-precision-attention.md) | Keep persistently attended "vertical-line" tokens plus a local window in high precision, quantize the rest. One rule covers prefill and decode. |
| Block processing order | [ICBQ (08-12)](2026-08-12-icbq-interleaved-cross-block-quantization.md) | The *schedule* alone separates a usable sub-2-bit model from a broken one. A left-to-right sweep never revisits early error; interleaving block interfaces does. |
| Robot execution state | [VQVLA (08-03)](2026-08-03-vqvla-motion-aware-quantization.md) | Coarse approach motion tolerates aggressive quantization, fine contact-adjacent motion does not. Precision follows the trajectory, not the tensor statistics. |
| Normalization position | [MXAttention (08-01)](2026-08-01-mxattention-mxfp4-attention-quantization.md) | Quantize unnormalised exponentials **before** the softmax row sum, and a single distribution-independent optimum (Qmax = 7.25) removes the calibration set entirely. |

**The pattern statement.** Seven results, seven different non-uniformity axes, and no two of them compose in any published system. The field has converged on "precision should be allocated, not set" and has not yet asked whether the allocations are additive or whether they all cash the same redundancy budget. That is the highest-value open question on this page.

---

## KV cache quantization: the sub-thread with the most numbers

The cache is where quantization pays best because it grows with context and concurrency while the weights do not.

- [TurboQuant (04-22)](2026-04-22-turbo-quant-kv-cache-quantization.md): 6x memory reduction at 2.5 bits/channel, online with no offline calibration. Random rotation shapes the distribution, then per-coordinate optimal scalar quantizers plus a 1-bit QJL residual for unbiased inner products.
- [OScaR (05-21)](2026-05-21-oscar-extreme-kv-cache-quantization.md): identifies **Token Norm Imbalance** as the real failure at extreme bit widths, not channel outliers as the literature assumed. Canalized rotation re-aligns token-level outliers into channels, omni-token scaling absorbs the residual. Near-lossless INT2, 3.0x decode, 5.3x memory, 4.1x throughput against BF16 FlashDecoding-v2.
- [Ken Huang, Chapter 4 (09-10)](2026-09-10-extreme-quantization-blackwell-fp4-native-fp8.md): the production view. Blackwell NVFP4 and OCP MXFP4 on 5th-gen Tensor Cores, DeepSeek-V4's tile-wise FP8 GEMM with E4M3 forward and E5M2 backward reported lossless at 1.6T and 2.8T scale, and KIVI 2-bit streaming caches with a sliding-window residual buffer.
- [HyQuant (09-11)](2026-09-11-hyquant-hybrid-precision-attention.md) fuses KV dequantization into the attention computation, which is the detail that decides whether a compressed cache is actually faster: dequantizing into registers and *then* attending reintroduces the traffic the compression removed.

---

## Where quantization breaks

- **Recurrent and state-space layers.** [When Quantization Breaks Memory (09-07)](2026-09-07-quantization-breaks-recurrent-state.md): a quantized recurrent state is written down and read back as the next timestep's input, so the storage rule *changes the computation* rather than approximating it. Repeated small updates fall below the write threshold and are silently discarded while the network keeps proposing them. Holding a trained GRU fixed and switching to deterministic 4-bit state storage increased estimation error roughly 70x on one target and 300x on another. Error feedback and residual/direction memory recover accuracy with no retraining. **Read against the 09-11 mechanism paper this is not a coincidence:** counteracting residual interaction requires a residual highway that inherited and injected error can cancel across, and a multiplicatively-carried recurrent state has no such decomposition. The protection simply does not exist in that geometry.
- **After a repair step.** [Quantization-Aware Healing (08-26)](2026-08-26-quantization-aware-healing.md) found that distilling from a degraded recovered checkpoint caps the student, and fixed it by pointing the teacher back at the original pre-compression model. Under the mechanism account, a recovery fine-tune is exactly the thing that could disturb the anti-correlation, which predicts healing procedures should be scored on whether they *restore* it, not only on downstream accuracy. Nobody measures that.
- **Stacked with depth pruning, untested.** [X-AuT (09-11)](2026-09-11-x-aut-audio-encoder-compression.md) and [WRP (09-10)](2026-09-10-wrp-forward-free-depth-pruning.md) both remove transformer depth. Removing layers removes cancellation opportunities, so a depth-pruned model should be *more* fragile to quantization at the same bit width. Falsifiable, cheap, unpublished.

---

## Open problems

1. **Are the seven non-uniformity axes additive or redundant?** Run HyQuant's token selection and TileMix's tile dispatch in one kernel. If the recovered accuracy is roughly the max rather than the sum, the field has been describing one redundancy from seven angles.
2. **Calibrate by anti-correlation.** GPTQ, AWQ and descendants select calibration data by activation statistics. If robustness comes from a residual anti-correlation that is weaker in some layers than others, the calibration budget belongs in the weak layers, and the 09-11 paper's instrumentation already measures which those are.
3. **When during pretraining does quantizability appear?** If the anti-correlation emerges at a particular token count or loss level, quantizability becomes a checkpoint property you can select for, which would be the first training-time lever on a serving-time cost.
4. **Activation and cache quantization have no mechanism account.** The 09-11 analysis is weight-only, and most of this page's practical results are not.

---

## Related Pages

- [KV Cache](kv-cache.md)
- [Model pruning and sparsity](model-pruning-sparsity.md)
- [Knowledge distillation](knowledge-distillation.md)
- [LLM Routing](../ai-routing/llm-routing.md) (precision routing is the lowest level of the same allocation problem)
- [Memory hierarchy for AI](../hardware/memory-hierarchy.md)

---

## 2026-09-12: an eighth non-uniformity axis, and it is not about bits

**[FastE (09-12)](2026-09-12-faste-readout-triggered-token-compression.md)** (arXiv 2609.08407, Zhejiang + Ant Group, Kurate cs.AI #12, absent from HuggingFace) is not a quantization paper, and it belongs on this page anyway, because it makes this page's organizing claim on a new axis. It measures **depth-dependent prefix redundancy** in final-readout LLM embedding models: removing prefix states is substantially damaging in shallow layers and nearly free at depth, because the prefix and the readout state co-propagate until the readout has absorbed what it needs. It then compresses, training-free, triggered by a fixed threshold on batch-mean **readout-prefix alignment**, retaining prefix states ranked by **the attention they receive from the readout position**. On NarrativeQA with Qwen3-Embedding-0.6B: **40.11% fewer decoder-backbone FLOPs at 99.53% of full-forward nDCG@10**, with the tradeoff exposed as one knob (maximum removal ratio) and no retraining.

**The axis is depth crossed with position, and none of the seven rows above carry it.** Mix-Quant splits by inference phase, MXSens by layer sensitivity, TileMix by geometric tile, HyQuant by semantically selected tokens, ICBQ by block processing order, VQVLA by robot execution state, MXAttention by normalization position. **FastE says the compressibility of a token's state is a function of how deep you are**, which is a different object from how sensitive a layer is to low precision. The generalization of this page's pattern statement follows directly: **it is not that precision should be allocated rather than set, it is that compute should be allocated rather than set**, and bit width is one instrument among several. The open question stands and gets larger: eight axes, no two composed in any published system, and nobody has asked whether they are additive or all cashing one redundancy budget.

**It also pairs with a non-quantization result from two days earlier in a way worth naming.** [WRP (09-10)](2026-09-10-wrp-forward-free-depth-pruning.md) removes whole transformer blocks by estimating inter-layer redundancy from checkpoint weights with no forward pass. WRP says the deep layers are redundant with each other; FastE says the deep layers stop needing the input. **Both are claims that the back half of an LLM does less independent work than its parameter count implies, arrived at independently and from opposite evidence.** The composition (prune with WRP, then re-measure FastE's depth-redundancy curve on the shortened stack) would settle whether they are additive, and it is cheap.

---

## 2026-09-16: compression error gets a direction, not just a magnitude

**[Disentangling Representation Evolution in Transformers through Directional Decomposition (09-16)](2026-09-16-directional-decomposition-compression-error.md) (arXiv 2609.15975) supplies a diagnostic this page has never had.** A transformer layer adds to the hidden state rather than replacing it, and that added update can be split into the component pointing **along** the current state (parallel, which rescales what is already there) and the component pointing **across** it (perpendicular, which rotates the representation toward something new). Applied to compression-induced update error, the finding is that **perpendicular error separates compression methods more clearly than parallel error does.**

**Why this matters here.** Every method on this page reports a scalar: a perplexity delta, a benchmark drop, a reconstruction error. Two methods with identical scalar error can be doing entirely different damage. One got the magnitude wrong; the other rotated the representation. **The second is the one that should fail on a held-out domain, and nothing currently distinguishes them before deployment.**

**It complements rather than duplicates [Why Does Post-Training Quantization Work? (09-11)](2026-09-11-why-post-training-quantization-works.md).** That paper answered why rounding weights after training costs so little, in terms of loss-landscape flatness. This one answers a different question: given that error is introduced, what *kind* is it. Flatness says how much room there is; direction says which way you moved inside it.

**It also offers an unused redundancy criterion for the pruning branch.** [WRP (09-10)](2026-09-10-wrp-forward-free-depth-pruning.md) removes layers judged redundant with each other, and [Sparser, Faster, Lighter Transformers (09-13)](2026-09-13-sparser-faster-lighter-transformers.md) removes structure more broadly. A layer whose update is overwhelmingly **parallel** is rescaling rather than computing, which is a different kind of removable than a layer duplicating its neighbour, and no pruning method here uses it.

**The cheap unrun experiment.** [Drift-Constrained Optimization (09-16)](../llms-foundation-models/2026-09-16-drift-constrained-optimization.md) selects which layers to **update** during fine-tuning and gets a qualitative reversal from a coarse layer-selective probe. WRP selects which layers to **delete**. **Whether the layers worth updating are the complement of the layers worth pruning is one profile, two uses, and nobody has checked.**

**Caveats to carry.** "Separates methods more clearly" is a separability claim, not a predictive one; whether perpendicular error *predicts* downstream degradation better than scalar error is the question a practitioner needs and it is unanswered. The training-time intervention (suppressing the full-aggregate parallel component) is from-scratch only, so it is unavailable to anyone compressing an existing checkpoint, which is nearly everyone.

## 2026-09-18: FP4 ships inside a frontier cache, and ternary weights reach 98.2% at a ninth of the size

**[DeepSeek-V4.1-Flash (09-18)](2026-09-18-deepseek-v41-flash-kv-cache-compression.md) (arXiv 2609.19969) puts FP4 KV caching in a shipped frontier model, composed with two other compression axes rather than used alone.** Its global KV cache is **890 bytes per token, roughly a quarter of DeepSeek-V4-Flash**, achieved by compressing three orthogonal dimensions simultaneously: values per entry (FP4, four bits), entries along the sequence (CSA2 token selection), and layers holding an independent cache (CSA2 cross-layer reuse). **This page's KV-quantization sub-thread has been the one with the most numbers and the least deployment evidence; four bits per value in production at a lab that publishes its serving economics is the strongest data point it has.**

**The caveat is the one that limits what can be carried forward: FP4 is presented as a design choice, not an ablation.** The paper gives one composite 4x figure and does not separate how much came from precision versus token sparsity versus cross-layer reuse. **So this confirms FP4 KV is viable at frontier scale and quality; it does not tell you what FP4 alone buys.** That matters because anyone retrofitting precision onto an existing model gets only the precision axis.

**The ternary result is the day's other compression number and it arrives from the open-weight side.** PrismML released **Bonsai 2 27B**, a ternary-weight compression of Qwen3.8 27B (weights constrained to -1, 0 and +1) that reports **98.2% of the FP16 parent's benchmark performance at 5.95 GB against roughly 54 GB**, about a ninth of the size, Apache 2.0, with 262k context, vision, tool use and agentic capability retained, running at **55 tokens per second with WebGPU on an M5 Max** and demonstrated driving a coding agent and computer-use on a single RTX 5090. The generational detail is the informative one: **against the first Bonsai 27B two months ago the size barely moved, but retention rose from about 95% to 98.2%**, with the base model swapped from Qwen3.6 to Qwen3.8. **The compression ratio is saturating and the quality retention is still improving**, which is the signature of a method whose remaining headroom is in the recipe rather than the bit budget.

**Vendor self-report, single benchmark suite, no independent reproduction, and "98.2% of benchmarks" is an average that can hide a bad tail.** The claim that math and code scores are "very close" to the parent is the one to verify first, since those are where quantization damage usually concentrates.

**Read against [the 09-16 entry](#2026-09-16-compression-error-gets-a-direction-not-just-a-magnitude), both of today's results point the same way.** That entry recorded compression error acquiring a direction rather than only a magnitude. FP4-inside-a-three-axis-scheme and ternary-at-98.2% are both cases where the naive expectation from bit count alone would predict much worse, and the gap between predicted and actual damage is exactly what a directional error model is for. **Neither of today's results reports error direction, so they enlarge the phenomenon the 09-16 entry named without advancing the explanation.**

**Hardware read-through.** [SemiAnalysis reported the same day](../hardware/2026-09-18-semianalysis-engram-dram-ssd-offloading.md) that NVIDIA despec'd Rubin Ultra from 1024 GB to roughly 200 GB of HBM per chip. **Every result on this page is an argument about how to spend a memory budget that just shrank five-fold on the flagship roadmap.** A 27B model that fits in 5.95 GB and a frontier cache at 890 bytes per token are the two ends of the same response.

---

## 2026-09-19: the bit budget gets a minimax objective, and the unit of non-uniformity becomes a sub-network

**[Colla-Q (09-19)](2026-09-19-colla-q-moe-quantization-minimax.md) (arXiv 2609.18131, Ajou University) is the eleventh result on this page supporting the organising finding that uniform precision is the wrong default, and the first where the thing being treated non-uniformly is a routed sub-network rather than a tensor.** Every prior axis catalogued here is a property of numbers in a matrix: per-layer, per-channel, per-tile ([TileMix, 08-25](2026-08-25-tilemix-tile-centric-mixed-precision-attention.md), FP16 or INT8 chosen per matrix tile), per-token, key-versus-value ([09-17](2026-09-17-vc-attention-low-bit-value-smoothing.md), which found the attention error budget sits on the value side), and direction-versus-magnitude ([09-16](2026-09-16-directional-decomposition-compression-error.md)). Colla-Q's axis is **which expert in a mixture-of-experts layer is currently worst**, and its argument requires treating the layer as an ensemble.

**The allocation rule inverts the default and the inversion is the contribution.** PMQ, MxMoE and QuantMoE-Bench all spend bits where the routing traffic is. Colla-Q spends them on the weakest expert, iteratively, on an ensemble argument: if expert errors are roughly uncorrelated and routing weights roughly uniform, minimising the **sum of squared** expert errors drives you to equal error across experts, because a sum of squares punishes outliers. Translated: a rarely-fired expert crushed by 2-bit quantization is a worse defect than a heavily-fired expert that is slightly degraded, because the cost is not paid at allocation time, it is paid the moment the neglected expert fires. **Mixtral 8x7B at 2.54 average bits: 68.5% across eight benchmarks, against PMQ 67.5%, MxMoE 65.1%, uniform GPTQ 42.9%.** At 1.57 bits the margin collapses to 54.5% against 53.6%, which is inside the noise band for an eight-benchmark average with no variance reported.

**The calibration-robustness result is the one to carry forward, because it attacks a failure mode this page has never named.** Routing frequency is a property of the calibration corpus, not of the model: calibrate on math and the numerically-specialised experts look important, then ship that allocation and it underperforms on general text. Colla-Q's activation-entropy metric needs no labels and holds **cosine similarity above 0.98 across C4, math, French and QA calibration sets, where PMQ's routing metric moves at 0.72 to 0.86.** **Every mixed-precision method on this page inherits a calibration set, and none of the others report what happens when the calibration domain does not match the serving domain.** That is now a standing gap for the whole page, not just for MoE.

**What it does not report is throughput, and for a mixed-precision method that omission is disqualifying until filled.** Heterogeneous per-expert bit-widths are exactly the case where kernels get slow, and a one-point accuracy gain is worth nothing at a 20% throughput cost.

**Hardware read-through, continuing the 09-18 entry's.** With Rubin Ultra cut from 1024 GB to roughly 200 GB of HBM per chip, MoE expert parameters are the largest object that must be either shrunk or paged out. **Colla-Q and [Engram-style offloading](../hardware/2026-09-18-semianalysis-engram-dram-ssd-offloading.md) are substitutes competing for the same decision, not complements**, and nobody has priced them against each other. The same week's [MoE decode-fragmentation analysis](../hardware/2026-09-19-moe-decode-batch-fragmentation.md) adds the reason the comparison is not obvious: offloading buys batch size, and batch size is what makes expert matrix multiplies wide enough to be worth doing at all.

## 2026-09-23: precision becomes a per-component allocation problem, in two places at once

**Two papers on the same Kurate cs.LG board this week make the same architectural argument in different parts of the transformer: uniform precision is a bug, and the fix is a per-component allocator.** Neither cites the other.

**[KV-COBRA](2026-09-23-kv-cobra-bit-rank-allocation.md) allocates across attention heads, and adds a second currency.** Its framing is that KV compression has two knobs, rank truncation and bit-width, that trade off differently per head because heads differ in singular-spectrum decay and per-channel outlier structure. Co-optimizing the two per head, using only standard low-rank projection and scalar quantization, **dominates uniform allocation from 0.5 to 4 bits per dimension, with the largest gains at the lowest bit-rates and no per-token overhead.** Two supporting mechanisms are worth noting for this page: a **fused Hadamard rotation** equalizes per-channel variance before quantization, which is the same outlier-taming trick weight quantization has used for two years, and **reordering the SVD basis by attention-KL importance** rather than by singular value makes the allocator query-aware. **The Hadamard reuse is evidence that KV quantization and weight quantization are converging on one toolkit rather than remaining separate literatures.**

**[Colla-Q](2026-09-19-colla-q-moe-quantization-minimax.md) allocates across mixture-of-experts experts, and it reappears on this week's board at #20.** Its minimax objective hands the next bit to the *weakest* expert rather than the busiest, using an activation-entropy statistic that needs no labels. On Mixtral 8x7B at **2.54 bits per weight it reaches 68.5% average accuracy across eight benchmarks, against 67.5% for PMQ, 65.1% for MxMoE and 42.9% for uniform GPTQ.** The under-discussed result is reduced sensitivity to the calibration set, which is operationally worth more than the accuracy delta because calibration sets are usually chosen by convenience.

**Why these belong together.** The averaging objective that both papers reject is the right objective for a dense network, where every parameter contributes to every forward pass. It is wrong for any architecture with routed or heterogeneous components, for two reasons: a rarely-used component contributes little to the average and catastrophically to the inputs it does serve, and degrading components unevenly silently changes the effective routing distribution, because the router was trained against full-precision components and nothing in the loss notices. **Precision is becoming a routed resource allocated per component, not a global hyperparameter.** That claim now has support from the cache side and the weight side simultaneously, and it extends the 09-11 kv-cache entry ("precision becomes the second thing you route inside the cache") out of the cache and into the weights.

**Tooling caught up on the same day.** HuggingFace shipped [Transformers running llama.cpp quants](https://huggingface.co/blog/transformers-llama-cpp-quants) directly, which collapses the long-standing split between the research quantization stack and the practitioner GGUF stack. If per-component allocation lands anywhere, it lands as an allocation pass inside toolchains like this rather than as a new file format.


---

## 2026-09-24: allocation by inference phase

**[Disaggregated Quantization](2026-09-24-disaggregated-quantization-prefill-decode.md) (Panferov, Alistarh et al.) adds a new allocation axis: the inference phase.** Prefill is compute-bound and wants low-precision arithmetic (NVFP4 weights and activations); decode is bandwidth-bound and wants compact weights with unquantized activations. Separate checkpoints per phase: removing activation quantization on decode alone improves decode-heavy accuracy at no cost, and an NVFP4 prefiller lifts a **1-bit** Qwen3.8-27B GGUF decoder by **32.5 points on MMLU-Pro and 35.3 on MMMU-Pro**. The prefiller streams from SSD (ODP) for **1.78x TTFT** at 8K prompts in llama.cpp; shared-weight format disaggregation is validated up to 2.8T parameters.

This extends the page's organizing claim, "precision should be allocated, not set," from spatial axes (per head, per expert, per layer, per token) to a temporal one. It lands the day after [KV-COBRA](2026-09-23-kv-cobra-bit-rank-allocation.md) and [Colla-Q](2026-09-19-colla-q-moe-quantization-minimax.md) made the same allocation argument across heads and experts. Still no published system composes two allocation axes.

Practitioner side, same day: Mirai's codec puts **Qwen3.8-27B at 2.4 bits per weight in 8.45 GB**, running on stock vLLM with a plugin (86-141 tok/s on an RTX 3090) and on Apple silicon ([model card](https://huggingface.co/trymirai/Qwen3.8-27B-S-experimental)).


## 2026-09-25: the quantization pass itself gets 15x to 30x cheaper

[LLM Compressor v0.14.0](2026-09-25-llm-compressor-v0-14-triton-gptq.md) ships a Triton GPTQ kernel (about 15x end to end), batches same-shape layers (up to 30x on MoE), drops Hessian offloading, and widens the MSE/iMatrix observer grid search, which finds better NVFP4 scales and beats GPTQ for NVFP4 on internal benchmarks. Model-free PTQ adds KV-cache quantization. Red Hat's GLM-5.3-NVFP4 recovers 95%+ and is served with an 8-token speculator on Blackwell, so a bandwidth saving and a sequential-step saving stack. **Why it matters for this page:** [Disaggregated Quantization (09-24)](2026-09-24-disaggregated-quantization-prefill-decode.md) needs a separate prefill checkpoint per model. Cheap requantization removes most of the cost of that idea, and makes per-workload checkpoints an operational choice rather than a research project.


---

## 2026-09-26: perplexity is not a safety metric

[Alignment Collapse Under KV Cache Quantization](2026-09-26-kv-quantization-alignment-collapse.md) (NeurIPS 2026) shows low-bit KV quantization can strip refusals with near-unchanged perplexity (Mistral-7B: 15.2% of refusals lost at 1.03x perplexity), with model-specific phase transitions and no universal safe bit-width. The mechanism is outlier-driven scale factors crushing the non-outlier channels where safety lives, or safety overlapping the outliers themselves, or safety diluted across layers. The fix differs per mode, and a 20-prompt probe (PCR) predicts which. **For this page: the 09-25 LLM Compressor release made re-quantizing cheap; this paper says each re-quantization now needs a refusal check next to perplexity.** Whether weight quantization (NVFP4, GPTQ) has the same fragility is untested here.


---

## 2026-09-29: a new way to be non-uniform, by choice of representation

**One paper extends "uniform precision is the wrong default" along an axis the table above does not yet carry, and one old result resurfaced.** [Disaggregated Quantization](2026-09-24-disaggregated-quantization-prefill-decode.md) (separate trained prefill and decode weights, covered here on 09-24) re-appeared on HuggingFace's 09-28 list; nothing new beyond the 09-24 entry.

**[Softmax Reparameterization (09-29)](2026-09-29-softmax-reparameterization-output-head.md) adds a different kind of axis: which of several equivalent weight matrices you quantize.** Softmax ignores a shared shift in the logits, so subtracting a multiple of the mean vocabulary row from the output head changes nothing in full precision but changes the rounding error. A one-number search by validation KL cuts Phi-4-mini's W4 head KL from 0.936 to 0.256 (AW-MSE) with no inference overhead, and 10.8% lower batch-one latency against a BF16 head. Every earlier row allocates bits. This one chooses the representation before bits are allocated, so it composes with all of them. It also backs up [Why PTQ works (09-11)](2026-09-11-why-post-training-quantization-works.md): better output fidelity can come with *more* logit error, as long as the error moves into directions the softmax ignores. Logit MSE is the wrong target for the head.

---

## 2026-10-01: rotate for the quantizer, and quantize softmax during pretraining

- **[PrismQuant (10-01)](2026-10-01-prismquant-quantized-softmax.md)** is the second "choose the representation before allocating bits" result after Softmax Reparameterization (09-29). Asymmetric grouped INT4's per-group offset represents any group-constant value for free, so PrismQuant rotates the top activation eigenspace into that subspace with a closed-form Householder rotation (no gradient training). W4A4KV4: Llama-3.1-70B at 3.85 PPL, 0.22 points below full precision; 8B gets 1.51x prefill and 1.22x decode over FP16 with 56% less decode peak memory. **The claim to keep:** outlier size is the wrong target; alignment with the quantizer's geometry is the right one.
- **[Quantized softmax in pretraining (10-01)](2026-10-01-prismquant-quantized-softmax.md):** approximating exp with K+1 grid points during training changes gradients; a post-normalization straight-through surrogate with fixed-window calibration gets the loss gap to +0.019 nats at K=4 (124M, 2.5B tokens). Training-time companion to Rowmax-H15 (09-30, inference-time power-of-two softmax on B200).
- **Practitioner adoption:** Runpod's Fall 2026 State of AI Compute says **40% of 70B+ models on its platform now run quantized**, and Qwen is on 74.2% of text endpoints (10-01 Gmail).

---

## 2026-10-02: data-adaptive rotations reach 2-bit KV

[WUSH-KV (10-02)](2026-10-02-wush-kv-kv-quantization.md) replaces fixed Hadamard-style rotations with a transform built from calibration covariances, proven near-optimal with the QuEST INT clipped quantizer, and runs 2-bit KV in SGLang at or above OSCAR. With PrismQuant (10-01, quantizer-aware rotation, W4A4KV4 within 0.22 points on 70B), rotations are now being fitted to the quantizer and to the data, not chosen generically. Open check: neither reports per-position retrieval, the failure mode Periodic Weak Spots (10-01) showed averages hide.

Related small-subspace result: [label-free bias-only TTRL](https://arxiv.org/abs/2609.18587) adapts only about 100K bias parameters with majority-vote rewards (76,000x fewer than full test-time RL) and reaches 76.67% on MATH-500 with Qwen2.5-7B.


---

## 2026-10-06: protect attention selection at 2 bits, and quantize only the experts

- **[QuantWM (10-06)](2026-10-06-quantwm-2bit-kv-world-models.md):** in video world models, 2-bit Keys flip which past tokens a query selects. Query-sensitivity-aware clustering (QSAC) plus principal-subspace attention compensation (PSAC) keep selection stable; up to 6.2x KV compression. The third 2-bit KV recipe this week, and the first to target selection rather than reconstruction error.
- **Practitioner:** Red Hat AI released an NVFP4 checkpoint of the 125B MoE Qwen3.8-Flash-Next with only experts in FP4 and attention, embeddings and router in BF16, ready for vLLM. The open-source Strata engine claims the same model runs on a 12GB GPU with 32GB RAM by offloading experts to host memory (100-140 tok/s on an RTX 3090, unverified). Expert-only precision allocation is now the default shipping recipe, matching the 09-23 entry's per-component allocation thesis.


## 2026-10-08: FP4 moves into the RL loop

**[TRACE and TRIAGE (10-08)](2026-10-08-fp4-rl-trace-triage-nemo-dcr.md) put FP4 on the rollout side of RL, including decode and the KV cache, which earlier phase-aware work kept in higher precision.** TRACE aligns train-side FP4 rounding to rollout-side outcomes (BF16-level RL quality, up to 5.4x rollout speedup, FP4 weights/activations/KV on four large MoEs). TRIAGE keeps native NVFP4 W4A4 on both sides and repairs only the segments where mismatch amplifies negative-advantage updates (2.3x rollout throughput, full-precision math scores on Qwen3-4B and 30B-A3B). Read with the 09-16 entry: the *direction* of the error relative to the update matters more than its size. **Deployment signal:** Microsoft says its 3-bit on-device MAI-Code-1.1-Flash matches full precision on SWE-Bench Verified and Terminal-Bench 2.1 ([routing page](../ai-routing/2026-10-08-routing-graded-jev-router-local-routing.md)); DeepSeek V4 Flash was shown at 1.6 bits in ~60GB.


## 2026-10-09: the recurrent state is the next thing to quantize

[STEPQuant (10-09)](2026-10-09-stepquant-recurrent-state-quantization.md), the day's top HF paper. Delta-rule recurrent states (Gated DeltaNet, Kimi-Linear) are rewritten every token, so uniform low-bit error compounds. STEPQuant allocates bits by error lifetime (gate decay) and key-row impact on the output, with joint key-row and value-column scales. 6 bits matches FP32 state on Qwen3.8-27B and Kimi-Linear-48B-A3B; 4 bits beats uniform INT8; >5x state compression and up to 68.7% less serving memory in SGLang. **Same principle as QuantWM (10-06): allocate by impact on the readout, not by reconstruction error.** Also: Red Hat shipped more MXFP4 checkpoints for AMD GPUs ([shorts](2026-10-09-efficiency-shorts.md)).


## 2026-10-13: function-aligned transforms reach MLA caches and diffusion LMs

- **[QuantMLA (10-13)](2026-10-13-quantmla-low-bit-mla-kv-cache.md):** separate learned transforms for MLA's content and RoPE caches, folded into weights offline; joint INT4, INT2 content.
- **SoloQ ([efficiency shorts 10-13](2026-10-13-efficiency-shorts.md)):** calibration-free W/A quantization for diffusion LMs via rotation to a predictable distribution; NVFP4 gives 2.61x less memory, 2.24x faster; commit-time KV quantization for block diffusion.
- **Massive activations (same page):** weight decay causally sets their peak (≈λ^-1/2), a training-time lever on later quantizability.
- **ReplaySSM:** keep a high-precision checkpoint for the recurrence and read a low-precision copy, so state rounding never compounds (complements STEPQuant, 10-09).
- **Calibration under quantization:** Liquid's d1 card shows 4-bit moves decision probabilities by up to ~0.2 vs ~0.015 at 8-bit ([decision models 10-13](../ai-routing/2026-10-13-decision-model-price-war.md)). For calibrated-output models, accuracy is the wrong metric to validate a quant.
- **Pattern (n=4 in two weeks):** PrismQuant (10-01), WUSH-KV (10-02), QuantMLA and SoloQ all fit the rotation/transform to the function or distribution the tensor serves, not to generic outlier removal.

## 2026-10-15: buy back lost bits with verified retries

- **[Fewer Bits, More Tries (10-15)](2026-10-15-fewer-bits-more-tries-verified-retry.md)** (Kurate cs.AI #9): single-user decode leaves the GPU idle, so batching eight candidates is near-free. Qwen 7B with eight verified attempts matches 32B on MBPP+ and beats it on three other code benchmarks at ~4x less memory, up to 6x faster, lower energy. **Shift:** the right quantization metric for verifiable tasks is accuracy at a fixed memory budget with retries allowed, not single-shot accuracy.
- **GSQ-RCO** (GPU MODE talk, ISTA DASLab): Gumbel-Softmax quantization plus Riemannian bit allocation under a size budget, released as non-uniform GGUF.
- **StepFun Step-5-Preview** adds an NVFP4 checkpoint (600B / 27B active); FP8 serves on one 4-GPU B300 node ([shorts](2026-10-15-efficiency-shorts.md)).
- **Ares** (RLVR gradients collapse into a shrinking low-rank subspace) suggests RL updates are compressible, the optimizer-side cousin of low-rank adapters.

## 2026-10-16: KV over weights for RL; vendor-made 4-bit at release

- [KV4-RL](2026-10-16-kv4-rl-int4-kv-rollouts.md): at matched workload, KV quantization speeds async RL rollouts more than weight or weight-activation quantization; INT4 with protected INT8 sinks/recent.
- [Muse Spark Open](../llms-foundation-models/2026-10-16-muse-spark-open-and-nemotron-35.md): Meta itself produced the NVFP4 checkpoint (~700GB for 816B). With Nemotron 3.5 (QAD NVFP4) and Step-5 NVFP4, the 4-bit checkpoint is now part of the release, not a community afterthought.

## 2026-10-17: key bits by pair norm, and a model pre-trained in NVFP4

- **PN-Mix** ([page](2026-10-17-virtual-head-attention-and-pn-mix.md)): mixed-precision key cache where saliency is the query-key pair-norm product per RoPE pair, picked once at prefill. 2.26 bits matches 2.32-2.39-bit baselines; graceful down to 1.5 bits.
- **NVIDIA Dory1.0-4B** ([page](2026-10-17-dory-looped-lm-and-dspine.md)): pre-trained natively in NVFP4 on an nGPT backbone, then BF16; ships BF16 / MXFP8 / NVFP4 / Q5_K_M.
- **Release norm:** Reflection Beam (501B-A23B) ships BF16 / FP8 / NVFP4 at launch, following Muse Spark Open (10-16). NVFP4 is now a launch-day format.

## 2026-10-20: the embedding was the unquantized part

[Frozen 16 MB vocabulary](2026-10-20-frozen-16mb-vocabulary-ternary.md): replace a small model's learned embedding (168M of 268M params in Gemma 3 270M, kept at 16 bits by quantizers) with a frozen 512-bit sign code per token. With a BitNet b1.58 body the full model is 46 MB, ties float on LAMBADA/PIQA, and runs 615-740 tok/s on a laptop CPU in 62 MB (5-6x an 8-bit GGUF). Also: [Hy-Memory-30B-A3B GGUF](../agentic-systems/2026-10-20-hy-memory-30b-a3b-memory-writer.md) loses ~2 points from Q6_K to Q4_K_M on LoCoMo; Muse Glimmer 30B targets 4-bit on one consumer GPU.


## 2026-10-22: quantizing lookup tables

[Conditional Program](2026-10-22-conditional-program-ngram-two-bits.md) brings 2-bit quantization to Engram-style n-gram tables (shared trellis decoder, independently decodable rows): 41-63% lower KL than 2-bit RTN, 203 GB to 51 GB. Also this window: Specter's quantized draft model doubles as an expert-usage predictor; Kurate's LIRQuant (locally isolated rotation quantization); prism-ml's ternary Qwen3.8-27B for on-device. Practitioner caution (DiamantAI): pruning 8 of 32 layers of a 4-bit 7B model kept MCQ accuracy near 61% but broke free-form generation immediately; test long outputs, not leaderboards.

## 2026-10-23: state, KV and experts at 4 bits

- **[PACE](2026-10-23-pace-four-bit-recurrent-states.md):** post-hoc 4-bit recurrent state for linear-attention hybrids. Periodic rounding cuts compounded error; large gated-delta state entries cluster in columns, so scales are shared per column. Mixed 4/8-bit matches 8-bit DAMP at ~2/3 memory; all-4-bit beats Q-Mamba at equal memory. Agrees with STEPQuant (10-09) that error lifetime is the quantity to control.
- **[MiniMax M3.1 Flash](2026-10-23-serving-operator-gap-semianalysis-minimax.md):** W4A4 routed experts with the shared expert left at higher precision; scale/rescale placement in the fused GEMM is where correctness bugs hide. KV4 hid a 6.6-point sub-task drop.
- **[Muse Glimmer 30B](2026-10-23-distillation-shorts-bsd-traceforge-rsd-glimmer.md):** distilled + ~4-bit agent model under 20 GB on one RTX 5090.

## 2026-10-24: precision per denoising step, and a bf16 cliff

- **T²Quant (2610.31198):** diffusion-LM quantization sensitivity depends on task and denoising step; label-free allocation of activation precision across steps gives up to +6.7 points at fixed budget ([compression shorts](2026-10-24-compression-shorts-ttr-t2quant-diffusion-cost.md)).
- **Softmax Collapse** happens at a logit margin of ~5.5 in bf16 (16.6 fp32): relevant to low-precision training stability ([summary](2026-10-24-softmax-cross-entropy-fix.md)).
- **Practitioner:** NVFP4 W4A4 + FP8 KV + MTP on Qwen3.8-27B reports 367.9 tok/s aggregate in ~20 GB (secondhand).

## 2026-10-25: rotate only the fragile channels

- **[LIRQuant (2610.25675)](2026-10-25-lirquant-selective-rotation.md):** noise-weighted channel sensitivity picks a small block for learnable rotation; the rest get a fixed rotation. SOTA W4A4KV4 on LLaMA-2/3, Mistral, Qwen3, Mixtral; 25-minute calibration at 20.3 GB for LLaMA-3-8B; fused kernels 2.3x prefill, 3.5x memory vs FP16. Third "protect the fragile slice" result this month (after PACE and the MiniMax W4A4-with-shared-expert disclosure, both 10-23). Averages only; the 10-23 KV4 sub-score warning still applies.

## 2026-10-27: one tree for every format

[TWIG (2610.31931)](2026-10-27-twig-shared-decision-weights.md): every weight is a path of shared discrete decisions (sign, power-of-two shift, zero gate, table index). Group scales, shared exponents, microexponents and sparsity are shallow TWIGs. A flat signed-power-of-two tree needs 9-15% fewer additions than GPTQ at equal layer error at 3-4 bits, 20-55% fewer on outlier-heavy matrices. Metric is circuit adders for fixed-weight silicon, five matrices only.

## 2026-10-28: fit the error where it lands

- **[ThinkBit (2610.34886)](2026-10-28-thinkbit-two-bit-reasoning.md):** strictly scalar 2-bit (per-layer ternary/2/3-bit tiers, Gumbel-softmax codeword search, scale recalibration with codes frozen, short QAT, checkpoint picked by a paired reasoning test). Qwen3-1.7B 46.7 vs 30.0 (EfficientQAT) on MATH-500 after recalibration, 73.0 after QAT at 0.52 GB; 14B at 3.74 GB scores 94.8 vs 97.5 bf16. Fourth "protect the fragile slice" result (after PACE, LIRQuant), now at layer granularity.
- **[RAQ-MLA (2610.33625)](2026-10-28-raq-mla-role-aware-cache-quant.md):** MLA cache at ~2.5 bits, role-specific fits (value error for the latent, score error for the positional key).
- **[miniTE (2610.23928)](2026-10-28-minite-nvfp4-rl.md):** native NVFP4 RL fails from sampler/learner execution mismatch, not weights; aligned W4A4 learner 1.39x BF16 on a B300 node.
- **[OPTIC (2610.31309)](2026-10-28-optic-ple-compression.md):** ~100x per-layer-embedding compression keeps 97.8% (PQ 66.3%).
- **State of knowledge:** four papers in one day fit quantizers against downstream damage (reasoning accuracy, attention output, PLE output path, cross-engine policy drift) rather than tensor reconstruction error. That is now the field's default frame.

## 2026-10-30: ternary at 27B, per-layer GGUF, and emulating FP32 upward

- PrismML's Bonsai 2 (ternary) reports Qwen3.8-27B at 5.9 GB from 55.6 GB with 98.2% aggregate retention over 20 benchmarks (self-reported). Nanbeige4.3-33B per-layer mixed GGUF: 11.6 GB at +3.8% perplexity vs +14% for uniform IQ2_S. Mistral Large 4 shipped day-zero in NVFP4 ([summary](../llms-foundation-models/2026-10-30-mistral-large-4-open-weights.md)).
- NVIDIA BF16x9 / TF32x3 run FP32-accurate GEMMs on Tensor Cores (2.2-2.5x on large GEMMs) with no retraining ([summary](2026-10-30-kd-medusa-and-tensor-core-fp32.md)). Precision is now chosen per layer in both directions.

## 2026-10-31: functional testing becomes the missing step

- Broken on Arrival ([summary](2026-10-31-broken-on-arrival-quantized-artifacts.md)): 7 of 305 official code-capable Ollama GGUF tags (2.3%) solve ≤6 of 164 HumanEval+ tasks; all are low-bit ≤4B models; registry files match clean rebuilds tensor for tensor, and imatrix calibration lifts Qwen2.5-Coder-3B from 0 to 76-113. Reproducibility is not function.
- NVIDIA's DeepSeek-V4.1-Flash-1017 NVFP4 card: lossless MXFP4-to-NVFP4 expert conversion, lossy Engram to MXFP4, ~400 GiB, evals within noise of source, with the explicit caveat that lossless weights do not imply unchanged behavior ([summary](../llms-foundation-models/2026-10-31-nemotron-35-report-and-4bit-serving.md)). Nemotron 3.5 NVFP4: 99.62% median recovery.
- WISD inverts the frame: a quantized or pruned copy of the model becomes a self-distillation teacher (+4.0 / +5.5 points) ([summary](2026-10-31-wisd-weakening-self-distillation.md)).

## Update 2026-11-03

Tooling: vLLM's LLM Compressor v0.15 adds HIGGS mixed-precision autoquant, teacher-free block-wise QAD, REAP and MoNe expert pruning, MXFP6, and ~6x faster MXFP4 observation; PyTorch 2.15 speeds NVFP4 decode on Blackwell. Research: Kurate cs.LG lists MatMoE (Matryoshka MoE with dynamic mixed-precision quantization, 2611.01704); TernScope puts a 0.25M-parameter segmenter in ternary weights / 8-bit activations, cutting systolic-array area 88% at 45 nm (2610.29617). The training-inference mismatch paper ([summary](../llms-foundation-models/2026-11-03-training-inference-mismatch-dlc.md)) implies low-precision rollout kernels add mostly a constant, removable bias in RL.


## Update 2026-11-05

Kimi K3.1 Pro (2.8T MoE) ships MXFP4 weights / MXFP8 activations from quantization-aware training (~1.56 TB vs ~5.6 TB BF16). Dory1.0-4B pretrained 4.5T of 6T tokens in NVFP4 and ships BF16/MXFP8/NVFP4/GGUF. Kurate surfaces "Twice as Fast, Until It Isn't" (2611.04380: quantized serving's speedup on mid-size open models erodes under some load regimes) and MatMoE (2611.01704: Matryoshka MoE with dynamic mixed-precision experts). [Summary](2026-11-05-reasoning-compression-and-moe-shorts.md).


## Update 2026-11-06

Native low precision is now the default at both ends of the size range: [Inkling 2 Small](../llms-foundation-models/2026-11-06-inkling-2-small-and-open-moe-wave.md) trained every stage in NVFP4, after Kimi K3.1 Pro's MXFP4 QAT (11-05). [SemiAnalysis](../hardware/2026-11-06-tpu-ironwood-agentx-semianalysis.md) shows why it matters commercially: FP4 halves bytes per weight, small-batch decode is memory-bound, and GB300 FP4 reaches 3.6x TPUv7 FP8 per dollar on GLM-5.2 at 100 tok/s/user, with a small accuracy loss when the model was not trained for it. KV side: [LoopVQ](2026-11-06-loopvq-and-multi-layer-indexer.md) reaches 0.5 bits per element, and 0.25 with TaSQ.


## Update 2026-11-09

PrismML Bonsai 2 (social, no paper yet): ternary Qwen3.8-27B at 5.9GB from 55.6GB keeping 98.2% aggregate score. NVIDIA FLUX 3 Klein ([summary](2026-11-09-dspine-and-flux-klein-blackwell.md)): NVFP4 1.62x on B200; VC-Attention FP8 repairs the 0.5% highest-error tokens exactly (1.18x). SAE-on-MoE (2611.08089): expert contribution is far more concentrated than gating, so per-expert precision should key on contribution.


## Update 2026-11-08: INT8 drift as an attack surface

[Signed but Steerable](../responsible-ai/2026-11-08-signed-but-steerable-rag-vector-integrity.md) (2611.06498): common float and dynamic-INT8 embedding pipelines are not bit-reproducible across batch sizes or CPU architectures. A cosine tolerance wide enough for honest INT8-vs-FP32 drift leaves 98-100% of offline-RAG queries hijackable; product-quantized FAISS audits let tampered vectors rank first for 25% of targets. Verifying canonical quantization codes closes it. Hugging Face's "Local AI 301: Quantization" livestream (calibration quants, quantization-aware distillation, microscaling formats in vLLM) is a practitioner primer for the same stack.


## Update 2026-11-11: quantized rollouts for distillation

The OPD mismatch paper ([summary](2026-11-11-opd-mismatch-budget.md)) is the first to price FP8 rollout quantization inside on-policy distillation: model-specific FP8 recipes keep training quality, a few layers carry most of the precision sensitivity, and the KV capacity gain is at least 1.93x over BF16. Separately, Microsoft's Lazarus backdoor ([summary](../responsible-ai/2026-11-11-lazarus-dormant-neuron-backdoor.md)) raises an open question for third-party quants: does requantization preserve or erase a dormant-neuron payload?

## Update 2026-11-12: layer-local W4A4, mixed-precision FP4 at 2.8T, and integer inference you can prove

[MACaQ and Kimi K3.1 Pro NVFP4](2026-11-12-macaq-and-kimi-nvfp4.md): MACaQ (2611.10649) does MXFP4 W4A4 with a per-layer online scale plus block-Hadamard (inverse absorbed into weights), so layers quantize independently and stream (122B in 64 min, 32.5 GB); Flip-Refinement nudges FP4 codes with Hessian guidance; 2.3% overhead over pure MXFP4 in vLLM; beats DuQuant++ and MR-GPTQ. NVIDIA's Kimi K3.1 Pro card keeps routed experts in NVFP4, shared experts and KDA in MXFP8 and MLA in BF16, within ~0.4 points of the source. [Sable](2026-11-12-sable-bit-exact-verifiable-inference.md) (2611.14083) uses an integer-only model to prove bit-exact inference on one Blackwell GPU (Qwen2.5-32B, 4K tokens, 92.5 s; 6.4 cents per request; 86.3% greedy agreement with BF16). Determinism becomes a second reason to quantize, after speed.


## Update 2026-11-13: repair behavior after compressing; byte budgets for small models

[SteerDistill (2611.13410)](2026-11-13-steerdistill-quantized-agents.md): W4A16 agents fail by drifting from task requirements, not fluency; closed-loop teacher steering at failed turns, then guidance-free distillation, lands within 1 point of BF16 and beats QeRL on tau-squared-Bench with 67% fewer GPU hours. Pairs with MACaQ (11-12) as compress-then-repair. [Precision on Demand / Bits or Permutations](2026-11-13-precision-on-demand-and-bits-or-permutations.md): per-token escalation from top-4-bit to 8-bit reads (entropy gate AUC 0.93 for flips offline, live gains not significant); 6-bit RTN is free for sub-2B models, 4-bit adds answer-slot skew that option reordering partly repairs. Practitioner note (X): agents are now good enough to quantize locally from official weights, preserving provenance.

## Update 2026-11-14: native 4-bit pretraining at 594B

[End-to-End 4-Bit Training (Thinking Machines)](2026-11-14-end-to-end-4bit-training-inkling.md): Inkling 2 Small trained with NVFP4 expert forward passes and MXFP8 backward passes from pretraining through RL. Transpose mismatch solved by de-quantize, transpose, re-quantize with stochastic rounding (unbiased in expectation) rather than NVIDIA's 16x16 tile scales (too coarse). Dispatch in NVFP4, combine in Hadamard-rotated S2F6 8-bit. +8% pretraining, +20% RL wall clock over full MXFP8, ~2% CE loss, no post-training calibration. First fully disclosed frontier-scale native-FP4 pretraining recipe in the wiki; the opposite route to SteerDistill (11-13), which repairs a quantized agent after training. Related: KQuant (closed Mac Qwen quants, mixed-bit sensitive layers) and cuBLAS Ozaki-II exact FP64 via integer tensor cores ([summary](../hardware/2026-11-14-cublas-ozaki-ii-and-glm53-two-stations.md)).


## Update 2026-11-15: the operators under low-bit recipes are not exact

[When Rounding Breaks Machine Learning (George and Rush)](2026-11-15-rounding-breaks-ml-floatlib.md): FloatLib (Lean) proves roundoff bounds; a sweep of 154 operators across PyTorch, JAX, TensorFlow, NumPy, CuPy, ONNX Runtime and MLX (about 780M outputs, then 526 formats for selected formulas) found bugs in PyTorch, JAX, TFP, diffusers, PyG and xLSTM, several unreported, starting from a float32 softmax whose target gradient rounded to zero. Pairs with Inkling's stochastic rounding (11-14, unbiased on average) and cuBLAS Ozaki-II (11-14, proved exact) as the three stances on precision. Open: the same sweep on NVFP4/MXFP8 attention kernels.

## Update 2026-11-16: can an agent pick and ship the compression recipe?

[CompressionBench (2611.06858)](2026-11-16-compressionbench.md): CMU turns compression into a terminal task (checkpoint + storage limit + GPU + time budget, ship weights and inference code). 29 of 36 agent submissions pass independent verification; the best design per task averages +3.4% perplexity over BF16 and 77.33% vs 79.56% downstream accuracy. Complete-model feedback reversed 17 of 79 local rankings, and generation tests caught failures perplexity missed. Same lesson as the 11-15 FloatLib result: cheap proxies miss real breakage. Open: latency/throughput targets, long-context and reasoning evals of agent-built quants.

## Update 2026-11-18: the KV cache goes to FP4, shared experts follow the routed ones

- [BitDecoding-FP4](2026-11-18-bitdecoding-fp4-kv-cache.md): the first accurate native-FP4 KV path (within 0.5 points of BF16 KV with NVFP4), 2.4-3.0x serving throughput on B300.
- [Qwen3.8-Flash-Next-NVFP4-QAD](2026-11-18-qwen38-nvfp4-qad-checkpoint.md): shared experts in NVFP4 and GDN/QSA projections in MXFP8, repaired by 100 QAD updates; scores within noise of BF16 (Terminal-Bench 612/712 both). The card's honesty (no claimed gain, unvalidated MTP, KV left BF16) is a template.


## Update 2026-11-19: measure the stack's noise before the bits

- [The Noise Floor of a Quantization Comparison (Cloudflare, 2611.15671)](2026-11-19-quantization-noise-floor.md): on 2,400 decisions from 9B and 27B decision models (GB10), non-quantization changes flip 0-0.92% (llama.cpp restarts bit-identical; vLLM restarts flip up to 22 at NVFP4; engine swap 6-16; batch change 8-15; transformers auto-selecting a Gated DeltaNet kernel 10-14). In-engine quantization: Q8_0 0.88-1.04%, FP8 1.62-2.12%, Q4_K_M 3.50-5.79%, NVFP4 5.67-5.79%. FP8 is *not* inside restart noise (pre-registered prediction failed). Net accuracy hides it: Q4_K_M moves net accuracy by 6 of 31,275 questions while 436 decisions get worse.
- **Shift in the state of knowledge:** "within noise of BF16" claims (BitDecoding-FP4, Qwen3.8 NVFP4-QAD on 11-18) were accuracy comparisons and should now be read as upper bounds on visible damage, not as equivalence. Report decision-flip rate over a measured floor.
- Microsoft's Aion-1.0-Instruct-2.3B ships an INT4 QAT WebGPU build (block size 32, FP16 KV) at 1.3GB, and DaisyRose-27B ships BF16/FP8/NVFP4 checkpoints ([shorts](2026-11-19-efficiency-shorts.md)).

## Update 2026-11-20: the agent designs the recipe

- [QDA (2611.23388)](2026-11-20-qda-agent-quantization-design.md): an agent searches PTQ recipes, graded in minutes by output KL on unseen reasoning traces plus long-generation checks for repetition loops, over a library of mutually compatible public PTQ methods. +0.9 / +1.4 / +2.2 points over the best public recipe at W4A16 / W4A8 / W3A16 (64 GPU-hours per search); 98.3% of FP8 on GLM-5.3-Flash at NVFP4 W4A4 vs 96.9% for the best vendor checkpoint; stock kernels only.
- **Shift:** CompressionBench (11-16) showed agents can pass compression tasks; QDA is the first case of an agent beating expert recipes. Open: whether the smallest gains clear the 11-19 noise floor (decision flips up to 0.92% from the stack alone).
- Energy framing: on a MacBook Air M2, 7B-q2_K solves no more than 3B-q4_K_M at 2.03x energy per solved task ([shorts](../llms-foundation-models/2026-11-20-research-shorts.md)).

## Update 2026-11-23: expert-only MXFP4 with zero calibration
[LingSante 3.1 flash MXFP4](2026-11-23-lingsante-mxfp4-and-int8-edge.md): ~560B / ~25B-active hybrid-linear MoE; only routed experts to MXFP4 (E2M1, group 32, E8M0 scales) by data-free RTN; attention, shared experts and dense MLPs kept FP8, router/embeddings/norms BF16; 292 GiB on 4 x H20-3e, W4A8 or W4A16 via SGLang Humming kernels. No quantized-checkpoint benchmarks. This is the zero-search baseline that agent-searched recipes (QDA, 11-20) should be scored against. Edge note: Tesla's Reality View runs a ~1B diffusion model on an INT8-only accelerator with softmax emulated in 28 steps.

## Update 2026-11-24: QAT for 4-bit experts ships in an open frontier-class MoE
[ERNIE 5.5 Flash](2026-11-24-ernie-5-5-flash-open-weights.md) stores routed experts in MXFP4 and runs them W4A8, with quantization-aware training whose fake-quant matches inference granularity, scaling and rounding, so weights deploy with no calibration. Answers the gap left by LingSante MXFP4 (11-23, round-to-nearest, no quantized benchmarks), though ERNIE also publishes no BF16-vs-W4A8 table. FP8 KV and FP4 sparse-attention indexer.

## Update 2026-11-26
- [NVFP4 attention on RTX Blackwell](../hardware/2026-11-26-nvfp4-attention-register-recycling.md): with FP4 attention accurate (SageAttention3's two-level P scaling), the limit becomes the quantize step it introduced; register recycling overlaps it with the next matmul (up to 1.64x, merged into FlashInfer).
- [Ternary Bonsai 2.5 27B](2026-11-26-efficiency-shorts-ternary-bonsai-micromachines.md): The Decoder confirms PrismML's 54GB to 5.9GB ternary model, upgrading the 11-25 small-account lead; retention claims still lack a linked eval.

## Update 2026-12-02: a measured ternary 9B, and quantization-induced RL mismatch
- **Ternix-9B** ([shorts](2026-12-02-efficiency-shorts-rirope-pocketrl-ternix-soc.md)): 76.9% of BF16 teacher score, 2.53 GB, 32 tok/s on a Core Ultra 5 laptop, 52 tok/s on Apple M6. The retention number Ternary Bonsai 2.5 (11-26) lacked.
- **PocketRL**: 16-bit weights plus a half-byte rounding-error carry so small RL updates are not lost; same weights serve rollouts. **Sampler Replay** (2611.41862) stabilizes RLVR when the sampler is quantized (weights, activations, KV cache) by replaying its hidden states, logits and routing decisions in the trainer.

## Update 2026-12-03
- **4-bit KV on Hopper** ([summary](2026-12-03-fast-4bit-kv-hopper.md)): the format was never the problem; instruction count per byte was. K mean removal + K rotation + BF16 sinks + BF16 layer 0 keep accuracy within ~3.5 points.
- **Diff4Diff** ([summary](2026-12-03-speculative-decoding-edges-specgui-weaver-keyrings.md)): in diffusion transformers, CFG subtraction amplifies W4A4 activation error; quantizing the branches' mean and difference (fixed 2x2 transform) cuts LPIPS up to 52.8% at <0.3% latency.
- **FP64 via FP4 tensor cores** (ETH Zurich, Ozaki-II search; social, unverified): up to 83x native FP64 on B300 ([hardware summary](../hardware/2026-12-03-ironwood-batch-split-high-na-memory-squeeze.md)).

## Update 2026-12-04: trellis coding arrives in software and silicon the same week
- **Trainium4** ([hardware](../hardware/2026-12-04-trainium4-trellis-4bit-trn3sr.md)): AWS says today's 4-bit formats deliver about 3 effective bits because uniform intervals waste codes on rare tail values; Trainium4's in-hardware computed-permutation trellis coding reaches 98% of the theoretical precision limit. Microscaling is also done fully in hardware.
- **SealKV** ([summary](2026-12-04-sealkv-sealed-block-kv-quantization.md)): offset subtraction plus trellis-coded quantization for the KV cache, decoded in registers.
- Shift: vector/joint codes (trellis, lattice-style) are moving from weight-only research (QTIP-style) into KV and into fixed-function hardware. Open question: does a hardware weight code also cover KV and activations?
- **Unsloth Dynamic GGUFs for Qwen4-35B-A3B**: UD-IQ4_XS at 20.5 GB fits a 24 GB GPU with the 20B n-gram table parked on SSD.

## Update 2026-12-07
- [QWER](2026-12-07-qwer-three-bit-reasoning.md): 3-bit reasoning costs accuracy (-22.5 points AIME), not length (+3.1%, n.s.). Cost per correct answer +45%. A ~7% KL gain has not been shown to recover accuracy.
- [Local engines](2026-12-07-local-engines-openset-decodrs.md): ternary 27B on CPU, about 2x like-for-like plain decode, author-measured.


## Update 2026-12-10

QScientist co-designs quantization schemes and GPU kernels per deployment, reporting 1.26x over MACaQ on RTX PRO 6000 and 1.23x over NVFP4 on H200 at matched accuracy. Rotated Fourier Surrogate replaces the straight-through estimator. [Summary](2026-12-10-quantization-scientist-rfs.md)

## Update 2026-12-22

[LACE](2026-12-21-agentic-cost-low-rank-compression.md) shows low-rank compression degrades agentic abilities (tool use, long-context reuse, interactive tasks) through distorted query/key attention, and AttnAlign (aligning attention to the full model) recovers much of it. Compression evaluated on single-turn benchmarks can look fine and still fail in multi-turn loops. Separately, LLM Compressor 0.16 (vLLM project) added expert pruning (RAZOR, AIMER, HOPE) and LUT-B codebook quantization.

## Update 2026-12-24

[ZipSRAdamW](2026-12-23-zipsradamw-4bit-optimizer.md) removes the full-precision master weights from 4-bit AdamW using unbiased stochastic rounding: 3.10 to 3.70 bytes per parameter against 12.0 for FP32 AdamW. Single author, single node.

## Update 2026-12-31

[ZeroLattice](2026-12-31-zerolattice-95b-single-gpu.md): rotating weights before lattice vector quantization lets expert weights go near 2-bit. Without the rotation, uniform 2-bit collapses. 95B fits in 32 GB. SWE-bench 39/50 against 42/50 for llama.cpp (different quant, not significant).
