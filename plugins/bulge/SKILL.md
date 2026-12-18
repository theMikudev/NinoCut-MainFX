---
name: mainfx-bulge
description: mainfx-bulge usage notes for the NinoCut MainFX suite.
---

# Bulge

Use `com.themikudev.mainfx.bulge` to push or pull a centered elliptical area of a layer toward or away from the viewer.

## Parameters that matter
- `bulge_height` (-100..100, default 25): positive magnifies the center (bulges toward viewer); negative pinches the center away. Effective radial power offset is `clamp(height / 100, -0.9, 2)`.
- `horizontal_radius`, `vertical_radius` (1..4000 px, default 100 each): half-width and half-height of the ellipse centered at the layer midpoint `(width/2, height/2)`. There is no center parameter.
- `taper_radius` (0..2000 px, default 100): 0 gives a steep pronounced bulge; larger values soften the sides inward over `taper_radius / mean_radius` of the ellipse.
- `antialiasing`: `Low` (1 bilinear sample) or `High` (5 sub-taps, smoother boundary, ~5x sampling).
- `pin_all_edges` (bool, default false): fades displacement to zero near all four layer borders over `max(1, min(Rx, Ry) / 4)` px so the layer edges do not bulge.

## Presets
- `subtle_bulge` - default-like mild bulge, Low AA.
- `fisheye_globe` - strong 160 px bulge with High AA.
- `steep_bubble` - Taper Radius 0 hard-edged bubble with High AA.
- `pinch_away` - negative height pinch.
- `pinned_wide` - wide 220x120 ellipse with edges pinned.

## Usage notes
- Formula: for ellipse radius `r = hypot(u, v) < 1`, `a = 1 + k * w(r)`, `w = 1 - smoothstep(1 - tau, 1, r)`, source coordinate `q = c + (p - c) * r^(a - 1)`; outside `r >= 1` pixels are untouched.
- Sampling is bilinear clamped premultiplied RGBA; alpha is warped with RGB. Samples beyond the layer clamp to edge pixels (no transparency is introduced).
- Animate `bulge_height` or the radii with keyframes (e.g. 0 -> 40 -> 0 over 30 frames) for a pulse or lens breathing. `pin_all_edges` is also animatable.
- `bulge_height: 0` is exact identity. Use High AA when radii are small or the bulge boundary is visible on high-contrast content.
- Output format `rgba8`, dimensions same. Single pass, closed-form per pixel, at most 5 bilinear taps x 4 channels.
