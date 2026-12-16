---
source: farmer/huggingface
farmed: 2026-12-16T10:35:25+05:30
arxiv_id: 2612.19976
url: https://huggingface.co/papers/2612.19976
arxiv_url: https://arxiv.org/abs/2612.19976
date: 2026-12-15
---

# Valen-Decision-1.5 Technical Report

Valen-Decision-1.5 is an open family of five fast, non-deliberative (System One) multimodal decision models (0.8B--27B). Given text, images, or video, the models return probabilities for predicates, choices, and ordinal scores in one forward pass without decoding text. We adapt the block-bidirectional attention used in Base Labs' Mammoth-1 and Elephant-1 to process multiple questions over a shared state. In the same pass, an anchor-free head uses the visual grid to locate each referent without requiring candidate boxes.
  Across ten public tracks, mean negative log-likelihood and Brier score fall monotonically with model size. The 27B model leads five 27B-class peers on eight of nine shared tracks, scoring 82.8 on Decision Index Vision and 74.6 on Text. Its mean Brier score is 32--41\% lower across seven tracks.
  On BANKING77, a fixed validation threshold lets the 4B model route 76.1\% of held-out tickets with 1.85\% error among accepted cases. On 13 images, the 27B model localizes 27 of 30 referents at an intersection-over-union threshold of 0.75, yet assigns high confidence to all three misses. A paired 0.8B ablation also shows that bidirectional attention can hurt accuracy when dozens of questions share one state. We release all five models and JevalKit under Apache~2.0.
