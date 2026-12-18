# Turbulent Displace

NinoCut MainFX effect `com.themikudev.mainfx.turbulent_displace` (After Effects 27.0.1 Distort, catalog `fx-native-turbulent-displace`). Procedural distortion: no extra input image is required. Output is `rgba8`, same dimensions, premultiplied RGBA.

Turbulent Displace warps the layer with deterministic fractal noise (`fbm2`). Each output pixel computes a closed-form displacement vector from the noise and samples the premultiplied source bilinearly at `(x + dx, y + dy)` (inverse/displacement resampling), so RGB and alpha warp together.

## Formula (explicit NinoCut definition)

**Noise domain.** Let `S = max(Size, 1)`, center `C = (W/2, H/2)`, offset `O = Offset (Turbulence)`, and octave count `octs = round(clamp(Complexity, 1, 3))` (at most 3 octaves, enforced for fuel).

**Evolution.** Let `t = Evolution` in revolutions. With Cycle Evolution on: `t = mod(Evolution, max(Cycle, 0.01)) / max(Cycle, 0.01) * max(round(Cycle), 1)`. Then `angle = 2*pi*t` and the noise domain drifts on a circle: `rx = (px - Cx + Ox)/S + 0.75*(cos(angle) - 1)`, `ry = (py - Cy + Oy)/S + 0.75*sin(angle)`. Thus Evolution 0 leaves the field unshifted, animating Evolution smoothly morphs the turbulence like flowing water, and any integer number of turns returns seamlessly to the start (so Cycle Evolution loops at each Cycle boundary).

**Seeds.** `seedA = Random Seed * 7.13 + 11`, `seedB = Random Seed * 7.13 + 47`.

**Displacement types** (for sample point `(px, py)`, usually the output pixel; `A = Amount`):

| Type | dx, dy (in pixels) | fbm2 calls |
| --- | --- | --- |
| Turbulent | `dx = (2*fbm2(rx, ry, seedA, octs) - 1) * A`, `dy = (2*fbm2(rx + 31.7, ry + 17.3, seedB, octs) - 1) * A` | 2 |
| Bulge | `f0 = fbm2(rx, ry, seedA, octs)`, `fx = fbm2(rx + 1/S, ry, seedA, octs)`, `fy = fbm2(rx, ry + 1/S, seedA, octs)`; `dx = 12 * A * (fx - f0)`, `dy = 12 * A * (fy - f0)` | 3 |
| Twist | same forward-difference samples as Bulge, rotated 90 degrees: `dx = -12 * A * (fy - f0)`, `dy = 12 * A * (fx - f0)` | 3 |
| Turbulent Smoother | Turbulent evaluated at `(x - 0.25, y - 0.25)` and `(x + 0.25, y + 0.25)`, averaged | 4 |
| Bulge Smoother | Bulge evaluated at both sub-pixel taps, averaged | 6 |
| Twist Smoother | Twist evaluated at both sub-pixel taps, averaged | 6 |
| Vertical Displacement | `dx = 0`, `dy = (2*fbm2(rx, ry, seedA, octs) - 1) * A` | 1 |
| Horizontal Displacement | `dx = (2*fbm2(rx, ry, seedA, octs) - 1) * A`, `dy = 0` | 1 |
| Cross Displacement | `n = 2*fbm2(rx, ry, seedA, octs) - 1`; `dx = n * A`, `dy = n * A` (diagonal, both axes) | 1 |

Adobe states that fractal noise drives the displacement and that Smoother variants are smoother/slower versions of the base types, but does not publish the algorithm. The formulas above are the explicit NinoCut definitions; Bulge is the gradient (curl-free) field of a scalar fractal and Twist is its perpendicular (rotational) field, with gain 12 applied to the 1-pixel finite difference so Amount stays in pixel units.

**Pinning.** Fade distance `D = clamp(S, 1, 0.5 * max(min(W, H), 1))` pixels. Attenuation `att` is 1 for None; product of `smoothstep(0, D, x)`, `smoothstep(0, D, W-1-x)`, `smoothstep(0, D, y)`, `smoothstep(0, D, H-1-y)` for All Edges; `smoothstep(0, D, distance from layer center)` for Center; and the respective single smoothstep for Left/Right/Top/Bottom Edge. Final sampling coordinate: `(sx, sy) = (x + dx * att, y + dy * att)`.

**Resize Layer.** Fixed-frame interpretation: on = clamped bilinear sampling always (out-of-bounds coordinates replicate the layer edge so distorted content fills the frame); off = out-of-bounds coordinates become transparent `(0, 0, 0, 0)`. Bounds are checked with a 0.0005 px tolerance and sampling coordinates are clamped to `[0, W-1] x [0, H-1]` so boundary rows/columns are not lost to rounding; inside bounds the source is always sampled bilinearly with clamp wrapping.

## Defaults, ranges and NinoCut choices

