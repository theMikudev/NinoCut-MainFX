---
name: mainfx-lens-flare
description: mainfx-lens-flare usage notes for the NinoCut MainFX suite.
---

# Lens Flare

Use `com.themikudev.mainfx.lens_flare` for sun/lamp/screen light sources, anamorphic streaks, optical flares, dreamy glow accents and cinematic highlights.

Key controls:
- `center` normalized vec2 (default [0.5, 0.5]) places the flare; `brightness` 0..4 scales the whole flare.
- `lens_type`: `35mm Prime` (compact, stronger rays), `50mm Prime` (balanced), `105mm Prime` (larger halos/ghosts), `50-300mm Zoom`, `Anamorphic` (long blue horizontal streak). `flare_scale` 0.25..3 multiplies sizes.
- Core: `glow_radius` (% of short side, gaussian sigma), `glow_intensity`, `tint` (color).
- Halos: `halo_radius`, `halo_width` (% of short side), `halo_intensity` (two concentric SDF rings + soft veil); `chroma` 0..1 shifts R/B radii for rainbow fringes.
- Streaks: `streak_count` 2..6, `streak_length` (fraction of width), `streak_width` (% of short side), `streak_rotation` (deg), `streak_intensity`.
- Ghosts: `ghost_count` 0..6, `ghosts_intensity`; ghosts lie on the line from `center` through the frame center, so offset `center` from [0.5, 0.5] to spread them.
- `blending_mode`: `Screen` (default), `Add`, `Normal`, `Multiply`, `Overlay`, `Darken`, `Lighten`, or `None` for flare-only on transparent.

Presets: `warm_sun_add`, `anamorphic_blue`, `prime_35_starburst`, `zoom_tele_flare`, `tele_105_halo`, `clean_flare_only`.

Tips:
- Use `Screen` or `Add` on footage; `None` for standalone overlay layers.
- Animate `center` (linear) to track a light and `brightness` (ease) to pulse it; `chroma` 0.1-0.4 is subtle, 0.6-1.0 gives strong RGB fringes.
- All elements are closed-form SDF math (no passes, cheap); max 6 rays and 6 ghosts. Output is RGBA8 premultiplied at source dimensions.
