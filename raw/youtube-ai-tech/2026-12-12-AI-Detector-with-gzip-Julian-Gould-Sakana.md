# I Built an AI Detector with gzip (Julian Gould, Sakana AI) #shorts

**Channel:** Machine Learning Street Talk
**Published:** 2026-12-12
**Source:** https://www.youtube.com/watch?v=h4Nv7EFk73U

## TL;DR
Compression distance is a surprisingly strong naive classifier. Gould built a "poor man's Pangram" for human vs AI text with gzip and reached nearly 90% accuracy on a large benchmark dataset. His line: compression is not all you need, but it is a lot of what you need.

## Key Takeaways
- Method: concatenate many examples per class, append the unknown text to each, compress, pick the class where the text compresses better (shared words and structure).
- Applied to human vs AI text: close to 90% on a big benchmark (his claim, unspecified dataset).

## Architecture & Optimization Mechanics
- Compression as a proxy for predictive modeling. Better compressor equals better predictor equals better classifier, which ties to epiplexity and loss-curve ideas (see Wilson short).
- Zero training, tiny compute baseline. Useful sanity check before any neural detector.

## Grounded Context (Web Enrichment)
The idea comes from "Low-Resource Text Classification: A Parameter-Free Classification Method with Compressors" (gzip plus kNN). Follow-up work (Opitz, arXiv 2307.15002) found reported kNN results were inflated by tie-breaking (up to about 9 accuracy points), that bag-of-words distances match or beat gzip, and that it is competitive mostly in few-shot settings. So a 90% detector figure should be treated as a baseline on one dataset, with no robustness evidence against paraphrasing or newer models.

## Real-World Application / Actionable Step
- Use gzip or zstd distance as a free baseline when evaluating any text classifier or router signal. If your neural model barely beats it, it is not learning much.
