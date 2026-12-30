---
source: farmer/huggingface
farmed: 2026-12-31T01:14:01+05:30
arxiv_id: 2612.38874
url: https://huggingface.co/papers/2612.38874
arxiv_url: https://arxiv.org/abs/2612.38874
date: 2026-12-29
---

# Unsupervised Joint Segmentation and Decipherment of Substitution Ciphers

Historical archives preserve thousands of diplomatic and personal letters written in substitution ciphers, and many remain unread. Automated decipherment is hard when the ciphertext has no boundaries between cipher elements. It gets harder when one cipher element can stand for more than one letter, several cipher elements can stand for the same letters (homophones), and others stand for no letters at all (nulls and word breaks). Existing tools generally expect segmented ciphertext. We present an unsupervised method based on regularized expectation-maximization (EM) that infers the boundaries and the key jointly, using only the ciphertext and a general reference corpus in the candidate language. On seven unsegmented historical ciphers with known ground truth, our method on average outperforms the existing methods we test. When the ciphertext is segmented and each cipher element stands for just one letter, existing tools can still lead. On a previously undeciphered letter of Cosimo I de' Medici without a surviving key, our method recovers readable Italian that matches historical accounts. We also release a web interface and plan to release an open-source library.
