---
name: mainfx-bcc-gels
description: mainfx-bcc-gels usage notes for the NinoCut MainFX suite.
---

# BCC+ Gels

Use `com.themikudev.mainfx.bcc_gels` to simulate coloured lighting gels: a full-frame colour filter or a graduated gel limited by a directional gradient with corner pin.

- Color group: `color` (gel filter colour), `opacity` 0..100%, `preserve_highlights` 0..100%, `exposure_compensation` -4..4 stops.
- Grad group: `nd_brightness` 0..4 stops, `use_gradient` bool (default false = full-frame; true = graduated), `type` (Top-to-bottom, Bottom-to-top, Left-to-right, Right-to-left, Horizontal Strip, Vertical Strip), `size` 0..100%, `angle` -180..180 degrees, corner pins `upper_left`/`upper_right`/`lower_right`/`lower_left`, `mix_with_original` 0..100%.
- Formula: straight RGB is filtered as `src * color * 2^(exposure_compensation - nd_brightness)`, then mixed at `gm * opacity * highlightProtection * (1 - mix)`. Because gel filtering is multiplicative, hue shifts while texture remains.
- Use `view` = `"Grad"` (or `grad_preview`) to inspect the gel layer; turn `use_gradient` on to activate Type/Size/Angle/Corner Pin.
- Presets: `moonlight_blue`, `golden_amber`, `rose_pink`, `leaf_green`, `lavender_wash`, `graduated_sky_blue`, `graduated_cto_warm`, `center_magenta_strip`, `grad_preview`.
- Animate `color`, `opacity`, `preserve_highlights`, `exposure_compensation`, `nd_brightness`, `size`, `angle` or `mix_with_original` with keyframes. `use_gradient`, `type`, `view` and `gpu_rendering` are static enums/bools; `gpu_rendering` does not affect output.
- Alpha is preserved; RGB is processed in straight colour and re-premultiplied. Single pass, no texture taps; full-frame mode skips gradient geometry and neutral output settings short-circuit.
- Clean-room note: exact filter maths, default colour, ND meaning and the optional-gradient switch shape are not published by Boris FX; see README.md.
