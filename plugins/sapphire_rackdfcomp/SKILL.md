---
name: mainfx-sapphire_rackdfcomp
description: mainfx-sapphire_rackdfcomp usage notes for the NinoCut MainFX suite.
---

# RackDfComp

Use `com.themikudev.mainfx.sapphire_rackdfcomp` (RackDfComp) to composite a Foreground (current layer/source) over an optional Background (and optional Middle between them) while defocusing each layer by its own amount with a shared compact 5-tap (center + 4 ring) iris kernel.

- Inputs: optional `background` (clip under Foreground, default transparent black), `matte` (Foreground opacity; default uses Foreground alpha), `middle` (clip between Foreground and Background), `mid_matte` (Middle opacity). Pass with `--effect-input background=<image>` etc.
- Defocus: `defocus_foreground` 0..2 (0.088), `defocus_background` 0..2 (0), `defocus_middle` 0..2 (0). Radius = Defocus*0.5*min(w,h) px. 9 taps (center + 8 rotated iris-boundary taps), nearest sampling; Defocus 0 = single center tap.
- Iris: `shape` = Circle (default) | 3 sides .. 8 sides; `roundness` -4..4 (0), `rotate` -360..360 deg (0), `rel_height` 0.01..8 (1), `bokeh` -1..1 (0; negative = ring), `lens_noise` 0..4 (0), `noise_freq` 0.01..200 (40), `noise_freq_rel_x` 0.01..16 (1), `noise_seed` 0..100 (0.123), `show_shape`.
- Color/composite: `use_gamma` 0.1..4 (1), `matte_gamma` 0.1..4 (1), `boost_highlights` 0..4 (0), `hilight_threshold` 0..2 (0.9), `comp_premult` (on), `matte_use` = Alpha (default) | Luma, `invert_matte`, `edge_mode` = Transparent | Repeat | Reflect (default), `soft_borders`, `opacity` = All Opaque | Normal (default) | As Premult, `show_fg_defocus`/`show_bg_defocus` parity-only.
- Presets: default_fg_defocus, bg_defocus_comp, both_defocus, hex_iris_comp, ring_bokeh, middle_layer, star_iris, shape_preview.
- Limits: single shader; FG 1 or 9 taps, BG 1 or 9 taps only if connected, Middle 1 or 9 taps only if connected; identity early-out when only FG exists and Defocus Foreground = 0. Clean-room approximations: 8-direction iris quadrature, As Premult = Normal pipeline, no Mocha params.

- Fuel note: ring kernel reduced from 8 ring taps (9-tap total) to 4 ring taps (5-tap total, angles every 90° with weights (1-wc)/4); fixes fuel exhaustion for hex_iris_comp, ring_bokeh, middle_layer and star_iris at 64x64 on CLI 1.8.0.
