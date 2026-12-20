---
name: mainfx-sapphire-dissolveblur
description: mainfx-sapphire-dissolveblur usage notes for the NinoCut MainFX suite.
---

# DissolveBlur

Use `com.themikudev.mainfx.sapphire_dissolveblur` for a blur-dissolve transition. Required input: `--effect-input to=<image>` (source = outgoing first clip, `to` = incoming second clip).

- `progress` 0..1 (Sapphire Dissolve Percent range). "Dissolve Off to Bg" (default): source fades out while blurring (scale `c * blur_rel_from`), `to` fades in while unblurring from `(1-c) * blur_rel_to`. "Dissolve On from Bg" reverses. `auto_trans=true` ramps by frame position.
- `blur_amount` default 2 (0..10; radius = 1% frame dimension per unit, combined per-axis cap 10%), `blur_rel` default [1,0] (documented horizontal-only; use [1,1] for 2D), `blur_rel_from`/`blur_rel_to` default 1, `blur_filter` Box|Triangle|Gauss (default Gauss), `opacity` All Opaque|Normal|As Premult (default Normal).
- Presets: start, quarter_2d, half_defaults, half_2d_gauss, half_box_horizontal, three_quarter_triangle, on_from_bg_quarter, half_all_opaque, full.
- Limits: bounded 5-tap cross blur per clip (3 taps if one axis radius is 0), nearest sampling, single pass; no diagonal taps or large-kernel multi-pass blur. Example: `--effect-plugin com.themikudev.mainfx.sapphire_dissolveblur --effect-preset half_2d_gauss --effect-input to=shot2.png`.
