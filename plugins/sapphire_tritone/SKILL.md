---
name: mainfx-sapphire-tritone
description: mainfx-sapphire-tritone usage notes for the NinoCut MainFX suite.
---

# TriTone

Use `com.themikudev.mainfx.sapphire_tritone` (TriTone, clean-room remake of Boris FX Sapphire 2027 Adjust > TriTone) to recolor an image with three colors driven by source brightness.

- Colors: `color0` (dark, default [0,0,0]), `color1` (mid, [0.5,0.5,0.5]), `color2` (bright, [1,1,1]).
- Stops: `color0_at_bright` 0, `color1_at_bright` 0.5, `color2_at_bright` 1 (slider bounds -4..4, sorted internally).
- Softness: `softness` (1, 0.001..100) with scales `softness_01` and `softness_12` (1 each, 0.001..100). Lower = sharper contours/more solid color regions; higher = broader transitions. Segment softness = softness * scale.
- Brightness = Rec.709 luminance of straight RGB. Segment weight = 0.5 + 0.5*sign(v)*abs(v)^(1/s) with v = 2*smoothstep(0,1,u)-1.
- Composite: `mix_with_source` (0..1, default 0; 1 = original source).
- Mask: optional `mask` input via `--effect-input mask=<image>`, enabled only when `use_mask` is true (default false because absent inputs read 0). `mask_use` = Luma (default) or Alpha, `blur_mask` (Gaussian sigma px, default 0.05), `invert_mask` (default false). White mask = effect result, black = source.
- Presets: `documented_default`, `sepia`, `teal_orange`, `cold_bleach`, `neon_tritone`, `soft_pastel`, `sharp_poster`, `half_mix`.
- Alpha is preserved; output is premultiplied RGBA8 with same dimensions.
