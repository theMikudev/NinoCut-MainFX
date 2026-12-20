---
name: mainfx-bcc-colorize-gradient
description: mainfx-bcc-colorize-gradient usage notes for the NinoCut MainFX suite.
---

# BCC+ Colorize Gradient

Use `com.themikudev.mainfx.bcc_colorize_gradient` to colorize an image with a multi-colour ramp indexed by source brightness, limited to a directional gradient region.

- Main controls: `opacity` 0..100%, `nd_brightness` 0..4 stops, `mix_with_original` 0..100%.
- Colour groups: `shadows_enabled`/`shadows_color`/`shadows_position` (default 0), `midtones_enabled`/`midtones_color`/`midtones_position` (default 50), `highlights_enabled`/`highlights_color`/`highlights_position` (default 100). Positions are 0..100% of source Rec.709 luma: 0 = shadows, 50 = midtones, 100 = highlights.
- Ramp semantics: enabled stops are sorted by Position and sampled piecewise-linearly at source luma. Disabled stops are removed; two remaining stops interpolate across the full range and one remaining stop colorizes with that colour everywhere.
- Grad group: `type` (Top-to-bottom, Bottom-to-top, Left-to-right, Right-to-left, Horizontal Strip, Vertical Strip), `size` 0..100% (default 100), `angle` -180..180 degrees, corner pins `upper_left`/`upper_right`/`lower_right`/`lower_left`.
- Formula: sampled ramp * 2^-nd_brightness is blended with straight RGB by `gm * opacity * (1 - mix)`, then re-premultiplied by unchanged alpha.
- Use `view` = `"Grad"` (or `grad_preview`) to see the colorized gradient layer and grad extent over black.
- Presets: `cinematic_teal_orange`, `classic_sepia`, `vaporwave`, `infrared`, `golden_hour`, `faded_pastel`, `shadows_highlights_only`, `grad_preview`.
- Animate colours, positions, `opacity`, `nd_brightness`, `size`, `angle` or `mix_with_original` with keyframes. `*_enabled`, `view`, `type` and `gpu_rendering` are static; `gpu_rendering` does not affect output.
- Single pass, no texture taps; neutral settings (none enabled, opacity 0, size 0, mix 100) short-circuit to the source. Clean-room note: ramp interpolation, default colours and stop semantics are not published by Boris FX; see README.md.
