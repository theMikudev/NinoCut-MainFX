---
name: mainfx-bcc_light_wipe
description: mainfx-bcc_light_wipe usage notes for the NinoCut MainFX suite.
---

# BCC Light Wipe

Use `com.themikudev.mainfx.bcc_light_wipe` for an expanding geometric light-wipe between outgoing `source` and required image input `to` (`--effect-input to=shot2.png`). Output `rgba8`, same dimensions, premultiplied unless `opaque_sources`.

- Progress: `completion` 0..100% (Percent Done) or `animation="Auto"` (frame/duration ratio); `ease_in`/`ease_out` 0..100 shape the ramp. Exact effective 0 returns source, 100 returns `to`.
- Shape: `shape` Doors | Radial | Rectangular; `center` normalized vec2 (default [0.5,0.5]); `orientation` -180..180 deg clockwise; `softness` 0..500 pixels feathers the edge and widens the light band; `invert_wipe=true` expands from the outside inward.
- Light: `intensity` 0..400% (default 120); `color_from_source=true` samples source along the ray to the boundary, false uses `color` (default #ffd9a0).
- Composite: `opaque_sources=true` ignores alpha and outputs alpha 1. Drop shadow: `drop_shadow`, `shadow_color`, `shadow_strength` 0..100, `shadow_direction` -180..180 (0=right, 90=down), `shadow_distance` 0..200 px, `shadow_softness` 0..200 px; evaluated analytically at the shifted boundary without extra image samples.
- Presets: start, quarter_radial, half_rect, doors_gold, inverted_blue, shadowed_warm, end.
- Approximations: clean-room shapes/light equations, no sliding source halves for Doors, no Layer to Reveal control, Auto is frame/(duration*fps-1). Fuel: single direct pass, 4 nearest `to` samples + optional 4 source ray samples; no blur loops.

