---
source: farmer/huggingface
farmed: 2026-12-23T12:03:29+05:30
arxiv_id: 2612.29884
url: https://huggingface.co/papers/2612.29884
arxiv_url: https://arxiv.org/abs/2612.29884
date: 2026-12-22
---

# Sandswap: Compute-Disk Decoupled tinyVM Pooling for Millisecond AI Agent Sandboxes

AI agents do millisecond-scale work between second-scale LLM waits. A bare-metal Claude Code trace makes the mismatch concrete: 54.31 s of LLM calls, 0.30 s of exclusive tool execution, and 1.1-1.3 ms for a Python source-file read or write. Stateful sandbox systems resume a full microVM before such work; published reference figures are approximately 570 ms on E2B and less than 500 ms on Agent Substrate, so over 99% of compute time can be spent swapping state rather than doing agent work. This report presents Sandswap, a compute-disk decoupled tinyVM pooling architecture. A tinyVM is not a smaller microVM: it is a stateless, hardware-isolated execution slot that runs a custom-hardened Linux kernel but has no persistent disk and only a PID 1 Warden at rest. Sandswap keeps a resident clean tinyVM pool and hot-swaps each agent's SandFS (the agent's rootfs) through virtio-fs. Warm gateway P95 is 0.88-0.96 ms, cold P95 is 1.99-2.19 ms, and asynchronous swap-out is approximately 3.1 ms; one tinyVM reaches up to 183 reuses/s under ideal pacing and 50-100 agent reuses/s under realistic traffic. In the bare-metal Claude Code run, Sandswap-layer overhead is 8.2 ms across six sandbox calls, a mean of 1.37 ms per call and less than 0.1% of the agent loop. This report details the mechanism, the four-layer isolation stack, and the design choices that make the swap path ultra-low-latency.
