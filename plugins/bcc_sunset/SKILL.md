---
name: mainfx-bcc-sunset
description: mainfx-bcc-sunset usage notes for the NinoCut MainFX suite.
---

# BCC+ Sunset

Use `com.themikudev.mainfx.bcc_sunset` for three-colour sunset gradient looks: three photographic colour filters blended across the first, middle and last thirds of the frame.

- Colour groups: `color_1`/`opacity_1` (first/top third), `color_2`/`opacity_2` (middle third), `color_3`/`opacity_3` (last/lower third). Opacities are 0..100% and scale each colour's contribution to the blended filter.
- Highlights: `preserve_highlights` 0..100%, `exposure_compensation` -4..4 stops.
- Grad: `type` (Top-to-bottom, Bottom-to-top, Left-to-right, Right-to-left, Horizontal Strip, Vertical Strip), `size` 0..100% (default 100), `angle` -180..180 degrees, corner pins `upper_left`/`upper_right`/`lower_right`/`lower_left`, `mix_with_original` 0..100%.
- Formula: smooth partition of unity places Color 1/2/3 in the first/middle/last gradient thirds; their opacity-weighted filter colour multiplies straight RGB with `2^exposure_compensation`, limited by gradient mask, highlight protection and mix.
- Set `view` = `"Grad"` (or use `grad_preview`) to inspect the blended three-colour gradient layer over black.
- Presets: `classic_sunset`, `golden_hour`, `magenta_dusk`, `tropical`, `desert_glow`, `blue_hour`, `diagonal_sunset`, `grad_preview`.
- Animate colours, opacities, `size`, `angle`, `preserve_highlights`, `exposure_compensation` or `mix_with_original` with keyframes. `view`, `type` and `gpu_rendering` are static enums; `gpu_rendering` does not affect output.
- Alpha is preserved; RGB is processed in straight colour and re-premultiplied. Single pass, no texture taps; neutral size 0, zero opacities or mix 100 short-circuit to the source.
- Clean-room note: exact blending, size geometry and defaults are not published; per-colour preset menus are replaced by effect-level presets. See README.md.
