---
name: mainfx-bcc-enhancing
description: mainfx-bcc-enhancing usage notes for the NinoCut MainFX suite.
---

# BCC+ Enhancing

Use `com.themikudev.mainfx.bcc_enhancing` to selectively boost or mute one hue range while leaving other colors largely untouched.

- `enhancing` (-100..100, default 0): positive boosts saturation of matched hues (up to 3x chroma at +100 with full matte), negative mutes them (-100 fully desaturates fully matched pixels), 0 is neutral.
- Matte: `matte_preset` = `Red` (default, 0 deg), `Green` (120 deg), `Blue` (240 deg) or `Custom` using the `hue` color parameter (default #ff3b30). `range` (0..100, default 40) sets half-width `8 + 112*range/100` degrees. `blur` (0..100, default 0) softens the matte falloff by moving the inner feather edge from 65% to 5% of half-width.
- `view`: `Output` (default) or `Gradient` (grayscale matte preview; ignores mix). `mix_with_original` (0..100, default 0 = full effect, 100 = original) applies in Output view. `gpu_rendering` is compatibility-only.
- Presets: `neutral`, `red_pop`, `green_boost`, `blue_boost`, `sky_blue_selective`, `custom_orange_glow`, `custom_purple_boost`, `selective_mute_red`, `broad_color_pop`, `gradient_preview`, `half_mix_green`.
- Example: `--effect-preset blue_boost` or `--effect-params '{"matte_preset":"Custom","hue":"#ff8a4c","enhancing":50,"range":30,"blur":20}'`.
- Alpha is preserved; RGB is processed unpremultiplied and re-premultiplied. Defaults are identity; neutral or Mix 100 early-outs. No extra inputs, zero texture taps, zero loops. Blur is a per-pixel matte-feather approximation, not a spatial blur; clean-room, not pixel-identical to Continuum.
