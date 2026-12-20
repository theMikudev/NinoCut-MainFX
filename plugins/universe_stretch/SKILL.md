---
name: mainfx-universe-stretch
description: mainfx-universe-stretch usage notes for the NinoCut MainFX suite.
---

# Stretch (transition)

Clean-room Universe Stretch transition (`com.themikudev.mainfx.universe_stretch`). Inputs: implicit `source` (clip A) and required `to` (clip B, role image). Output `rgba8`, same dimensions.

- Animate `completion` 0..100; 0 returns source, 100 returns to exactly. Clip A stretches away along `direction` (Up/Down/Left/Right) while clip B contracts in.
- `animation_curve`: Ease In Out Quintic (default), Ease In Out Cubic, Ease Out Quintic, Linear.
- `blur` 0..100 (default 0): 9-tap Gauss-Hermite directional blur locked to `dissolve_start`..`dissolve_end` (percent of Mix progress), peaking mid-dissolve.
- `stretch` 0..10 (default 0) adds extra stretch. `exposure_boost` 0..20 bursts at 50% progress (11 = white midpoint).
- Presets: `stretch_right`, `stretch_left_burn`, `stretch_up_soft`, `stretch_down_max`, `quick_linear`.
- Clean-room: single shader; 72 bilinear reads/pixel worst case, 2 when blur is inactive, 1 at endpoints.
