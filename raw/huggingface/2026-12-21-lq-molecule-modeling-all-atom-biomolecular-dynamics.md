---
source: farmer/huggingface
farmed: 2026-12-22T10:34:23.572028+05:30
arxiv_id: 2612.11317
url: https://huggingface.co/papers/2612.11317
arxiv_url: https://arxiv.org/abs/2612.11317
date: 2026-12-21
---

# LQ-Molecule: Modeling all-atom biomolecular dynamics

Advances in biomolecular structure prediction have transformed structural biology, yet understanding the finite-temperature dynamics underlying molecular recognition, conformational transitions and biological function remains a central challenge. Here we introduce LQ-Molecule, a non-Markovian generative model of all-atom dynamics for proteins, non-covalent protein-ligand complexes and nucleic acids. Inspired by the history dependence arising from integrating out solvent degrees of freedom, LQ-Molecule incorporates a multiscale memory mechanism into a dual-track spatiotemporal diffusion architecture. Trained on explicit-solvent solute trajectories, LQ-Molecule generates multi-hundred-nanosecond trajectories from a single structure (without external equilibration or user-supplied multiple sequence alignments) or from multi-lag conformations. Across five matched benchmarks (262 systems), LQ-Molecule achieves state-of-the-art overall performance in conformational distributions, temporal correlations and local geometry relative to leading trajectory, sampling and structure-prediction models. In a single-GPU benchmark spanning 22 models, LQ-Molecule achieves over 100-fold acceleration relative to explicit-solvent enhanced sampling. Generated ensembles also improve agreement with experimental observables over static structures. Beyond forward simulation, unified temporal conditioning enables collective-variable-free transition-pathway generation, sparse trajectory reconstruction and velocity-free retrodiction. Applications to cryptic pockets, transient intermediates, binding kinetics and mutation-dependent functional responses connect biomolecular dynamics with biological function.
