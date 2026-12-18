---
name: mainfx-bcc-colorize
description: mainfx-bcc-colorize usage notes for the NinoCut MainFX suite.
---

# BCC Colorize

Use `com.themikudev.mainfx.bcc_colorize` to tone or colorize footage by mapping a chosen source channel through a multi-color gradient ramp (up to six colors in the documentation; the v3 gradient accepts 2..8 stops).

Key controls:
- `input`: Luma (default), Red, Green, Blue, Luma/Red/Green/Blue Inverse, or Pixel Chooser (luminance of the optional `pixel_chooser` matte input).
- `color_ramp`: stops `{position 0..1, color}`; position 0 is mapped from input 0 and position 1 from input 1; linear interpolation between stops.
- `mix_with_original` 0..100 (default 0; animatable): 0 = full colorize, 100 = original.
- `preserve_alpha` (default true): keeps source alpha and ignores stop alpha; turn off to let transparent gradient stops fade alpha.
- `pixel_chooser_matte` (default false): masks the effect per pixel by the luminance of the `pixel_chooser` matte input.
- `gpu_rendering`: parity-only control; renders identically.

Presets: `sepia_classic`, `cyanotype`, `six_color_sunset`, `copper_duotone`, `neon_nights`, `blue_inverse_gold`, `warm_half_mix`, `luma_alpha_fade`.

Tips:
- Use `sepia_classic` or `cyanotype` for quick monochrome colorization; `six_color_sunset` shows a full six-stop ramp.
- Keyframe `mix_with_original` from 100 to 0 over 15-30 frames for a fade-in colorize.
- Pass `--effect-input pixel_chooser=matte.png` with `pixel_chooser_matte: true` to restrict colorization to a matte region.
- Output is premultiplied RGBA8 at source dimensions; alpha is preserved unless `preserve_alpha` is off.
