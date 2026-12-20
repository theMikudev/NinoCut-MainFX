---
name: mainfx-sapphire-etching
description: mainfx-sapphire-etching usage notes for the NinoCut MainFX suite.
---

# Etching

Use `com.themikudev.mainfx.sapphire_etching` for an etching/lithograph look built from two wavy sets of lines with luminance-driven thickness.

- Lines: `lines_frequency` (default 50, 0..500 cycles across the short side), `lines1_frequency` / `lines2_frequency` (0..10 multipliers), `lines_angle` (0) plus relative `lines1_angle` (+30) and `lines2_angle` (-20) in degrees. `lines_shift` is a vec2 in frame fractions; `lines_sharpness` (0..100, default 4) and `lines_add_width` (-1..1) set edge crispness and thickness.
- Tone and color: darker source areas produce thicker lines via `smooth_source` (0..100 frame fraction, 5-tap pre-blur of the source). `color1` is paper (default white), `color0` is ink (default black).
- Waviness: `wave_amp` (default 0.1 cycles) and `wave_frequency` (default 2 waves across the short side) bend both sets.
- Warp: `warp_amp` (default 0.04) displaces lines by smoothed source brightness; `warp_smooth` (default 0.044) softens that brightness field. Set `warp_amp` to 0 to skip its taps.
- Edges: `edges_scale` (default 0.5), `edges_threshold` (0.3), `edges_width` (0), `edges_sharpness` (3) add source edges as extra ink; set `edges_scale` to 0 to skip edge taps.
- `opacity`: `Normal` | `All Opaque` | `As Premult`. Optional mask: enable `use_mask` and pass `--effect-input mask=<image>` (white = etching, black = source; `mask_use` Luma|Alpha, `blur_mask` px sigma, `invert_mask`). Missing mask = effect everywhere.
- Presets: classic_etching, fine_lithograph, coarse_linocut, soft_drypoint, crossed_static, clean_print.
- Limits: 2 passes (mask + shader), at most 5 source taps for Smooth Source, 4 for Warp Smooth, 2 for Edges (each skipped at zero). Clean-room approximation of Sapphire's undocumented etcher.
- Example: `--effect-plugin com.themikudev.mainfx.sapphire_etching --effect-preset classic_etching`.
