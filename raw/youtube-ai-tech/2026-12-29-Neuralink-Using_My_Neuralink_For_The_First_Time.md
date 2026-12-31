# Using My Neuralink For The First Time

**Channel:** Neuralink
**Published:** 2026-12-29
**Source:** https://www.youtube.com/watch?v=fkDeikJClPI

## TL;DR
Jake, 36, diagnosed with ALS in 2022, describes Neuralink cursor control as intuitive and nearly effortless. Uses include laptop and phone communication and driving a powered wheelchair.

## Key Takeaways
- "Like riding a bike": no straining or intense focus, per the user.
- Scope goes beyond the cursor to wheelchair control, which raises the safety bar considerably.
- Value is restored agency in a progressive disease.
- No performance, error rate or safety data is given.

## Architecture & Optimization Mechanics
- No decoder or hardware details are disclosed.
- Wheelchair control implies a safety-critical closed loop where tail latency and false activations matter more than average accuracy.

## Grounded Context (Web Enrichment)
Secondary reporting says Neuralink announced [more than 30 implant recipients](https://geekblog.net/tech-news/neuralink-telepathy-trial-how-to-apply-fda-link-pivotal-study/) by late November 2026 and an FDA-approved pivotal trial for people with ALS. I could not confirm that against a primary release, and found no independent information on this participant.

## Real-World Application / Actionable Step
- For any model that drives actions: gate on confidence, and measure p99 latency and false-trigger rate, not only mean accuracy.

Related: [cursor control clip](2026-12-28-Neuralink-Telepathic_Cursor_Control__Neuralink.md)
