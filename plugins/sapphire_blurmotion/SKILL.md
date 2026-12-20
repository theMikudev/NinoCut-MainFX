---
name: mainfx-sapphire-blurmotion
description: mainfx-sapphire-blurmotion usage notes for the NinoCut MainFX suite.
---

# BlurMotion

Use `com.themikudev.mainfx.sapphire_blurmotion` (clean-room Sapphire 2027 S_BlurMotion remake) for motion blur between two spatial transforms From -> To (zoom, rotation, shift).

- Transform: `center` vec2 (normalized offset from frame center, [0,0] center), `from_z`/`to_z` (default 1 / 0.8, 0.001..100; larger Z zooms out), `from_rotate`/`to_rotate` (degrees, positive clockwise, cap ±3600), `from_shift`/`to_shift` (normalized frame fractions). Inverse sampling: `s = center + z * Rot(-theta) * (p - center - shift*frame)`.
- Accumulation: `blur_res` Full/Half/Quarter = 12/8/4 samples along the path; `exposure_bias` 0..1 (default 0.5; linear tilt weight `1 + (2*bias-1)*(2t-1)`); `subpixel` true = bilinear, false = nearest; `brightness` default 1 (0..8) scales blurred RGB only.
- `mode`: `Blur Color` (default) or `Blur Mono` (Rec.709 luma). `opacity`: `Normal` (default, straight RGB+alpha then re-premultiplied), `All Opaque` (alpha 1), `As Premult` (blur stored premult channels).
- `wrap_x`/`wrap_y`: `No` (default, transparent outside), `Tile`, `Reflect`. `crop_top/bottom/left/right` (px, 0..1024) active source rectangle; Wrap No makes exposed borders transparent, Tile/Reflect wraps inside the crop.
- Optional matte: pass `--effect-input matte=<image>` AND set `use_matte` true (default false = Matte None). White = full blur, black = unblurred source: `out = mix(source, blurred, M)`. `matte_use` Luma (default) or Alpha; `invert_matte`; `blur_matte` Gaussian sigma px (default 0, 5-tap separable, cap 100).
- Presets: `zoom_in_default`, `zoom_out_pull`, `spin_clockwise`, `directional_slide`, `diagonal_whip`, `radial_spin_combo`, `mono_zoom`, `tile_zoom_out`, `matte_luma_zoom` (needs matte input), `crop_reflect_shift`.
- Fuel: Full color path = 12 samples x 4 channels per pixel; use Half/Quarter or Subpixel off at high resolutions. Same dimensions, rgba8 premultiplied output. See README for clean-room approximations.
