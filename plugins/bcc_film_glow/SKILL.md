---
name: mainfx-bcc-film-glow
description: mainfx-bcc-film-glow usage notes for the NinoCut MainFX suite.
---

# BCC+ Film Glow

Use `com.themikudev.mainfx.bcc_film_glow` to add a photographic film glow: threshold highlights, desaturate, blur with independent X/Y radii and composite the glow over the source.

## Key parameters (group "Effect controls" unless noted)
- `view`: `Output` (default), `Glow` (raw glow on black), `Threshold` (emission map before blur).
- `glow_intensity` 0..400% (default 100), `glow_color` (default `#ffffff`).
- `glow_radius` 0..250 px (default 24); `glow_radius_x` / `glow_radius_y` per-axis radii (set 0 to fall back to `glow_radius`).
- `glow_desaturation` 0..100% (default 0), `glow_threshold` 0..100% (default 35; 0 = everything glows, 100 = nothing).
- `glow_from_alpha`: `Off` / `Color and Alpha` / `Alpha Only`.
- `glow_boost_alpha`, `glow_under_alpha` 0..100% (default 0): alpha extension and behind-source compositing.
- `edge_mode`: `Repeat`, `Transparent`, `Reflect`, `Wrap`.
- `rgb_independent_glows` + `red_scale`/`green_scale`/`blue_scale` and `*_scale_x`/`*_scale_y` (0..200%).
- `threshold_color` (Extras Group, default `#000000`), `glow_apply_mode` (default `Screen`; Add, Lighten, Overlay, Soft Light, Multiply, Normal), `mix_with_original` 0..100%.
- `allow_resizing` and `gpu_rendering` are parity no-ops.

## Presets
`classic_film_glow`, `dreamy_diffusion`, `warm_halation`, `cool_night_glow`, `rgb_streak_glow`, `soft_subtle`.

## Notes
- 3 passes (prep + 5-tap H + 5-tap V) + final shader; source-sized RGBA8 output; premultiplied alpha preserved.
- Set `glow_radius = 0` (or X/Y 0) for no blur; `glow_intensity = 0` or `mix_with_original = 100` gives the untouched source.
- Glow Matte/Glow Matte Type and real GPU float rendering are not implemented; formulas and defaults are clean-room approximations documented in README.md.
