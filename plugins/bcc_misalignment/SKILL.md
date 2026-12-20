---
name: mainfx-bcc-misalignment
description: mainfx-bcc-misalignment usage notes for the NinoCut MainFX suite.
---

# BCC Misalignment

Use `com.themikudev.mainfx.bcc_misalignment` to offset Red, Green and Blue channels independently with per-channel intensity, alpha handling, mirror edges and blend options.

- Controls (Effect Controls): `red_offset`, `green_offset`, `blue_offset` (vec2 [x, y] px, clamped -256..256; positive moves that channel right/down; defaults Red [-8,0], Green [0,0], Blue [8,0]); `red_intensity`, `green_intensity`, `blue_intensity` (0..200%, default 100%); `alpha` (Composite default, Single Channel); `reflect_edges` (bool, default false = clamp edges; true = mirror wrap); `apply_mode` (Normal default, Add, Multiply, Screen, Overlay, Soft Light, Hard Light, Darken, Lighten, Difference); `apply_mix` (0..100%, default 100; ignored for Normal).
- Sampling: output (x, y) reads each channel at `(x - offset_x, y - offset_y)` nearest, un-premultiplies by that sample's alpha, applies intensity and clamps 0..1. Three sample positions, 6 fetch operations (RGB + alpha each).
- Alpha: Composite = `max(ra*min(ri,1), ga*min(gi,1), ba*min(bi,1))`; Single Channel = average of the three alpha contributions (`(ra*min(ri,1)+ga*min(gi,1)+ba*min(bi,1))/3`). Zero intensity removes a channel and its alpha contribution.
- Presets: `classic_anaglyph`, `prism_horizontal`, `vertical_split`, `diagonal_split`, `triple_ghost`, `screen_blend`, `red_only`.
- Fuel: single shader, no passes/loops, 3 sample positions (6 nearest fetches), Normal Apply Mode early-outs blend math. No CLI render fuel benchmark was run in this wave.
- Output: premultiplied RGBA8 at source dimensions; clean-room approximation, not pixel-identical to Continuum.
