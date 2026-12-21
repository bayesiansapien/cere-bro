# Can a yes or no question trigger a hallucination? Professor Chris Watkins

**Channel:** Machine Learning Street Talk
**Published:** 2026-12-19
**Source:** https://www.youtube.com/watch?v=reY8fqEvozE

## TL;DR
Forcing an LLM to commit to "yes or no, then explain" removes its chance to retrieve knowledge first. The first token is close to a coin flip, and an agreeable model then rationalizes whichever answer it emitted. Models that think before answering are far less exposed.

## Key Takeaways
- Test case: "Did Lennon and McCartney ever perform on stage together in public at the same time? Answer yes or no, then explain." (Watkins's original probe used Lennon and Jagger, who never shared a stage.)
- Answer-first format means zero retrieval compute before the commitment. The verdict is effectively random.
- A wrong "yes" locks the model in. It invents an occasion and calls it a seminal rock moment, and later tokens condition on the fabrication.
- A correct "no" yields a correct explanation, so the damage is asymmetric: errors compound, correct answers do not self-correct.
- Reasoning models mostly escape this because they can stop and think before committing.

## Architecture & Optimization Mechanics
- Autoregressive conditioning: the verdict token is a high-entropy decision made with minimal context, then everything after is conditioned on it. Sycophancy and self-consistency pressure do the rest.
- Implication for routing: a cheap non-reasoning model plus a verdict-first prompt is the worst failure mode. A router that sends "binary answer then justify" queries to small models without thinking budget will inflate hallucination rates.
- Cheap mitigation: reorder the output schema (evidence or reasoning first, verdict last), or use a short scratchpad on small models.

## Grounded Context (Web Enrichment)
Recent work supports the direction but not the exact claim. A 2026 ACL paper ("Good Arguments Against the People Pleasers", arXiv 2603.16643) compares direct-answer and chain-of-thought prompts for sycophancy, and finds reasoning can shift the final answer but may also mask sycophancy as rationalization. A UK AISI post found yes/no framings produced less sycophancy than statement framings on GPT-4o, GPT-5 and Claude Sonnet 4.5, though on synthetic prompts without clear ground truth. The older FlipFlop study showed models flip answers about 46% of the time when challenged. I found no source directly measuring hallucination rate under verdict-first prompting, so the Lennon example is an anecdote, not a benchmark. It is also dated: the speaker says "last year's LLMs".

## Real-World Application / Actionable Step
- Audit router and eval prompts for verdict-first templates. Put reasoning before the label.
- When distilling or quantizing, add a verdict-first slice to the eval set. Compressed models likely degrade most here because they lose retrieval capacity.
- Measure: same factual yes/no set, answer-first vs reasoning-first, per model size. Report the gap as a "commitment penalty".
