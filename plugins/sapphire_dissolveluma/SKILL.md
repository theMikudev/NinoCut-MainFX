---
name: mainfx-sapphire-dissolveluma
description: mainfx-sapphire-dissolveluma usage notes for the NinoCut MainFX suite.
---

# DissolveLuma

Use `com.themikudev.mainfx.sapphire_dissolveluma` for luminance-pattern-driven two-input transitions. Required input: `--effect-input to=<image>`.

- `progress` 0..1 (Sapphire Dissolve Percent range); "Dissolve Off to Bg" (default) blends source -> `to`; "Dissolve On from Bg" reverses. `auto_trans=true` ramps by frame position.
- `use_luma_of`: Difference (default; similar areas first), Subtract (first brighter first), Mult (both bright first), Screen (either bright first), Foreground (dark first clip disappears first), Background (bright second clip appears first). `invert_pattern` reverses order.
- `softness` default 0.1 (0..1) widens the transition band; `smooth_pattern` default 0 (0..10, % of frame per unit) pre-smooths the pattern with a bounded 5-tap cross; `opacity`: All Opaque|Normal|As Premult (default Normal).
- Presets: start, difference_quarter, difference_half_smooth, subtract_half, mult_three_quarter, screen_half_inverted, foreground_half, background_three_quarter, full.
- Limits: single-pass direct shader; pattern formulas are clean-room approximations; Smooth Pattern > 0 enables 5-tap pattern sampling (up to 40 nearest input reads/pixel); default uses center only.
