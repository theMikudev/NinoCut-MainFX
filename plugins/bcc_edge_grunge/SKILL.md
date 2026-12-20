---
name: mainfx-bcc-edge-grunge
description: mainfx-bcc-edge-grunge usage notes for the NinoCut MainFX suite.
---

# BCC Edge Grunge

Use `com.themikudev.mainfx.bcc_edge_grunge` to burn, erode, glow and vanish stylized titles and alpha objects, with an optional matte input.

- Effect Controls: `burn_width` (0..64 px, default 12), `conform_alpha` (default true), `disappearing_edge` (default true), `fade_width` (0..100%, default 30), `color_1`..`color_4` (outer #1a0d07 -> #ff5a14 -> #ffd36b -> inner #fff4d6), `color_blend` (0..100%, default 70), `burn_progression` (0..100%, default 0; 100 vanishes alpha/glow when Disappearing Edge is on), `texture_amount` (0..100%, default 45), `texture_grain_size` (0.5..64 px, default 8), `burn_intensity` (0..100%, default 100), `layer_border_options` (Repeat, Mirror, Transparent default, Opaque), `add_original` (0..100%, default 25), `use_matte` (default false).
- Erosion radius: `R = max(1, burn_width + burn_progression/100 * 1.25 * hypot(width, height))`; 5-tap alpha cross at distance R, roughened by `nb_eff = clamp(nb_min + (fbm2(x/gs+3.17, y/gs+7.41, 13.7, 2)-0.5)*1.4*texture_amount/100, 0, 1)`. Burn bands by `bt = 1 - burn`.
- Glow Group: `avoid_clipping` (default true), `view` (Output default, Glow, Threshold, Threshold w Boost + Desat), `glow_intensity` (0..400%), `glow_color` (default #ffffff), `glow_radius` (0..64 px, default 12), `glow_desaturation`, `glow_from_alpha` (default true), `glow_threshold` (0..95%, default 30), `glow_under_source` (0 = over, 100 = under, default 100), `source_opacity`, `apply_mode` (Normal default, Add, Multiply, Screen, Overlay, Soft Light, Hard Light, Darken, Lighten, Difference), `apply_mix`, `mix_with_original`.
- Optional input `matte` (role matte, not required): white = full grunge, black = untouched; pass with `--effect-input matte=<image>` and set `use_matte` true. If absent it samples 0 and bypasses the effect.
- Presets: `classic_burn`, `ember_title`, `vanish`, `frost_erode`, `video_edges`, `glow_only`, `soft_fade`.
- Fuel: 4 passes + shader. `grunge`: 5 alpha taps + current RGB + fixed-cost 2-octave fbm2 (+1 matte tap when Use Matte); `glow_prep`: 4 pass reads; `glow_h`/`glow_v`: 3-tap bilinear kernels each (early-out at radius < 0.5 px). No CLI render fuel benchmark was run in this wave. See README for approximations (5-tap cross instead of distance transform, simple glow, Use Matte).
- Output: premultiplied RGBA8 at source dimensions; title-oriented. Clean-room approximation, not pixel-identical to Continuum.
