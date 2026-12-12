---
source: farmer/huggingface
farmed: 2026-12-12T17:23:57.767700+00:00
arxiv_id: 2612.16034
url: https://huggingface.co/papers/2612.16034
arxiv_url: https://arxiv.org/abs/2612.16034
date: 2026-12-11
---

# GitHubAD: A Full-History Test Collection for Tracing Vulnerabilities to Their Fixing Commits

Patch tracing ranks the commits of a software repository to find the commit that fixes a disclosed vulnerability, identified by its Common Vulnerabilities and Exposures (CVE) number. Security tools need this commit to decide whether a software version contains the fix, yet most GitHub security advisories do not link it. Released collections keep only fixing commits or a sample of candidates. None holds the full history of its repositories. We present GitHubAD, a test collection that freezes the default-branch history of the 2,816 repositories of 8,401 CVEs. It releases vectors for 15,394,045 commits, keyword scores, a candidate shortlist per CVE, six archived runs, and corpus audits. With these files, methods can be compared on identical inputs without cloning a repository or encoding a commit. A human label check of 218 CVE-commit pairs estimates that 92.28% of recorded fix commits fix their CVE. On all 8,401 CVEs, the state-of-the-art PatchHolmes method ranks a recorded fix first for 64.27% of CVEs, although its first-phase shortlist holds one for 93.86%. Five of the six runs also fail more often in repositories with more than 5,000 commits, the long histories that capped collections shorten. Data and code are available at https://doi.org/10.5281/zenodo.23753278.
