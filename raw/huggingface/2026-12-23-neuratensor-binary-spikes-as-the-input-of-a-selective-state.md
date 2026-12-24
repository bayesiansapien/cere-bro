---
source: farmer/huggingface
farmed: 2026-12-24T05:04:31+00:00
arxiv_id: 2612.36984
url: https://huggingface.co/papers/2612.36984
arxiv_url: https://arxiv.org/abs/2612.36984
date: 2026-12-23
---

# NeuraTensor: Binary Spikes as the Input of a Selective State-Space Layer, and the Cost of a Narrow Surrogate Gradient

NeuraTensor is an open-source PyTorch library for sequence models in which a layer of leaky integrate-and-fire neurons feeds a selective state-space layer: the binary spike vector is the only input of that layer and also sets its step size and projections. We describe the block and its implementation and measure a 414,436-parameter instance against an LSTM, a GRU and a Transformer of the same size on two byte-level corpora, with one training recipe and five seeds. As released (version 4.3.0), the spiking model is the worst of the group on Tiny Shakespeare, at 2.650 +/- 0.034 bits per byte against 2.474 +/- 0.064 for the Transformer, while the same block without spikes is the best, at 2.358 +/- 0.013. A study of 84 variants of the neuron layer traces most of that gap to how the neurons are trained, not to the binary interface: the library's surrogate gradient is too narrow, and all neurons start with the same slow decay. With a rectangular surrogate and initial decays spread across the neurons, the same block with the same binary spikes reaches 2.393 +/- 0.012. On a slice of enwik8, where nothing was tuned, the same two settings take it from 2.807 to 2.482 +/- 0.006, against 2.618 +/- 0.028 for the Transformer. Both changes affect training only and are distributed as a patch. In an experimental variant, binary units without a membrane in a wider block come within 0.04 bits per byte of the same block without spikes on both corpora, with 14% of their outputs non-zero. We verify that streaming reproduces a full pass without a single differing spike, and report what does not favour the library: a training step about ten times slower than the baselines on a CPU, a parallel scan that does not beat a plain loop there, and a block without spikes that remains better on both corpora. The study is small in scale and makes no claim about large models, energy or neuromorphic hardware.
