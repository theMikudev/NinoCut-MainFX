---
name: mainfx-sapphire-dissolveglare
description: mainfx-sapphire-dissolveglare usage notes for the NinoCut MainFX suite.
---

# DissolveGlare

Use `com.themikudev.mainfx.sapphire_dissolveglare` for a dissolve with animated thresholded glares. Required input: `--effect-input to=<image>`.
- `progress` 0..1; exact early-outs return source at 0 and `to` at 1. `transition_dir` reverses; `auto_trans=true` ramps by sequence frame. `dissolve_speed` 1..10 (default 3) accelerates the clip mix; glare envelope `sin(pi*p)` spans the full transition.
- Glare: `size` (2.4), `rel_height`, `glare_style` Soft Halo|Star Burst|Anamorphic|Cross Flare|Ring Halo|Wide Burst, `rotate`, `rays_num_scale`, `rays_length`, `rays_thickness`, `blur_glare`, `glare_res` Full|Half|Quarter, `convolve`.
- Source/Colour: `threshold` (0.5), `threshold_add_color`, `threshold_blur`, `glare_from_alpha`, `expand_borders`, `brightness` (3), `scale_colors`, `saturation`, `hue_shift`.
- Output: `affect_alpha`, `opacity` Normal|All Opaque|As Premult.
- Presets: start, half_defaults, half_star_burst, half_anamorphic, half_ring_halo, half_cross_screen, quarter_soft, three_quarter_wide, reverse_half, full.
- Limits: 4 passes (hi, bright, glare, shader); 10 halo samples + 8 ray samples per pixel; 5-tap threshold/glare blur; Glare Res adds smoothing rather than lowering resolution; Expand Borders zeroes out-of-frame taps instead of padding. Example: `--effect-plugin com.themikudev.mainfx.sapphire_dissolveglare --effect-preset half_anamorphic --effect-input to=shot2.png`.
