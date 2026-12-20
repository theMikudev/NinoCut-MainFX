---
name: mainfx-bcc-composite
description: mainfx-bcc-composite usage notes for the NinoCut MainFX suite.
---

# BCC+ Composite

Use `com.themikudev.mainfx.bcc_composite` (clean-room BCC+ Composite) to composite foreground `source` over an optional `background` through a matte with foreground/edge grading, edge blending and drop shadow.

- **Inputs:** `background` (role background, optional, RGBA8 premultiplied; missing = transparent black), `matte` (role matte, optional; used when `matte_input = Matte Input`, channel from `matte_use`). Supply via `--effect-input background=bg.png --effect-input matte=m.png`.
- **Effect controls:** `view` (Output, Matte, Edge Matte), `opacity` 0..100% (default 100).
- **Color Correct Group:** `hue` -180..180, `saturation` -100..100, `brightness` -100..100 (+b/200), `contrast` -100..100, `gamma` -100..100 (positive lightens), `temperature` -100..100, `cyan_magenta` -100..100, `red`/`green`/`blue` -100..100 (additive /200). All default 0 (neutral).
- **Matte Group:** `matte_input` (Source Alpha default, Matte Input), `matte_use` (Alpha/Red/Green/Blue/Luminance), `invert_matte` (false), `shrink_grow` -10..10 px (5-tap cross max/min), `matte_blur` 0..50 px (5-tap cross), `black_clip`/`white_clip` 0..100%.
- **Drop Shadow Group:** `shadow_enable` (false), `shadow_color` (#000000), `shadow_opacity` 0..100% (50), `shadow_blur` 0..50 px (8), `shadow_offset` [x,y] px (default [6,6]).
- **Edge Group:** `edge_size` 0..50 px (default 0 = off; 5-tap max-min of matte*alpha), `edge_hue`, `edge_saturation`, `edge_brightness`, `edge_contrast`, `edge_gamma`, `edge_blur` 0..50 px, `edge_opacity` 0..100% (fades edge foreground back to background).
- **Formula summary:** matte passes -> blur -> morph -> foreground grade; edge band grade/blur mixed by edge matte; shift/blur shadow over background; premultiplied source-over output. See README for exact equations.
- **Clean-room limits:** vendor docs list 105 controls with no formulas/defaults; geometrics, crop, corner pin, grain, full blur and separate edge X/Y blur/temperature/CM/RGB are omitted. Defaults above are NinoCut choices.
- **Presets:** clean_comp, soft_matte_feather, drop_shadow, edge_warm_blend, edge_cool_fade, warm_grade, matte_view, edge_matte_view, inverted_soft_matte.
- **Fuel:** 2 passes + shader; 1/5 taps per pass pixel; extra 4-5 taps only when shrink/grow, edge, edge blur or shadow are active; views and zero-valued stages early-out. Output rgba8, same dimensions.
