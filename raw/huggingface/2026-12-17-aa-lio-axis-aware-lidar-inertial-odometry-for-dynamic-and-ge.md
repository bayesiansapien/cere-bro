---
source: farmer/huggingface
farmed: 2026-12-18T13:46:50.163225+05:30
arxiv_id: 2612.26110
url: https://huggingface.co/papers/2612.26110
arxiv_url: https://arxiv.org/abs/2612.26110
date: 2026-12-17
---

# AA-LIO: Axis-Aware LiDAR-Inertial Odometry for Dynamic and Geometrically Degenerate Road Tunnels

In GNSS-denied road tunnels, LiDAR-Inertial Odometry (LIO) faces high vehicle speeds, severe geometric degeneracy along the tunnel extension direction, and dense dynamic traffic, which often cause significant drift and altitude divergence in existing methods. To address these challenges, we propose AA-LIO, an axis-aware LIO system for dynamic and geometrically degenerate road tunnels. Built upon a bump-image-enhanced voxel map and its intensity extension, AA-LIO employs a lightweight online tunnel detector to activate an axis-aware branch upon entering a tunnel. Specifically, we first estimate a local circular-arc tunnel axis from a single scan using a trajectory-derived slope plane. Each scan is then projected along this curved axis onto a tunnel cross-section to filter dynamic traffic within a single frame. On the resulting static point cloud, geometric residuals are grouped into axial and non-axial subsets relative to the local axis and normalized under total-weight conservation, strengthening sparse static axial constraints. Finally, a 4-DoF gravity-preserving projection is integrated into a tightly-coupled factor graph to prevent degenerate LiDAR observations from perturbing roll and pitch, suppressing long-range altitude drift. We evaluate AA-LIO against nine state-of-the-art methods on 17 real-world road tunnel sequences from GEODE (3 sequences) and HK-MEMS (14 sequences). AA-LIO achieves the highest accuracy on all sequences, with 20.27-70.70 m 3D APE RMSE on GEODE, and 24.28 m mean 2D APE RMSE with 4.35-21.98 m altitude RMSE on HK-MEMS. Ablation and cross-tunnel experiments further validate the effectiveness and generalization of each module, while the full pipeline runs in real time on a CPU alone at 9.25 ms (GEODE) and 17.62 ms (HK-MEMS) per frame. The code is publicly available at https://github.com/yandanshu/AA-LIO.git.
