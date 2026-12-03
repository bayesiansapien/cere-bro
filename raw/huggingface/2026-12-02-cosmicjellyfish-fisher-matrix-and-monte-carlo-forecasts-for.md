---
source: farmer/huggingface
farmed: 2026-12-03T10:37:00+05:30
arxiv_id: 2611.38546
url: https://huggingface.co/papers/2611.38546
arxiv_url: https://arxiv.org/abs/2611.38546
date: 2026-12-02
---

# cosmicjellyfish: Fisher-matrix and Monte Carlo forecasts for cosmological surveys in Python and JAX

cosmicjellyfish is a Python package for Fisher-matrix and Monte Carlo forecasts of cosmological surveys. It is the current version of cosmicfishpie, the Python successor of the CosmicFish code, and has been used in about ten publications since the Euclid forecast-validation programme. It computes the observables of photometric galaxy clustering and weak lensing, spectroscopic galaxy clustering, 21cm intensity mapping and the cosmic microwave background, and returns the expected parameter constraints either as a Fisher matrix or as a posterior obtained by nested sampling with Nautilus, both from a single configuration, so that going beyond the Gaussian approximation for a forecast, is only a matter of computing time. Theory predictions are supplied interchangeably by CAMB, CLASS, symbolic emulators, or jax-cosmo; derivatives come from four finite-difference schemes or from automatic differentiation with JAX. Both routes are validated against each other and against the reference MontePython Euclid likelihoods, and a public dashboard compares CAMB and CLASS forecasts for 25 validation cases. The survey specifications, solver settings, source revisions and chains behind every number quoted here are released following the FAIR principles (findable, accessible, interoperable and reusable). The change of name from cosmicfishpie to cosmicjellyfish was motivated by the transition to JAX and the availability of Monte Carlo methods.
