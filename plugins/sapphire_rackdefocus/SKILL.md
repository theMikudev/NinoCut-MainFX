---
name: mainfx-sapphire-rackdefocus
description: mainfx-sapphire-rackdefocus usage notes for the NinoCut MainFX suite.
---

# RackDefocus

Use `com.themikudev.mainfx.sapphire_rackdefocus` (RackDefocus) to defocus a source with a camera-lens style iris kernel so bright points become shaped bokeh.

- Defocus: `defocus_width` (default 0.088, fraction of short frame side, capped 0..2; radius = 0.5*width*min(w,h)), `rel_height`, `shape` = Circle (default) | 3 sides..8 sides, `roundness` (0 flat polygon, <0 star, >1 flower), `rotate` (deg), `bokeh` (-1..1; negative = ring-like dark center), `gauss_blur` (compact 5-tap cross blend, extra taps only when > 0).
- Mode: `mode` = Defocus Color (default) | Defocus Mono.
- Color: `use_gamma` (default 1), `boost_highlights`, `hilight_threshold`, `color_fringing` (per-channel ring radius; color rings around objects), `chroma_distort` (radial RGB fringing), `lens_noise` + `noise_freq`/`noise_freq_rel_x`/`noise_seed`.
- Output: `brightness`, `offset_darks`, `mix_with_source`, `edge_mode` (Transparent | Repeat | Reflect, default Reflect), `soft_borders` (on = transparent out-of-frame taps), `opacity` (Normal default | All Opaque | As Premult), `show_shape` (preview), `show_defocus_width` (UI parity only).
- Optional input: `mask` (`--effect-input mask=<image>`; white = result, black = source; `mask_use` Luma/Alpha, `invert_mask`). `blur_mask` is parity-only (mask is not blurred).
- Presets: default_circle, hex_iris, star_iris, ring_bokeh, gamma_highlights, color_fringe, mono_fast, shape_preview.
- Fuel/limits: single shader, 9 taps, nearest sampling, early-outs for Show Shape / zero width, optional noise/gauss/gamma/chroma-distort/mask work. Clean-room approximations: 8 fixed boundary tap directions, Gauss Blur as blended 5-tap cross average, Blur Mask parity-only.
