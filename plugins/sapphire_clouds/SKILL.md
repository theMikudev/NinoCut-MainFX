---
name: mainfx-sapphire-clouds
description: mainfx-sapphire-clouds usage notes for the NinoCut MainFX suite.
---

# Clouds

Use `com.themikudev.mainfx.sapphire_clouds` (catalog `fx-sapphire-clouds`) for procedural animated fractal clouds (Sapphire 2027 Clouds clean-room remake).

- Defaults: Frequency 2, Frequency Rel X 0.4, Octaves 8, Seed 0.234, Boiling Mode off, Boil Details 0.55, Boil Speed 1, Shift Start [0,0], Shift Speed [0.5,0], Pre Scale Lights 1, Pre Offset Darks 0, Brightness1 1, Color1 white, all mids off (Mid Color1 0.7 @ 0.75, Mid Color2 0.5 @ 0.5, Mid Color3 0.2 @ 0.25), Color0 black, Offset0 0, Scale Lights 1, Offset Darks 0, Hue Shift 0, Saturation 1, Bg Brightness 1, Combine Clouds Only, Input Opacity Normal, Output Opacity Copy From Input, use_mask off, Mask Use Luma, Blur Mask 0.05, Invert Mask off.
- Noise: frame-centred coordinates normalised by `min(width,height)`; fBm octaves 1..10 (amplitude 0.5^i); effective base frequency clamped to keep the finest octave at >= 2 px wavelength; contrast expansion `(n-0.5)*1.9+0.5`. Boiling Mode swaps noise2 for noise3 with time-evolving z; Boil Details weights high-frequency octaves. Shift Start/Speed translate the texture seamlessly over time.
- Colour: Pre Scale/Offset -> five-stop piecewise-linear ramp (optional Mid Color3/2/1) -> Scale Lights -> Offset Darks -> Hue Shift (1 = full revolution) -> Saturation (Rec.709 luma). Clamped 0..1.
- Composite: optional `--effect-input background=<png>` (defaults to source) scaled by Bg Brightness, combined with Clouds Only/Mult/Add/Screen/Difference/Overlay. Output Opacity All Opaque forces alpha 1; Copy From Input copies source alpha.
- Mask: add `--effect-input mask=<png>` and set `use_mask: true`; white = clouds result, black = source; Luma/Alpha, Gaussian Blur Mask (5-tap fixed approximation), Invert Mask.
- Presets: `classic_clouds`, `dark_storm`, `nebula_color`, `golden_sunset`, `boiling_plasma`, `masked_composite` (needs mask input), `bg_multiply_mist` (optional background input).
- Output: premultiplied RGBA8, same dimensions, all params except mode/bool toggles animatable (Shift Start/Speed as vec2). Cost: 1..10 noise2/noise3 calls per pixel; internal noise basis and ramp positions are clean-room approximations.
- Verified fuel (NinoCut 1.8.0): all default + 7 presets pass at 64x64; default also at 160x90/128x72, boiling_plasma at 160x90; default exhausts fuel at 192x108 (budget 200M + 1024/px).
