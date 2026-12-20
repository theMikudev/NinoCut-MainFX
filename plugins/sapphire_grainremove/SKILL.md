---
name: mainfx-sapphire-grainremove
description: mainfx-sapphire-grainremove usage notes for the NinoCut MainFX suite.
---

# GrainRemove

Use `com.themikudev.mainfx.sapphire_grainremove` (GrainRemove) to smooth noise and grain while keeping edges: an edge map is retained and non-edge regions are smoothed in YCbCr with separate luma/chroma strength.

- Smoothing: `smooth` (default 0.088; radius = 0.5*smooth*min(w,h), mix scaling; 0 skips taps), `smooth_luma` (default 0.5), `smooth_chroma` (default 1). Luma mix = clamp(smooth*smooth_luma*2,0,1), chroma mix = clamp(smooth*smooth_chroma*2,0,1), both reduced by retained edges.
- Edges: `edges_width` (default 0.0224; probe distance), `edges_scale` (default 0.25; retention strength), `edges_threshold` (default 0.3; subtracted from gradient and used as range-gate tolerance). `show` = Result (default) | Edges (opaque grayscale retained-edge preview).
- Optional input: `mask` (`--effect-input mask=<image>`; white = smoothed result, black = source; `mask_use` Luma/Alpha, `invert_mask`). `blur_mask` is parity-only.
- Presets: gentle_denoise, strong_chroma_clean, luma_preserve, edges_preview, heavy_smooth, speckle_clean.
- Fuel/limits: single shader, 4 luma edge probes + 9 fixed nearest taps, early-outs for Show: Edges and Smooth 0. Clean-room approximations: luma-only edge map, compact 9-tap smoother, Blur Mask parity-only.
