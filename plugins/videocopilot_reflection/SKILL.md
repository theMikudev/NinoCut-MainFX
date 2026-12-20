---
name: mainfx-videocopilot-reflection
description: mainfx-videocopilot-reflection usage notes for the NinoCut MainFX suite.
---

# VC Reflection

Use `com.themikudev.mainfx.videocopilot_reflection` to build floor, table, wet-pavement or angled-glass reflections below an adjustable mirror line.

- Mirror Plane: `horizon` 0..100% of height (default 52), `angle` -180..180 degrees (default 0).
- Perspective: `vanishing_x` 0..100% (default 50), `perspective` 0..100% (default 35; 0 = parallel), `vertical_scale` 1..200% (default 100), `skew` -100..100%.
- Appearance/Fade: `opacity` 0..100% (default 70), `fade` 0..100% of height (default 55; 0 = no fade), `falloff` 0.2..4 (default 1.5), `blur` 0..32 px (5-tap cross blur, default 3), `intensity` 0..100% (default 100), `tint` colour (default `#ffffff`).
- Composite (static enum): `Reflection` replaces the region below the mirror line, `Over Source` layers the reflection over the source, `Under Source` places it behind the source.
- Optional input `mask` (role matte, not required): straight luma scales reflection opacity; absent = full.
- Presets: `glossy_floor`, `wet_asphalt`, `mirror_table`, `glass_plinth`, `angled_glass`, `fade_ghost`.
- Animate `horizon`, `angle`, `vanishing_x`, `perspective`, `vertical_scale`, `skew`, `opacity`, `fade`, `falloff`, `blur`, `intensity`; `composite` and `tint` (complex colour) stay static.
- Clean-room note: the vendor publishes no controls or equations for Reflection; mapping, blur weights and composite math are approximations (see README.md).
- Performance/fuel: single pass; early-out above the mirror line; 1 or 5 bilinear source taps (+1 optional mask tap) only below the line. RGBA8 same-size output; stays within the `min(2e9, 2e8 + width*height*1024)` instruction budget at 1080p.
