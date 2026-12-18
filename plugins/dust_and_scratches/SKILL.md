---
name: mainfx-dust-and-scratches
description: mainfx-dust-and-scratches usage notes for the NinoCut MainFX suite.
---

# Dust & Scratches

Use `com.themikudev.mainfx.dust_and_scratches` to remove dust specks, noise and scratch defects. `radius` 0..10 px (default 2) sets the 5x5 25-tap search grid spanning -radius..+radius (spatial Gaussian sigma = radius/2); `threshold` 0..1 (default 0.05) is the allowed max straight-RGBA difference to the center. Neighbors within threshold are averaged; pixels differing beyond threshold are replaced by their compatible neighbors (or the mean of all neighbors if the center is an isolated outlier). Radius 0 is identity; threshold 1 behaves like a Gaussian blur. After Effects documents only Radius and Threshold (no Operation/Mode control). Presets: default_cleanup, fine_dust, dust_and_scratches, heavy_scratches, soft_grain, wide_cleanup, cap_radius_max, zero_threshold, high_threshold_blur.
