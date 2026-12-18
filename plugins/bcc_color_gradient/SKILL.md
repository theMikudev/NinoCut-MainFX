---
name: mainfx-bcc-color-gradient
description: mainfx-bcc-color-gradient usage notes for the NinoCut MainFX suite.
---

# BCC+ Color Gradient

Use `com.themikudev.mainfx.bcc_color_gradient` for graduated colour filters / graduated ND looks (sky enhancement, tinted tops or strips, darkening one side).

- Main controls: `color` (filter colour), `opacity` 0..100%, `preserve_highlights` 0..100%, `exposure_compensation` in stops, `nd_brightness` in ND stops (0..4).
- Grad group: `type` (Top-to-bottom, Bottom-to-top, Left-to-right, Right-to-left, Horizontal Strip, Vertical Strip), `size` 0..100%, `angle` -180..180 degrees, `upper_left`/`upper_right`/`lower_right`/`lower_left` corner pin vec2s, `mix_with_original` 0..100%.
- Set `view` = "Grad" (or use preset `grad_preview`) to inspect where the gradient lands before tuning; switch back to "Output" to render.
- Presets: `graduated_nd`, `graduated_blue_sky`, `warming_sepia`, `tobacco_bottom`, `teal_strip`, `golden_diagonal`, `grad_preview`.
- Animate `opacity`, `size`, `angle` or `mix_with_original` with keyframes for fading a gradient look in or out. `type`, `view` and `gpu_rendering` are static mode/compatibility enums; `gpu_rendering` has no effect on output.
- Alpha is preserved and all colour math runs on straight RGB, re-premultiplied on output.
