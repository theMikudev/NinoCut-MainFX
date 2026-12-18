---
name: mainfx-sapphire-blur
description: mainfx-sapphire-blur usage notes for the NinoCut MainFX suite.
---

# Blur

Use `com.themikudev.mainfx.sapphire_blur` (Blur) for clean-room Sapphire-style box, triangle or Gaussian blurs.

- Blur: `blur_amount` (default 0.4, width as a fraction of the frame dimension, capped 0..4), `blur_rel` (default [1,1]; [1,0] = horizontal-only streak, [0,1] = vertical-only streak), `filter` Box|Triangle|Gauss (default Gauss), `subpixel` (default on).
- Result: `brightness` (1), `scale_opacity` (1), `offset_darks` (0; negative increases contrast), `mix_with_source` (0..1; 0.1-0.25 gives a misty look), `opacity` Normal|All Opaque|As Premult, `mode` Blur Color|Blur Mono.
- Borders: `soft_borders` off keeps hard frame edges; on fades toward transparent at the frame border.
- Optional matte: pass `--effect-input matte=<image>` AND set `--effect-params '{"use_matte":true}'` (default off; a missing matte samples as 0). Choose `matte_use` Luma|Alpha and `invert_matte`. Out-of-matte pixels are not blurred and do not bleed into matted-in pixels.
- Presets: soft_mist, box_soften, triangle_smooth, horizontal_streak, vertical_streak, mono_gauss, premult_fast, matte_alpha_darks, all_opaque.
- Example: `--effect-plugin com.themikudev.mainfx.sapphire_blur --effect-preset soft_mist`.
- Limits: bounded 9 taps per axis normally, 7 taps per axis when Use Matte is on (never width-dependent); very large widths show discrete taps; alpha stays premultiplied (RGB <= A).
