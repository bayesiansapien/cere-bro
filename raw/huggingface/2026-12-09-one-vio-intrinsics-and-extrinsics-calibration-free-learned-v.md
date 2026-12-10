---
source: farmer/huggingface
farmed: 2026-12-10T10:48:47.507447+05:30
arxiv_id: 2612.12068
url: https://huggingface.co/papers/2612.12068
arxiv_url: https://arxiv.org/abs/2612.12068
date: 2026-12-09
---

# One-VIO: Intrinsics and Extrinsics Calibration-Free Learned Visual-Inertial Odometry for Any Lens

Visual-inertial odometry requires the camera intrinsics and the extrinsics to an inertial measurement unit (IMU), which are often unknown or outdated. Learned odometry usually assumes a calibrated pinhole camera, and classical systems need initial values for both. We present One-VIO, a learned visual-inertial odometry that starts without intrinsics or extrinsics and estimates them online, for any lens. It tracks the unrectified images through one camera model valid beyond 180 degrees. A lens prior learned from over ten thousand real lens calibrations reduces the ambiguity between focal length and distortion. Since the camera and the IMU rotate by the same angle, the gyroscope constrains the focal length before the camera-IMU rotation is known. An inertial back-end then estimates the rotation, lever arm, and time offset from identity. With the official calibration, One-VIO is as accurate as the best visual-inertial systems on most of the seven datasets and fails on fewer sequences than any of them. Without calibration, it tracks more than twice as many held-out sequences as the best of them and ranks among the most accurate even against systems given the official calibration. Code, lens prior, training renders, and benchmark will be released at https://rvp-group.github.io/one-vio/.
