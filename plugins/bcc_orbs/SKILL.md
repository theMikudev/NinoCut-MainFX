---
name: mainfx-bcc-orbs
description: mainfx-bcc-orbs usage notes for the NinoCut MainFX suite.
---

# BCC+ Orbs

Use `com.themikudev.mainfx.bcc_orbs` to add animated procedural bokeh/orb particles (dust motes, lens orbs, neon blobs) with illumination masking, flicker, prism and color correction.

## Key parameters (group "Effect controls")\n- `count` 1..24 (default 8), `illumination_radius` 0..200% (default 75; 100 = frame min dimension from Light Source), `invert_illumination` (false), `light_source` vec2 [0.5, 0.5].\n- `falloff` 0..100% (default 50; feathers illumination and orb edges), `depth_blur` 0..100% (20), `depth_blur_randomness` 0..100% (50).\n- `intensity` 0..200% (default 60; 0 = early-out), `intensity_randomness` 0..100% (30).\n- `scale` 0..100% (default 12), `scale_randomness` 0..100% (50), `color` (#ffd9a0), `color_randomness` 0..100% (40).\n- `speed` 0..20 (1), `coherence` 0..100% (60).\n- `flicker_amount` 0..100% (30), `flicker_speed` 0..20 (3), `flicker_randomness` 0..100% (50), `flicker_smoothness` 0..100% (50).\n- `inter_orb_blend_mode`: `Screen`, `Add`, `Lighten`, `Normal`; `input_blend_mode`: `Screen`, `Add`, `Normal`, `None`; `preserve_alpha` (false); `random_seed` 0..10000.\n- Prism Group: `prism_enable`, `prism_amount`, `prism_weight`, `prism_short_color`, `prism_mid_color`, `prism_long_color`.\n- Color Correct Group: `enable` (true) with `hue`, `saturation`, `brightness`, `contrast`, `gamma`, `temperature`, `cyan_magenta`, `red`, `green`, `blue`, `mix_with_original` 0..100%, `gpu_rendering` (parity no-op).\n\n## Presets\n`dust_motes`, `bokeh_particles`, `golden_orbs`, `lens_droplets`, `neon_club`, `subtle_lens_orbs`.\n\n## Notes\n- Single pass, deterministic from `time`/`frame` and `random_seed`; source-sized RGBA8 output.\n- Per-orb bounding-box early reject and neutral early-outs keep the up-to-24-orb loop inside default fuel.\n- Orb paths/profile/blend details are clean-room approximations documented in README.md.
