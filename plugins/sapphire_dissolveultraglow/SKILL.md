---
name: mainfx-sapphire-dissolveultraglow
description: mainfx-sapphire-dissolveultraglow usage notes for the NinoCut MainFX suite.
---

# DissolveUltraGlow

Use `com.themikudev.mainfx.sapphire_dissolveultraglow` for a two-input transition with animated glowing flashes. Required image input: `--effect-input to=<image>` (source is outgoing, `to` is incoming).

- `progress` 0..1 (Sapphire Dissolve Percent; NOT 0..100); exact 0 returns source, exact 1 returns `to` (also with Show = Threshold). `transition_dir` reverses; `auto_trans=true` ramps by layer frame position. `dissolve_speed` (3, 1..10) compresses only the clip cross-fade; glows peak mid-transition via `sin(pi*progress)`.
- Glow source: `threshold` (0.2, 0..4), `threshold_add_color` (#000), `glow_bias` (0, -3..3), `glow_from_alpha` (0..1). Primary glow: `glow_width` (0.371, 0..2), `glow_falloff` (0.35, -2..2), `width_x`/`width_y` (1/1, 0..4), `width_red`/`width_green`/`width_blue` (1/1/1, 0..4), `brightness` (1.7), `color` (#ffffff).
- After-glow: `after_glow_width` (1.8; 0 disables), `after_glow_color` (#ffffff), `after_glow_stretch_x`/`after_glow_stretch_y` (0.3/0.1). Streaks: `horizontal_streaks`/`vertical_streaks` (0/0; >0 enables 3-tap streak passes).
- Atmosphere: `atmosphere` (off), `atmosphere_amp` (1), `atmosphere_freq` (11.6), `atmosphere_detail` (0.506 -> 1..4 fbm octaves), `atmosphere_speed` (1), `atmosphere_lights` (0.5), `atmosphere_darks` (0), `atmosphere_seed` (0.123), `apply_pre_glow` (off = modulate glow, on = modulate before threshold).
- Edge Detect: `edge_detect` (off), `edge_combine` = Edges Only (default) | Screen | Add, `edge_smooth` (0, probe distance 1 + 0.5*x px), `edge_mode` = Transparent (default) | Reflect, `edge_fill` (on), `edge_thin` (0.1). `show` = Result (default) | Threshold preview. `opacity` = Normal (default) | All Opaque | As Premult.
- Presets: start, quarter, half_defaults, half_after_glow_wide, half_anamorphic_streaks, half_atmosphere, half_edges, half_alpha_glow, half_threshold_preview, three_quarter, reverse_half, full.
- Limits: 7 rgba32f passes + final shader (SDK max 8); bounded taps 5+5 primary, 3+3 after-glow (skipped at Width 0), 3+3 streaks (skipped at 0), <=12 edge probes, atmosphere fbm max 4 octaves; clean-room Gaussian/box kernels and screen-style combine; host-only Show Glow Width widget and shared Sapphire framework controls are omitted. Example: `--effect-plugin com.themikudev.mainfx.sapphire_dissolveultraglow --effect-preset half_anamorphic_streaks --effect-input to=shot2.png`.
