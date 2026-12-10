# Quantization Scientist

**TL;DR.** Instead of one quantization method for every chip, an agent writes a different one for your model and your GPU, kernel included.

**Source:** [Paper](https://arxiv.org/abs/2612.12957) · [raw](../../raw/huggingface/2026-12-09-quantization-scientist-agent-driven-discovery-of-optimized-q.md)

<div class="dg-title">The scheme and the kernel are searched together</div>
<div class="dg-sub">The loop only keeps what is both accurate and fast on the real card.</div>

```mermaid
flowchart LR
  I["Deployment<br/><small>model, GPU, benchmark</small>"] --> A["Agent<br/><small>proposes a scheme</small>"]
  A --> K["GPU kernel<br/><small>uses native hardware ops</small>"]
  K --> M["Measure<br/><small>accuracy and speed</small>"]
  M -->|not on frontier| A
  M -->|better| P["Kept scheme<br/><small>specific to this setup</small>"]
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  class I input
  class A,K core
  class M loop
  class P exit
```

<div class="dg-legend">Blue is the target setup, purple is what the agent writes, amber is the measurement gate, green is the result.</div>

## Relation to prior wiki

Extends agent-driven kernel work to quantization schemes. See [quantization](quantization.md).

**What is it about?**
Quantization stores model numbers in fewer bits to save memory and bandwidth. QScientist is an agent framework that discovers new quantization schemes for one specific deployment.

**What problem does it solve?**
Researchers usually propose one method and argue it is best everywhere. The real payoff depends on the model, the GPU and the serving stack.

**What's the core novelty?**
The numeric scheme and its GPU kernel are designed together, with no human in the loop. The kernel uses the hardware's native operations.

**Key takeaways**
- In a 4-hour run it beat MACaQ (a leading quantization method) by 1.26x on an RTX PRO 6000 at matching accuracy.
- It beat NVIDIA's NVFP4 (a 4-bit floating point format) by 1.23x on an H200 served with vLLM.
- The authors report new strategies across different GPU and model pairs.

**Gaps in the study**
We read the abstract only. It is unclear how much accuracy is overfit to the benchmark used in the search, and what a search costs in agent tokens.

**Industrial implication**
If this holds, serving teams run a search per hardware refresh instead of waiting for a general method.

**Research angle.** Test the discovered schemes on benchmarks the agent never saw. That is the same hidden-test problem RSI-Exam (below) is built around. A related paper today, [Rotated Fourier Surrogate](https://arxiv.org/abs/2612.00568), attacks the training side: it replaces the straight-through estimator (the shortcut that pretends rounding has a gradient of one) with a better-behaved gradient. ZGCM-1.5-27B (an open model built from Qwen3.8-27B) reports [3.16x faster 4-bit inference](https://arxiv.org/abs/2612.09708) from agent-driven infrastructure work.
