---
source: farmer/huggingface
farmed: 2026-12-02T12:00:31.656289+00:00
arxiv_id: 2611.38505
url: https://huggingface.co/papers/2611.38505
arxiv_url: https://arxiv.org/abs/2611.38505
date: 2026-12-01
---

# RxnPFN: Towards Universal Training-free Prediction of Reaction Properties from Enantioselectivity to Yield

Choosing a chiral catalyst for a new substrate is usually an exercise in analogy. Each measurement costs a synthesis and chiral analysis, so a screen rarely yields more than a few dozen enantioselectivities before a decision is needed, while the literature records thousands of related reactions that cannot be weighed quantitatively. We introduce RxnPFN to make that comparison explicit. Each reaction is encoded by component chemical roles and bonds broken and formed, and a frozen pretrained tabular network reads these descriptions alongside measured context outcomes, returning predictions in seconds with fixed weights. On 15,226 published asymmetric reactions, RxnPFN reaches pooled test R^2=0.856, against 0.814 for the best tree ensemble on the same inputs and 0.816 for the same network on a standard descriptor, assigning the favoured enantiomer correctly in 96.9\% of hydrogenations. In olefin hydrogenation, the recorded substrate-to-product stereochemical change encodes the observed enantiomer, whereas without product stereochemistry the chiral catalyst and substrate still predict the favoured enantiomer in 90\% of reactions, while ligand, metal and transformation govern selectivity magnitude. New campaigns enter by adding measurements rather than retraining: four reactions from a withheld study cut its prediction error by two thirds. The same frozen network predicts ketone-reduction conversion, oxidation yield, selectivity in cobalt hydrogenation and Sadphos Heck reactions, and Buchwald--Hartwig yield. Although accuracy tracks precedent proximity and declines when whole ligand families, scaffolds or publications are withheld, RxnPFN turns the growing literature record into a fast, training-free framework for quantitative reaction prediction and rapid catalyst adaptation.
