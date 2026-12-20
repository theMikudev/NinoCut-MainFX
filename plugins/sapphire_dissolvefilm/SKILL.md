---
name: mainfx-sapphire-dissolvefilm
description: mainfx-sapphire-dissolvefilm usage notes for the NinoCut MainFX suite.
---

# DissolveFilm

Use `com.themikudev.mainfx.sapphire_dissolvefilm` for a gamma-weighted film dissolve. Required input: `--effect-input to=<image>`.
- `progress` 0..1; exact early-outs: 0 returns source, 1 returns `to`. `transition_dir` reverses; `auto_trans=true` ramps by `frame/(duration*fps-1)`.
- `gamma` default 2 (0.1..8): mixed in power-law space so >1 preserves highlights longer; 1 is linear.
- `opacity`: Normal (default, straight blend then premultiply), All Opaque (alpha 1), As Premult (stored premult blend, RGB clamped to alpha).
- Presets: start, quarter_film, half_film, half_linear, half_soft, three_quarter_strong, reverse_half, full.
- Limits: single pass, no loops, at most 8 nearest reads/pixel. Example: `--effect-plugin com.themikudev.mainfx.sapphire_dissolvefilm --effect-preset half_film --effect-input to=shot2.png`.
