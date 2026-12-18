---
name: mainfx-sapphire-blurdirectional
description: mainfx-sapphire-blurdirectional usage notes for the NinoCut MainFX suite.
---

# BlurDirectional

Use `com.themikudev.mainfx.sapphire_blurdirectional` to blur an image along one angle (0 = horizontal, 90 = vertical, y down) with Box/Triangle/Gauss kernels.

- Core controls: `blur_amount` (px width, default 0.4, max 64), `angle` (deg, default 45), `shift` (px along blur), `bias` (0..1: 0.5 uniform, 1 forward trail, 0 reverse trail), `filter` (Box default, Triangle, Gauss).
- Per-channel: `blur_red`/`blur_green`/`blur_blue` multiply Blur Amount (default 1); `shift_red`/`shift_green`/`shift_blue` add channel shift in px.
- Post: `brightness` (default 1), `offset_darks` (-8..2, adds offset*(1-luma) to dark areas), `mix_with_source` (0..1, default 0).
- Edges/opacity: `edge_mode` Transparent/Repeat/Reflect (default Reflect), `soft_borders` (default off, fades edges), `opacity` All Opaque/Normal/As Premult (default Normal).
- Matte: pass `--effect-input matte=<png>` and set `use_matte=true` (a missing optional matte samples as black, so leave off otherwise). `matte_use` Luma (Rec.709) or Alpha; `invert_matte` flips it. Black matte pixels are not blurred and do not contribute to blurred pixels inside the matte.
- Presets: streak_right, trail_left, gauss_45_soft, channel_shift, misty_mix, matte_region, opaque_edges, premult_alpha. Use `matte_region` together with a matte input.
- Limits: 11 bilinear taps per channel along the line (7 when use_matte is on), channel width capped at 64 px, shifts +/-128 px, RGBA8 clamped output.
