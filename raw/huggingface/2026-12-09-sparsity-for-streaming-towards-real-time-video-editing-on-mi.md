---
source: farmer/huggingface
farmed: 2026-12-10T10:48:47.507447+05:30
arxiv_id: 2612.13358
url: https://huggingface.co/papers/2612.13358
arxiv_url: https://arxiv.org/abs/2612.13358
date: 2026-12-09
---

# Sparsity for Streaming: Towards Real-Time Video Editing on Minimax-H3

Modern video generators built on multimodal diffusion transformers (MMDiTs), such as H3, rely on multimodal attention to flexibly handle text-to-video, image-to-video, and video-to-video generation within a single model. In video editing, however, such full bidirectional attention poses two challenges: target video frames depend on future video frames, preventing streaming, and attention cost grows quadratically with video length, slowing down editing. To address these challenges, we propose F^2Edit, a framework toward real-time streaming video editing. Unlike prior methods that typically add source features to target features at corresponding spatial positions, F^2Edit at its core leverages a sparse attention mechanism, where each target frame attends only to its corresponding source frame and a bounded window of target key-value tokens. This design achieves the best of three worlds: (1) it removes dependencies on future tokens, enabling streaming without a separate teacher-forcing or self-forcing stage; (2) it makes attention complexity linear in video length, bringing editing toward real time; and (3) attending to the entire corresponding source frame supports a wider range of edits, including changes to spatial layout. Moreover, to further speed up editing, we introduce an edit-region head that identifies the regions to edit after the first denoising step, so that subsequent steps process only the tokens in those regions, and refine the editor by preference optimization on its own samples. Experiments demonstrate that F^2Edit achieves editing quality comparable to that of offline editing and, in streaming mode, runs end to end at 2.4 FPS on two A100 GPUs and 24 FPS on eight B200 GPUs.
