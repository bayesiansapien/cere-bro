# One short instruction trims coding agents' extra work

**Date:** 2026-12-08
**Links:** [Paper](https://arxiv.org/abs/2612.04613)

## TL;DR

Patches near the size of the real fix solve 59.6% of tasks. Patches over ten times that size solve 34.8%. Coding agents add tests, docs, error handling and refactors nobody asked for. That extra code costs tokens and review time.

**What's the core novelty?**
A score for over-engineering, and a short system prompt line asking for the minimal change.

**Key takeaways**
- The instruction cut the over-engineering score by 40% on average, with 13 of 14 models improving.
- Input tokens fell for 13 of 14 models, by up to 42%.
- Solve rate did not change significantly.

**Gaps in the study**
Much of the saving is unrequested test code. Excluding test files, the cut is 14%.

**Industrial implication**
A free change to try in your own instruction files today. It pairs with HarnessTax (12-05, which found harness choice moves cost far more than success).

## Relation to prior wiki

- Pairs with [HarnessTax](2026-12-05-harnesstax.md) (12-05, harness choice changes cost more than success).
- Concept page: [agent harness engineering](agent-harness-engineering.md).

## Raw source

- [2026-12-08-000348-dair-academy.md](../../raw/dair/2026-12-08-000348-dair-academy.md)
