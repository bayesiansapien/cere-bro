---
source: farmer/huggingface
farmed: 2026-12-02T12:00:32.769568+00:00
arxiv_id: 2611.35051
url: https://huggingface.co/papers/2611.35051
arxiv_url: https://arxiv.org/abs/2611.35051
date: 2026-12-01
---

# Measuring Answer-Gate Selection in Multimodal Self-Training: Held-Out Accuracy on Generated Counting Tasks

Model-generated answers can expand multimodal training data but can also turn wrong answers into supervision. A gate is a complete rule for deciding which candidates enter an update; a checker is one model-based component of that rule. A gate can reject wrong answers while changing which examples enter training, so gate quality and update utility are separate measurements. We study this measurement problem by comparing six binary admission rules under a fixed proposer, learner, update recipe, one-epoch schedule, and 48-example budget on two program-generated counting tasks. Four fixed checkpoints score candidates; the three primary rules use five ranking seeds and three fitted seeds per set, while controls use the original ranking seed. Across five rankings of the three primary rules, the signed mean held-out-accuracy difference (InternVL 2B minus Self-check) was +6.6% on shape (descriptive range +2.2% to +12.3%) and +1.5% on color (range -2.1% to +8.1%). The corresponding Random minus Self-check differences were +2.3% on shape and -0.6% on color. These ranges summarize the five ranking-seed results. In an original-seed diagnostic with three fitted updates per target, replacing proposer targets with program targets yielded signed mean held-out-accuracy differences of +18.4% on shape and +8.6% on color for Self-check. The results show why answer admission, selected-target precision, and downstream update utility should be measured separately.
