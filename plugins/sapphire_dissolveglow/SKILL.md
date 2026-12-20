---
name: mainfx-sapphire-dissolveglow
description: mainfx-DissolveGlow usage notes for the NinoCut MainFX suite.
---

# DissolveGlow

Use `com.themikudev.mainfx.sapphire_dissolveglow` for transitions between source (first clip) and required image input to (second clip). Required input: `--effect-input to=<image>`.
- `progress` 0..1; exact 0/1 early-outs return source/`to`. `transition_dir` reverses; `auto_trans=true` ramps by frame; `dissolve_speed` 1..10 accelerates the clip mix while the glow pulses over the full transition.
- Glow: `glow_brightness` (6, 0 disables), `glow_threshold` (0.2), `glow_color`, `glow_width` (0.4; 0 still brightens highlights), `width_x/y` (anamorphic), `width_red/green/blue` (1 / 1.2 / 1.4, per-channel fringe widths).
- Per clip: `rel_from_brightness`, `rel_from_width`, `from_offset_threshold`, `rel_from_color`; `rel_to_brightness`, `rel_to_width`, `to_offset_threshold`, `rel_to_color`.
- Output: `opacity` Normal|All Opaque|As Premult. 3 passes, fixed 12-direction x 2-ring nearest glow accumulation (144 reads per active pixel), no state.
- Fuel: fixed loops only; exact 0/1 early-outs skip glow reads. Sparse radial taps may show faint stepping on very wide glows.
- Presets: start, quarter_soft, half_defaults, half_warm_flash, half_cool_bloom, half_vertical_streak, half_soft_whiteout, three_quarter_fast, reverse_half, full.
- Example: `--effect-plugin com.themikudev.mainfx.sapphire_dissolveglow --effect-preset half_defaults --effect-input to=shot2.png`.
