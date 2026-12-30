---
source: farmer/huggingface
farmed: 2026-12-31T01:14:01+05:30
arxiv_id: 2612.44391
url: https://huggingface.co/papers/2612.44391
arxiv_url: https://arxiv.org/abs/2612.44391
date: 2026-12-29
---

# Codar-DNA-Bench: systematic evaluation of DNA language models on homologous and repetitive regions of the human genome

Background: Assigning a variant to a gene copy may depend on a few distinguishing bases. Benchmarks of gene function and regulatory activity rarely test whether DNA language models can locate each copy and identify those differences.
  Results: We developed Codar-DNA-Bench with 555 controlled items spanning paralog discrimination, copy localization, rearrangements, haplotype recombination and tandem repeats in human DNA. Six DNA language models with fixed decoders scored 9.41-42.42 out of 100 overall, compared with 82.52 for task-specific algorithms. The best-performing pretrained DNA model, GENERator-3B, distinguished paralogous sequences from controls (AUROC 0.853), whereas the Evo 2 models detected few of the nucleotide differences between copies (mean recall 0.129 and 0.102). None of the models recovered all copy boundaries exactly in any of 100 windows. Alignment did so in 81. After decoder calibration, Evo 2 40B scored 4.18 points below Evo 2 7B (95% confidence interval for 40B minus 7B [-6.49, -1.82]). PEFT LoRA increased Original All-5 from 41.49 to 46.88 for Evo 2 7B. In exploratory comparisons under mixed output budgets, some general-purpose models scored highly on individual tasks. Fixed flanks allowed a length-only rule to locate repeats. For 38 of 100 simulated offspring, multiple histories yielded the same sequence before noise was added.
  Conclusions: Recognizing related sequences did not ensure accurate localization or variant calling. Codar-DNA-Bench measures these capabilities separately and identifies cases in which the sequence cannot uniquely determine the answer.
