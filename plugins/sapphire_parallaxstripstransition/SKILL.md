---
name: mainfx-sapphire-sapphire-parallaxstripstransition
description: mainfx-sapphire-sapphire-parallaxstripstransition usage notes for the NinoCut MainFX suite.
---

# ParallaxStripsTransition

Use `com.themikudev.mainfx.sapphire_parallaxstripstransition` for a two-input parallax glass-strip transition with rectangular refracting strips or growing linear reveal strips. Required image input: `--effect-input to=<image>` (source = outgoing clip, `to` = incoming clip).

## Key controls

- `progress` 0..1 (default 0.5); exact early-outs at effective 0 (source) and 1 (`to`). `transition_dir` Transition Off to Bg / Transition On from Bg; `auto_trans=true` uses frame/(duration*fps-1).
- Mode: `mode` Rectangular Strips (default) / Linear Strips. `n_strips` 1..1000 (50); `size` 0.01..4 (0.35); `rel_height` 0.001..4 (0.3); `size_vary` vec2 (default [0.1,0.1]); `angle` -360..360 (Rectangular); `depth` 0..8 (2).
- Motion: `strip_speed` -8..8 (0.4), `strip_speed_vary` 0..4 (0), `shift_amount` -8..8 (0.6), `shift_vary` 0..4 (0), `all_strips_shift` vec2, `z_dist` 0.001..16 (1). Timing: `dissolve_speed` 1..10 (3), `slow_fade` 0..2 (0.9, Rectangular), `slow_grow` 0..2 (0.9).
- Sampling/diagnostics: `show` Result (default) / Strips Over Source / Strips Over Black; `wrap` No/Tile/Reflect (default); `seed` 0..1000 (0.123); `flip_tiles` bool.
- Use linear_reveal for a clean growing-column reveal, dense_glass or tilted_sweep for refractive glass strips, and either Show preset to inspect strip coverage before animating.

## Presets

- `classic_parallax`: Documented defaults at 50%: Rectangular Strips, N Strips 50, Size 0.35, Rel Height 0.3, Size Vary [0.1,0.1], Depth 2, Dissolve Speed 3, Reflect wrap.
- `linear_reveal`: Linear Strips: 28 full-height columns grow from the center line to reveal the incoming clip with slow grow 1.2.
- `dense_glass`: Many small refractive strips (N 180, Size 0.28, Rel Height 0.45) with strong refraction shift and deep parallax.
- `tilted_sweep`: Tilted 28-degree strips sweeping left-to-right with vertical height variation, fast dissolve and tiled wrap.
- `linear_show_strips`: Diagnostic view: Strips Over Black with 16 growing Linear columns at 40%.
- `rect_show_source`: Diagnostic view: 40 horizontal glass strips shown as gray boxes over source at 35%.
- `slow_dissolve_strip_shift`: Slow 1.25-speed base dissolve, dense random strips moved by All Strips Shift [0.4,-0.2], Strip Speed Vary 2.2 and Slow Fade 2.
- `reverse_linear`: Reverse transition (Transition On from Bg) at Progress 0.25 -> effective 0.75, Linear Strips 40 columns with randomized boundaries and tiled wrap.

## Clean-room limits and fuel

- Sapphire documents controls and defaults but not internal formulas. The hash-grid strip placement, 3x3 candidate search, depth hashing, cell-relative Size/Rel Height remapping (instead of raw image widths), linear column growth, visibility envelope and refraction/zoom equations are clean-room NinoCut choices.
- Size and Rel Height are remapped relative to strip cell dimensions so that the 3x3 search always finds every overlapping rectangular strip while keeping fuel bounded; the vendor describes Size in image-widths and allows N up to 1000 randomly placed strips. Rectangular strips display at least N grid cells, not exactly N if N is not divisible by nx.
- Linear strips are always vertical, full-height-grown columns partitioned across x; Angle, All Strips Shift, Strip Speed, Strip Speed Vary and Slow Fade apply only to Rectangular mode. Show modes display gray previews only on intermediate frames.
- The documented Flip Tiles checkbox is approximated by flipping the across-strip sampling coordinate (or Linear to-sample vertical axis) on strips with hash >= 0.5 when enabled. Ensure Full Coverage is not a manifest button; increase N Strips, or use Linear mode, for coverage.
- The documented ranges for Size, Rel Height, Angle, Strip Speed, Shift Amount and Seed are 0 or greater/any; NinoCut bounds them (Size 0.01..4, Rel Height 0.001..4, Angle -360..360, Depth 0..8, Strip Speed -8..8, Speed Vary 0..4, Shift Amount -8..8, Shift Vary 0..4, All Strips Shift components -4..4, Z Dist 0.001..16, Slow Fade/Grow 0..2, Seed 0..1000, N Strips 1..1000).
- Sapphire shared controls (Mocha mask/tracking, OCIO color management, Load/Save Preset, host motion blur, effect camera) are not exposed. All sampling is nearest (filter 0).
- Single pass, no buffers/state, nearest sampling only. Rectangular mode checks 3x3 candidate cells (9 hashes of 6 hash2 values each) per pixel, then reads 8 nearest frame channels for the base and, only when covered and Show=Result, up to 8 more for strip refraction = at most 16 image reads per pixel. Linear mode reads 4 base channels plus, inside open strips, 4 target channels = at most 8 reads. No loops beyond the 3x3 cell search (9 candidates). Host fuel = `min(2,000,000,000, 200,000,000 + width*height*1024)` in SDK 1.8.0; no manifest override.
- Example: `--effect-plugin com.themikudev.mainfx.sapphire_parallaxstripstransition --effect-preset classic_parallax --effect-input to=shot2.png`.
