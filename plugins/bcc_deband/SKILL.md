---
name: mainfx-bcc-deband
description: mainfx-bcc-deband usage notes for the NinoCut MainFX suite.
---

# BCC+ DeBand

Use `com.themikudev.mainfx.bcc_deband` to reduce banding in 8-bit gradients (skies, backdrops, soft lights) while keeping edges. It blends an edge-preserving 2-tap vertical smooth (center + 2 px below neighbor, L1 tolerance 0.18) with the source and adds deterministic low-discrepancy dither to break RGBA8 quantization steps.

## Key parameters
- `strength` 0..100% (default 50): blend toward the edge-preserving smoothed RGB and scales dither (peak-to-peak 1.5 LSB at 100). 0 = neutral early-out.
- `gpu_rendering` is a documented no-op for NinoCut WASM.

## Presets
`subtle_cleanup` (20), `standard_deband` (50), `strong_smooth` (80), `maximum_smooth` (100), `broadcast_sky` (65), `dark_gradient` (35).

## Notes
- Single pass, 1 nearest neighbor tap (3 input samples) plus center channels, no extra inputs, source-sized RGBA8, alpha preserved.
- Verified at 64×64 for default + all presets, and maximum_smooth passes 512×512, 720×720 and 1080×1080. Larger multi-tap or bilinear kernels exhaust the SDK 1.8.0 fuel budget at HD sizes; this compact kernel was chosen deliberately to fit 1080p.
- Dither is the primary anti-banding mechanism; vertical smoothing softens horizontal contour bands, with a slight downward bias only at very high Strength. Keep Strength moderate (20–60) on detailed footage.
- Algorithm and numeric choices are clean-room approximations because the docs list only Strength and GPU Rendering.
