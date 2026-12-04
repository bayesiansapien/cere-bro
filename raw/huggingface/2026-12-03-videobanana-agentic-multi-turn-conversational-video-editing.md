---
source: farmer/huggingface
farmed: 2026-12-04T05:05:26.127480+00:00
arxiv_id: 2611.35928
url: https://huggingface.co/papers/2611.35928
arxiv_url: https://arxiv.org/abs/2611.35928
date: 2026-12-03
---

# VideoBanana: Agentic Multi-Turn Conversational Video Editing

Video editing is often multi-turn and conversational. Within one session, a user gives instruction after instruction, and each result should reflect all of them so far. Each instruction depends on the conversation history, so it can revise or undo an earlier edit. Instruction-guided video editors, however, are built for a single request on the source video, and existing video editing benchmarks score each request on its own. We therefore introduce ChatVE-Bench, a benchmark of multi-turn, conversational video editing. Its 144 sessions of 5 to 8 turns add follow-up edits, revise earlier edits, undo any earlier step, and redo undone edits. Every turn is scored with a checklist built from the expected state of the session. On ChatVE-Bench, editors used turn-by-turn edit their own outputs again and again. After a few generations, their video quality falls, and so does the accuracy of new edits. They can undo only by issuing another edit, which often fails to restore what the undone edit replaced. We then propose VideoBanana, an agent that treats such editing as tracking the goal of the conversation over a tree of verifier-scored checkpoints. At every turn, it restates the full goal as atomic intents and chooses the entry video from any earlier checkpoint, so undo becomes backtracking and every output stays within a few generations of the source. It writes editor instructions for the intents that entry does not yet satisfy, executes them with a single-turn editing agent, and verifies the output against the goal. With the same editor, VideoBanana raises final-turn editing accuracy from 50.6 to 85.3 and content preservation from 60.3 to 76.2 over editing turn by turn. It undoes reliably and largely keeps video quality close to the source at every turn. We will release ChatVE-Bench, its evaluation code, and VideoBanana at https://github.com/taco-group/VideoBanana.
