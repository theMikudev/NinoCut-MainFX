---
name: mainfx-beam
description: mainfx-beam usage notes for the NinoCut MainFX suite.
---

# Beam

Use `com.themikudev.mainfx.beam` for laser beams, lightsaber/tractor-beam streaks, wands and light rays between two points.

Key controls:
- `start` / `end` normalized vec2 (defaults [0.1, 0.5] -> [0.9, 0.5]).
- `time` 0..100% moves the beam center from start to end; `length` 0..100% sets its size (100% spans the full path at Time 50%, collapses to a dot at Time 0/100).
- `start_thickness` / `end_thickness` (px) taper the beam; `softness` (px) softens the core and fades the Outside Color rim.
- `inside_color` (core), `outside_color` (glow rim), `blending_mode` (None, Normal, Add, Screen, Multiply, Overlay, Darken, Lighten).

Presets: `white_laser`, `crimson_screen`, `golden_wand`, `tractor_beam`, `thick_neon_glow`.

Tips:
- Animate `time` linearly 0 -> 100 for a shooting laser; combine with `length` 100.
- Use `Screen` or `Add` to overlay beams on footage; use `None` for standalone mattes.
- With `softness` = 0 the beam is a crisp shape in Inside Color only.
- Output is RGBA8 premultiplied at source dimensions.
