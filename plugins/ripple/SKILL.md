---
name: mainfx-ripple
description: mainfx-ripple usage notes for the NinoCut MainFX suite.
---

# Ripple

Use `com.themikudev.mainfx.ripple` for concentric water-like ripples radiating from a center point, automatically animated by Wave Speed or driven by keyframed Ripple Phase.

## Parameters
- `radius` (0..500%, default 100): travel distance as a percentage of `E = 0.5 * min(width, height)`; 100 reaches the nearest layer edge from a centered ripple, 0 disables the effect.
- `center` (normalized vec2, default [0.5, 0.5]): Center Of Ripple, multiplied by width/height.
- `type_of_conversion`: `Asymmetric` (default; radial plus 0.75x tangential quadrature motion, stronger distortion) or `Symmetric` (radial outward/inward motion only).
- `wave_speed` (-20..20 cycles/s, default 1): automatic speed. Positive = outward, negative = toward center, 0 = frozen. Uses deterministic `time = frame / fps`.
- `wave_width` (1..4096 px, default 80): peak-to-peak wavelength at the center; shrinks linearly to 0.4x at the outer ripple edge.
- `wave_height` (0..1000 px, default 20): displacement amplitude.
- `ripple_phase` (-3600..3600 degrees, default 0): 0 = midpoint of downward slope, 90 = trough, 180 = midpoint of upward slope. Keyframe it with `wave_speed: 0` to vary ripple speed over time.

## Presets
- `pond_ripple` - default-like asymmetric ripples, width 60, height 20, speed 1.
- `symmetric_rings` - radial-only rings, width 40, height 12.
- `single_wave` - Adobe's documented recipe: Radius 100, Wave Width 95, static speed 0.
- `offcenter_drop` - drop at [0.3, 0.35], radius 80, asymmetric, faster speed 1.5.
- `frozen_trough` - static ripple with phase 90 degrees (starts at trough).

## Formula and usage notes
- `t = d / Rmax`; local wavelength `W0 * (1 - 0.6 t)`; `cycles = -(Rmax / (0.6 W0)) * ln(1 - 0.6 t)`; `phi = 2*pi*(cycles - wave_speed*time) + radians(ripple_phase)`; waveform `-sin(phi)`; envelope `smoothstep(0, 0.12, t) * (1 - smoothstep(0.82, 1, t))`.
- Symmetric: `delta = A * env * (-sin phi) * rhat`. Asymmetric adds `0.75 * A * env * (-cos phi) * tangential`.
- Bilinear clamped premultiplied sampling; out-of-range sample coordinates clamp to layer edges (no transparency). Alpha is displaced with RGB.
- For varying ripple speed, set `wave_speed: 0` and animate `ripple_phase` with linear keyframes (e.g. 0 -> 360 over 1 second at 30 fps gives 1 cycle/s).
- Output `rgba8`, dimensions same, single pass, closed-form per pixel with one bilinear 4-channel sample.
