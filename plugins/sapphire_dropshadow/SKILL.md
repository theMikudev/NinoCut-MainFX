---
name: mainfx-sapphire-dropshadow
description: mainfx-sapphire-dropshadow usage notes for the NinoCut MainFX suite.
---

# DropShadow

Use `com.themikudev.mainfx.sapphire_dropshadow` (catalog `fx-sapphire-dropshadow`) for a clean-room Sapphire 2027 DropShadow: a blurred, shifted shadow from Foreground alpha or an optional Matte, drawn onto an optional Background, with the Foreground composited over it.

- Defaults: Shadow Color black, Shadow Opacity 1, Shadow Blur 0.1, Shift [0.042, -0.042], Fg Opacity 1, Comp Premult on, Matte Use Alpha, Invert Matte off, Expand Borders on, Opacity Normal, Show Shift on (inert UI toggle).
- Shadow matte: optional `--effect-input matte=<png>` replaces the Foreground source; Matte Use Alpha (alpha) or Luma (Rec.709 of straight RGB); Invert Matte -> 1 - matte.
- Shift: dx = Shift.x * width, dy = -Shift.y * height pixels (Y up-positive). Shadow Blur: sigma = 0.175 * ShadowBlur * min(width, height) px, fixed 9-tap separable Gaussian (k=-4..4, offset k*sigma, weights exp(-0.5k^2)). Expand Borders on: outside-frame taps count as transparent; off: clamped.
- Composite (premultiplied): shadow alpha = clamp(blurred matte * ShadowOpacity); shadow RGB = ShadowColor * alpha; shadow over optional Background (absent = transparent); Foreground over result. Fg Opacity scales Foreground alpha and color. Comp Premult off treats stored Foreground RGB as straight. Opacity modes: All Opaque / Normal / As Premult.
- Optional input: `--effect-input background=<png>` (default None/transparent). A fully opaque Foreground hides the shadow behind it; lower `fg_opacity` or use transparent Foreground regions.
- Presets: `classic_drop`, `soft_contact`, `long_float`, `colored_glow`, `crisp_offset`, `matte_inverted` (needs matte input), `background_tint` (needs background input).
- Output: premultiplied RGBA8, same dimensions. Cost: two 9-tap scalar blur passes + light composite; clean-room kernel/sigma definitions.
- Verified fuel (NinoCut 1.8.0): all default + 7 presets pass at 64x64; default also at 160x90/128x72; default exhausts fuel at 256x144 (budget 200M + 1024/px).
