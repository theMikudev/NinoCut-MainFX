# Ripple

NinoCut MainFX effect `com.themikudev.mainfx.ripple` (After Effects 27.0.1 Distort, catalog `fx-native-ripple`).

Ripple creates concentric circular ripples centered on Center Of Ripple, moving outward (or inward) automatically with Wave Speed like a stone dropped in a pond, or statically via Ripple Phase. Radius limits how far the ripples travel and ripples become smaller farther from the center. Output is `rgba8` with unchanged dimensions; premultiplied RGBA is resampled together (alpha is displaced with RGB).

## Formula (explicit NinoCut definition)
Adobe documents the controls and qualitative behavior (Radius as a percentage of image size, 0 = no ripples, ripples become smaller farther out, positive Wave Speed moves outward, negative inward, 0 freezes, Phase 0 = midpoint of downward slope, 90 = trough) but not the internal displacement formula, numeric defaults or ranges. NinoCut uses this analytic concentric wave model (pixels, y down):

- **Ripple radius**: `E = 0.5 * min(width, height)`; `Rmax = (clamp(Radius, 0, 500) / 100) * E`. With a centered ripple, Radius 100 reaches the nearest layer edge. If `Rmax <= 0` or `d = hypot(p - c) >= Rmax`, the pixel is unchanged.
- **Normalized distance**: `t = clamp(d / Rmax, 0, 1)`.
- **Analytic phase with shrinking wavelength**: with `W0 = max(Wave Width, 1)` and fixed curvature `a = 0.6`, the local wavelength is `W(t) = W0 * (1 - a * t)` (full width at the center, shrinking linearly to `0.4 * W0` at the outer edge). Integrating local spatial frequency `1 / W(t)` gives the cycle count
  `cycles(t) = -(Rmax / (a * W0)) * ln(1 - a * t)`.
  With `S = Wave Speed` (cycles/second), `time` = frame / fps (seconds), and `P = radians(Ripple Phase)`:
  `phi(p, t) = 2*pi * (cycles(t) - S * time) + P`.
  Positive S moves crests outward (cycles increase with time as t increases); negative S moves them toward the center; S = 0 leaves only P (keyframe Ripple Phase to vary speed).
- **Waveform and envelope**: `w(phi) = -sin(phi)` so Phase 0 starts at the midpoint of the downward slope and Phase 90 starts at the trough (-1), matching Adobe's documented phase examples. Envelope `env(t) = smoothstep(0, 0.12, t) * (1 - smoothstep(0.82, 1, t))` pins the ripple smoothly at the center and fades it to zero before Rmax.
- **Displacement**: with radial unit vector `rhat = (p - c) / d` and tangential unit vector `that = (-rhat.y, rhat.x)`, amplitude `A = Wave Height * env(t)`:
  - **Symmetric**: `delta = A * w(phi) * rhat` (outward/inward radial travel only).
  - **Asymmetric**: `delta = A * (w(phi) * rhat + 0.75 * w(phi + pi/2) * that)`; `w(phi + pi/2) = -cos(phi)`. The lateral quadrature component adds circular/lateral motion and makes the displacement magnitude range over 0.75..1.25 x Wave Height (more distortion than Symmetric).
- **Sampling**: `q = p + delta`, bilinear filtered with clamped addressing (`wrap = clamp`); coordinates are clamped to `[0, width - 1] x [0, height - 1]`, so pixels displaced past the layer edge clamp to the border color (no transparency is introduced). Premultiplied RGBA is resampled together.

## Defaults and limits (NinoCut choices)
Adobe does not publish numeric defaults or ranges. NinoCut defaults: Radius 100%, Center Of Ripple [0.5, 0.5], Type Of Conversion Asymmetric, Wave Speed 1 cycle/s, Wave Width 80 px, Wave Height 20 px, Ripple Phase 0 degrees. Manifest ranges: Radius 0..500%, Wave Speed -20..20 cycles/s, Wave Width 1..4096 px, Wave Height 0..1000 px, Ripple Phase -3600..3600 degrees. Radius 0 disables ripples; Wave Height 0 is identity. The curvature `a = 0.6` and envelope breakpoints (0.12, 0.82..1.0) are fixed NinoCut choices. Output stays within source dimensions.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| radius | float | 100 | 0..500 (%) | Distance the ripples travel from the center, as a percentage of half the shorter layer dimension E = 0.5 * min(width, height). 100 reaches the nearest layer edge from a centered ripple; 0 disables all ripples. |
| center | vec2 | [0.5,0.5] | normalized vec2 (0..1 = layer) | Center of the concentric ripples in normalized layer coordinates (multiplied by width/height). |
| type_of_conversion | enum | "Asymmetric" | Asymmetric, Symmetric | Symmetric displaces pixels only radially outward along the local radial unit vector. Asymmetric adds a 0.75x tangential (lateral) quadrature component, producing more distortion and circular/lateral motion. |
| wave_speed | float | 1 | -20..20 (cycles/second) | Automatic ripple speed in wave cycles per second, driven deterministically by frame time (time = frame / fps). Positive values move ripples outward, negative values move them toward the center, 0 freezes automatic motion; keyframe ripple_phase with wave_speed 0 to vary speed. |
| wave_width | float | 80 | 1..4096 (pixels) | Peak-to-peak distance W0 in pixels at the ripple center. The local wavelength shrinks linearly with normalized radius to 0.4 * W0 at the outer edge of the ripple radius. |
| wave_height | float | 20 | 0..1000 (pixels) | Peak displacement amplitude in pixels. Symmetric displacement ranges over +/- Wave Height; Asymmetric combines radial and 0.75x lateral components (magnitude 0.75..1.25 x Wave Height). |
| ripple_phase | float | 0 | -3600..3600 (degrees) | Point along the waveform where a cycle begins. 0 starts at the midpoint of the downward slope, 90 starts at the lowest point (trough), 180 at the midpoint of the upward slope. Animatable; set wave_speed to 0 and keyframe this to vary speed. |

## Presets
| Preset | Description |
| --- | --- |
| pond_ripple | Default-like concentric ripples expanding from the layer midpoint. |
| symmetric_rings | Clean outward-only symmetric rings with tighter spacing. |
| single_wave | Adobe documented single-wave recipe: Radius 100 with Wave Width in 90-100 px. |
| offcenter_drop | Drop off-center in the upper-left with faster asymmetric ripples. |
| frozen_trough | Static ripple (speed 0) with Ripple Phase 90 degrees starting at its trough. |

## Notes and limitations
- Every pixel is evaluated in closed form: one `log`, one `sin`, one `cos`, one `hypot` and one bilinear 4-channel sample (no loops or extra taps), comfortably inside the 200M per-frame fuel budget.
- Wave Speed is automatically animated by frame time; no keyframes are needed. For speed changes set `wave_speed` to 0 and keyframe `ripple_phase` (e.g. 0 -> 360 over 30 frames with linear interpolation).
- Because sampling is clamped, large Wave Height near layer borders stretches edge pixels rather than making the layer transparent.
- `type_of_conversion` is a static enum; animate Wave Height, Radius, Wave Width, Wave Speed, Ripple Phase and Center for evolving water effects.

## Build
`Build.exe --dir plugins\ripple --check --json` then `Build.exe --dir plugins\ripple --json`.
License MIT. Original NinoCut DSL v3 implementation.