Adobe does not document numeric defaults or ranges for these controls. NinoCut defaults: Turbulent, Amount 50 px (0..1000), Size 100 px (1..2000), Offset [0, 0] px, Complexity 2 (1..3), Evolution 0 rev (-1000..1000), Cycle Evolution off, Cycle 1 rev (0.01..100), Random Seed 0, Pinning None, Resize Layer off.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| displacement | enum | "Turbulent" | Turbulent, Bulge, Twist, Turbulent Smoother, Bulge Smoother, Twist Smoother, Vertical Displacement, Horizontal Displacement, Cross Displacement | Turbulence type. Turbulent uses a two-field vector fractal; Bulge uses the gradient of a scalar fractal; Twist uses its perpendicular; Smoother variants average two sub-pixel taps; Vertical/Horizontal displace on one axis; Cross displaces diagonally on both axes. |
| amount | float | 50 | 0..1000 (pixels) | Distortion amount in pixels (peak displacement scale; gradient-based Bulge/Twist apply a fixed gain of 12 to the 1-pixel fractal difference). |
| size | float | 100 | 1..2000 (pixels) | Scale of the fractal noise in pixels (one noise cell spans Size pixels). Larger values produce larger, smoother distorted areas. |
| offset_turbulence | vec2 | [0,0] | normalized vec2 (0..1 = layer) | Offset in pixels added to the sample position before dividing by Size; shifts which part of the fractal field is used. |
| complexity | float | 2 | 1..3 | Level of fractal detail: octaves = round(clamp(Complexity, 1, 3)), covering 1..3 fbm octaves (NinoCut caps at 3 octaves for fuel). Lower is smoother. |
| evolution | float | 0 | -1000..1000 (revolutions) | State of the turbulence over time in revolutions. The fractal domain follows a circular drift of 0.75 cells (plus 2*pi*turns), so animating Evolution smoothly changes the turbulence and loops at integer revolutions. |
| cycle_evolution | bool | false | bool | When on, wraps Evolution modulo Cycle so the fractal state loops; define keyframes over 0..Cycle revolutions for a seamless cycle. |
| cycle | float | 1 | 0.01..100 (revolutions) | Number of Evolution revolutions in one loop when Cycle Evolution is on. Wrapped evolution is scaled so each Cycle completion lands on an integer number of drift turns (round(Cycle)), keeping the loop seamless. |
| random_seed | float | 0 | -10000..10000 | Seed of the fractal noise. Animating it changes to an unrelated pattern each frame and flashes; animate Evolution instead for smooth motion. |
| pinning | enum | "None" | None, All Edges, Center, Left Edge, Right Edge, Top Edge, Bottom Edge | Attenuates displacement toward the pinned edge(s) or the layer center using a smoothstep fade over clamp(Size, 1, half the smaller frame dimension) pixels. |
| resize_layer | bool | false | bool | Fixed-frame interpretation: when on, out-of-bounds source samples clamp to the layer edge so distorted content fills the whole frame; when off, out-of-bounds samples become transparent. |

## Fuel and limits

- Per-pixel cost is closed-form: no loops except the internal fbm2 octave loop (1..3 octaves). Representative worst cases: Turbulent 2 fbm2 calls, Bulge/Twist 3, Turbulent Smoother 4, Bulge/Twist Smoother 6 (each up to 3 octaves = 18 value-noise octaves per pixel at Complexity 3). Lower Complexity or base (non-Smoother) types reduce fuel use on large frames.
- Engine fuel limit is 200M per frame; all presets render at 64x64 (verified with NinoCut 1.5.1). Measured limit: at 256x256 every fbm2-based preset already exceeds 200M fuel, because fbm2 octaves dominate cost; use smaller frames, lower Complexity or non-Smoother types for higher resolutions.
- Random Seed should not be animated for smooth motion (source warns it flashes); animate Evolution instead.
- Evolution uses a circular drift of the fractal domain in 2D noise, not a 3D noise slice; Cycle Evolution with any Cycle value lands on `round(Cycle)` whole drift turns at each wrap, so keyframes spanning 0..Cycle loop seamlessly.

## Presets

- **classic_turbulent**: Balanced two-field turbulence at Amount 24 px, Size 40 px, Complexity 2, edge-clamped so content fills the frame.
- **water_flow**: Smoother turbulence with 3 octaves, mid-evolution and a loop setup, pinned on the left edge.
- **funhouse_bulge**: Gradient-driven bulge distortion.
- **smooth_bulge**: Two-tap anti-aliased bulge distortion.
- **twist_swirl**: Rotational (perpendicular-gradient) twist distortion.
- **flag_vertical**: Vertical-only displacement pinned along the left edge like a flag.
- **horizontal_wave**: Horizontal-only displacement with clipped edges.
- **cross_ripple**: Diagonal cross displacement with all edges pinned.
