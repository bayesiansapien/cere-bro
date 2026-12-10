# Why AI Traces Trigger False Trust | Subbarao Kambhampati #shorts

**Channel:** Machine Learning Street Talk
**Published:** 2026-12-09
**Source:** https://www.youtube.com/watch?v=bWaBdFvc794

## TL;DR
Humans over trust an answer accompanied by long working (friend two with 7.937 and pages of steps) versus a bare number (friend one with 6.7), even when the working is unrelated to the answer. Showing raw reasoning traces exploits this cognitive flaw. If users need justification, produce a separate faithful explanation.

## Key Takeaways
- Long traces act as a credibility signal regardless of correctness.
- Traces are optimized to help the model, with no meaning guaranteed to the user.
- Fix: provide an explicit explanation of why the answer is right, not the unfiltered trace.

## Architecture & Optimization Mechanics
- Product design: expose a verifier-checked justification (or a check the user can run) rather than raw chain of thought.
- For routing: trace length is a poor confidence proxy. Do not use "longer reasoning" as a quality signal when deciding to accept a cheap model's output.

## Grounded Context (Web Enrichment)
Consistent with the group's arXiv 2504.09762 argument that anthropomorphizing intermediate tokens creates false confidence, and with 2505.13775, where corrupted traces still yielded comparable accuracy. Evidence is from small model experiments, and the friend analogy is an illustration, not a measured human study. I found no cited user study in these sources that quantifies the effect on users of showing traces.

## Real-World Application / Actionable Step
- In router or cascade evaluation, calibrate confidence with verifiers or consistency checks, not trace length or fluency.
- When building tools for others, show verified evidence or checkable steps, and hide or collapse raw traces by default.
