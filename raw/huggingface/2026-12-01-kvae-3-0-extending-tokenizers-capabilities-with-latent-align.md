---
source: farmer/huggingface
farmed: 2026-12-02T12:00:32.762611+00:00
arxiv_id: 2611.36545
url: https://huggingface.co/papers/2611.36545
arxiv_url: https://arxiv.org/abs/2611.36545
date: 2026-12-01
---

# KVAE-3.0: Extending Tokenizers Capabilities with Latent Alignment

State-of-the-art results in multimodal generation are achieved by Latent Diffusion Models (LDM), which rely on continuous representations of source media. Such representations should carry features of original data distribution, be compact enough for later computations and overall denoising predisposition (e.g. in flow matching approach). This report presents KVAE-3.0, set of tokenizers for audio/image/video domains with latent spaces possessing such properties, what is shown in series of experiments. Specifically, KVAE-Audio-Stereo is a 48 kHz VAE for general stereo audio at a 50 Hz latent rate, exceeding 70\% win-rate on generations quality comparison against leading opensource VAEs: Stable Audio 3 and LTX-2.5. An image model KVAE-2D-3.0 matches latent size of FLUX.2-VAE, obtains higher PSNR and SSIM on reconstruction, but also provide faster FID-convergence and even outperform the latter in side-by-side evaluation. KVAE-3D-3.0 compress frames spatially by factor of 32 and temporally by 4 and outperforms MiniMax-H3 over human preference tests on generations by visual and semantic quailty. Inference code and link to model weights are publically available at https://github.com/kandinskylab/kvae
