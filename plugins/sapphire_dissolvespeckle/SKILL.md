---
name: mainfx-sapphire-dissolvespeckle
description: mainfx-sapphire-dissolvespeckle usage notes for the NinoCut MainFX suite.
---

# DissolveSpeckle

Use `com.themikudev.mainfx.sapphire_dissolvespeckle` for a speckle-noise dissolve. Required image input: `--effect-input to=<image>` (source is outgoing, `to` is incoming).

- `progress` 0..1 (Sapphire Dissolve Percent; NOT 0..100); exact 0 returns source and exact 1 returns `to`. `transition_dir` reverses; `auto_trans=true` ramps by layer frame position.
- Speckle pattern: `frequency` (40; higher = smaller speckles), `frequency_rel_y` (1), `octaves` (1..10, bounded 10-iteration value-noise fbm), `seed` (0.23). Threshold is `1 - progress`; `edge_softness` 0..1 widens the smoothstep band (+/-0.25 x value; 0 = hard cutoff).
- `opacity`: Normal (default, straight RGBA -> premultiplied output), All Opaque (alpha 1), As Premult (stored premultiplied).
- Presets: start, quarter, half_defaults, half_soft, half_fractal, half_large_speckles, three_quarter, reverse_half, full.
- Limits: single pass; max 10 noise2 calls and 8 nearest input reads per interior pixel; zero input reads at exact endpoints. Shared Sapphire framework controls are not exposed. Example: `--effect-plugin com.themikudev.mainfx.sapphire_dissolvespeckle --effect-preset half_fractal --effect-input to=shot2.png`.
