---
name: mainfx-wave-warp
description: mainfx-wave-warp usage notes for the NinoCut MainFX suite.
---

# Wave Warp

Use `com.themikudev.mainfx.wave_warp` for travelling wave distortion (flags, water ripples, wavy text, heat-haze-like bands).

- `wave_type`: Sine, Square, Triangle, Sawtooth, or Circle (concentric radial rings around the layer center; Direction ignored, positive wave_speed expands rings outward).
- `wave_height` is the amplitude in px (peak-to-peak 2 x height, 0..1000); `wave_width` is the wavelength in px (1..4096) and the pinning fade margin.
- `direction` in degrees uses math convention (0 = right, 90 = up, 225 = upper-right to lower-left); displacement is perpendicular to travel.
- `wave_speed` (cycles/second) animates automatically from frame time; 0 freezes the wave (then keyframe `phase` for custom motion). Negative speed reverses travel.
- `phase` 0 = midpoint of downward slope, 90 = trough (lowest point).
- `pinning`: None, All Edges, Center, Left Edge, Right Edge, Top Edge, Bottom Edge; fades displacement with smoothstep over one wave_width.
- `antialiasing`: Low (1 bilinear tap) or High (5 bilinear sub-taps, smoother, ~5x cost).

Presets: gentle_flag, water_ripple, square_pulse, diagonal_triangle, static_sawtooth. Good ranges: height 10-40 px, width 40-150 px, speed 0.5-2 cycles/s; use Circle + High for water ripples.
