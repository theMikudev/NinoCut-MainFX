---
name: mainfx-sapphire-dissolveglint
description: mainfx-sapphire-dissolveglint usage notes for the NinoCut MainFX suite.
---

# DissolveGlint

Use `com.themikudev.mainfx.sapphire_dissolveglint` for a dissolve with bright animated four-axis glints. Required input: `--effect-input to=<image>`.
- `progress` 0..1; exact early-outs return source at 0 and `to` at 1. `transition_dir` reverses; `auto_trans=true` ramps by sequence frame. `dissolve_speed` 1..10 (default 3) accelerates the clip mix; glint envelope `sin(pi*p)` spans the full transition. From glint is weighted `1-p_d`, To glint `p_d`.
- Glint: `glint_brightness` (1.5), `glint_threshold` (0.7), `glint_threshold_blur` (0.0896), `glint_scale_colors`, `glint_size` (2), `glint_shrink` (0.8), `affect_alpha`.
- Rays: `brightness_x/y/diag1/diag2`, `size_x/y/diag1/diag2`, `size_red/green/blue` (0.5/1/1.5), `swap_diagonals`.
- Per clip: `rel_from_brightness`, `rel_from_size`, `from_offset_threshold`, `rel_from_color`; `rel_to_brightness`, `rel_to_size`, `to_offset_threshold`, `rel_to_color`. Output: `expand_borders`, `opacity` Normal|All Opaque|As Premult.
- Presets: start, quarter_early, half_defaults, half_white_glint, half_warm_from, half_star_big, three_quarter_incoming, reverse_half, full.
- Limits: 1 highlight pass (`hi`) + final shader; 4 axes x 2 sides x 2 radial taps = 16 positions (48 pass reads) per pixel; no state. Rel From/To Size is folded into one dissolve-weighted radius; Threshold Blur is a soft luma threshold ramp; Expand Borders zeroes out-of-frame taps instead of padding. Example: `--effect-plugin com.themikudev.mainfx.sapphire_dissolveglint --effect-preset half_defaults --effect-input to=shot2.png`.
