---
source: farmer/huggingface
farmed: 2026-12-05T06:06:37.830273+00:00
arxiv_id: 2612.05462
url: https://huggingface.co/papers/2612.05462
arxiv_url: https://arxiv.org/abs/2612.05462
date: 2026-12-04
---

# A Ground-Truth Lab Dataset for Testing How TLS Scanners Report ML-KEM Key Exchange

Organisations migrating to post-quantum cryptography use TLS scanners to check whether their servers negotiate hybrid or post-quantum key exchange, but the scanners are rarely tested against servers whose behaviour is known. We present a small regression dataset: twelve lab endpoints (nginx with OpenSSL 3.5) whose behaviour labels were confirmed by two capture parsers and, where possible, two client implementations across six recorded runs (1,764 handshakes). We scored four open-source scanners in default invocation (sslscan 2.2.3, testssl.sh 3.2.5, SSLyze 6.1.0, pqaudit 0.2.0). After a disclosed scored pilot, the primary output mappings were frozen before the primary scored output was read, and all 27,387 TCP port 443 connections the scanners made in this primary experiment were captured; in a separate comparison, SSLyze 6.3.1 gave the same mapped answers as 6.1.0. On the capability and version questions, sslscan and testssl.sh gave no wrong scored answer; SSLyze 6.x does not test for ML-KEM groups, as its 7.0.0 release notes indicate; no scanner gave a false-positive answer on hybrid or pure ML-KEM support; pqaudit 0.2.0 could not complete certificate validation against the lab's private certificate authority. The captured traffic exposed malformed ClientHellos in sslscan and testssl.sh, both since fixed upstream. Rerunning the lab on sslscan 2.2.4 and pinned development snapshots of testssl.sh and SSLyze confirmed both fixes, and the tested SSLyze snapshot correctly answered the nine strict-policy cells on which SSLyze 6.1.0 and 6.3.1 had omitted ML-KEM groups; pqaudit 0.3.0, with and without its new CA option, gave 18 correct, 2 wrong and 16 abstained answers on the four accuracy questions, plus 12 descriptive-only cells. Data, code and evidence are released for byte-for-byte replay. The dataset is narrower than existing benchmarks and claims no priority.
