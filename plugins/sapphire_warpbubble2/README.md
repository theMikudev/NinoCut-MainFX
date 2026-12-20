# WarpBubble2

Clean-room NinoCut MainFX remake of the documented **Boris FX Sapphire 2027 WarpBubble2** effect (plug-in id S_WarpBubble2; Sapphire Distort / Warps & Shake category). Only public research documentation was used; no Sapphire source code was copied. Every formula or unit not stated in the docs is a clean-room choice listed below.

## Behavior

WarpBubble2 distorts the source clip with two overlapping sets of bubble patterns, A and B, suitable for heat-diffusion or underwater looks. Each set has its own Amplitude, Frequency, Octaves, Seed, Shift Start and auto-animating Shift Speed; the two seed-driven fbm displacement fields are summed into one sampling offset. By default both sets use 4-cell 1-octave fields at 0.25 amplitude and drift in opposite horizontal directions (A Speed [0.1,0], B Speed [-0.1,0]). Z Dist zooms the image, Wrap X/Y and the Crop box control sampling outside the active rectangle, and an optional matte scales warp amplitude.

## Inputs and output

- **source** (implicit, premultiplied RGBA8): the clip to warp.
- **matte** (optional extra input, role matte, RGBA8): documented Mask input, gated by **use_mask** (default false) because omitted optional inputs sample as zero in DSL v3. When on, the gray value (Luma or Alpha, optional Blur Mask and Invert Mask) scales warp amplitude by interpolating the sampled coordinate between the untouched source pixel and the fully warped coordinate.
- **Output**: rgba8, same dimensions, premultiplied RGBA clamped 0..1.

## Clean-room mapping

Pixel centers are (x, y), frame center c = ((width-1)/2, (height-1)/2), m = min(width, height).

1. **Crop box.** Crop Left/Right/Top/Bottom (pixels, clamped 0..4096 and then to frame extent) define the active wrap domain [bx0..bx1] x [by0..by1]; all crops 0 is the whole frame.
2. **Z Dist and isotropic coordinates.** With z = clamp(Z Dist, 0.001, 64), f = c + (p - c) * z; normalized coordinates are u = (fx - cx)/m and v = (fy - cy)/m. z > 1 samples farther out (image smaller); z < 1 enlarges.
3. **Per-set noise lookup.** For set K in {A, B} with shift vector sK = K Shift Start + K Speed * time (both components in min-dimension units; x and y use the same isotropic scale, 1.0 = m), shifted coordinates are (u - sK.x, v - sK.y), multiplied by K Frequency (cycles per m, clamped 0.01..128). Subtracting the shift means positive x speed drifts the pattern toward +x; default A speed +0.1 and B speed -0.1 therefore slide A right and B left. Octaves are clamped to 1..8 in the shader because fbm2 supports at most 8 (docs allow 1..10); seeds are clamped 0..1000.
4. **Two fbm channels per set.** Each set generates two deterministic scalar fields from `fbm2(x, y, seed+1, octaves)` and `fbm2(x+17.31, y-9.73, seed+53, octaves)`, each mapped from [0,1) to [-1,1). The set's displacement vector in pixels is K Amplitude * 0.15 * m * (n1, n2), with K Amplitude clamped +/-4. A zero amplitude disables that set and skips its noise evaluation.
5. **Overlapping sets.** The total displacement is dispA + dispB (additive superposition in a single warp), and the sample coordinate is q = f + dispA + dispB. Both sets are evaluated at the same Z Dist coordinate rather than chained, so they overlap as two bubble patterns over the same image.
6. **Matte scaling.** If use_mask is on, matte w at the output pixel (sigma = clamp(Blur Mask,0,8) * 0.5 * m pixels; below 0.001 sigma one nearest tap, else a 5-tap cross with weights 1 and exp(-0.5); Invert Mask uses 1-w) scales the whole warp: final coordinate = p + (q - p) * w. A zero matte leaves the pixel untouched; when use_mask is off w = 1.
7. **Wrap and sampling.** With No, mapped coordinates outside [box_min - 0.5, box_max + 0.5) on either axis produce transparent black. Tile repeats the crop box; Reflect mirrors it with period 2*box size. The final value is one nearest source tap (input_* filter 0). All Opaque forces output alpha 1; Normal and As Premult keep premultiplied RGBA8 data.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| a_amplitude | float | 0.25 | -4..4 | First bubble set amplitude; 0 disables set A. |
| a_frequency | float | 4 | 0.01..128 cells/min | Noise cells per min(W,H) for set A. |
| a_octaves | int | 1 | 1..10 (shader 1..8) | fbm noise octaves for set A. |
| a_seed | float | 0.23 | 0..1000 | Deterministic seed for set A. |
| a_shift_start | vec2 | [0,0] | any | Static translation of set A in min-dimension units. |
| a_shift_speed | vec2 | [0.1,0] | any | Auto drift speed of A in min-dimension units per second; +x drifts pattern right. |
| b_amplitude | float | 0.25 | -4..4 | Second bubble set amplitude; 0 disables set B. |
| b_frequency | float | 4 | 0.01..128 cells/min | Noise cells per min(W,H) for set B. |
| b_octaves | int | 1 | 1..10 (shader 1..8) | fbm noise octaves for set B. |
| b_seed | float | 0.34 | 0..1000 | Deterministic seed for set B. |
| b_shift_start | vec2 | [0,0] | any | Static translation of set B in min-dimension units. |
| b_shift_speed | vec2 | [-0.1,0] | any | Auto drift speed of B in min-dimension units per second; -x drifts pattern left. |
| z_dist | float | 1 | 0.001..64 | Zoom about frame center before displacement. |
| wrap_x / wrap_y | enum | "Reflect" | No, Tile, Reflect | Out-of-bounds access inside the crop box. |
| filter | bool | true | | Accepted for parity; no-op (one nearest tap). |
| opacity | enum | "Normal" | All Opaque, Normal, As Premult | All Opaque forces alpha 1; Normal and As Premult coincide. |
| use_mask | bool | false | | Enables matte amplitude scaling. |
| mask_use | enum | "Luma" | Luma, Alpha | Matte channel interpretation. |
| blur_mask | float | 0 | 0..8 | Softens the matte (5-tap cross). |
| invert_mask | bool | false | | Uses 1 - matte. |
| crop_left / crop_right / crop_top / crop_bottom | float | 0 | 0..4096 px | Crops the active processing/wrap box. |

## Presets

- **default_bubbles2**: documented defaults (A/B amplitude 0.25, frequency 4, 1 octave, seeds 0.23/0.34, shifts [0,0], A Speed [0.1,0], B Speed [-0.1,0], Z Dist 1, Reflect/Reflect).
- **heat_diffusion**: soft 2-octave shimmer, A 0.18 at 3 cells drifting [0.05,0.02], B 0.2 at 2.2 cells drifting [-0.04,0.03], Z Dist 1.02.
- **underwater**: 3-octave refraction, A 0.32 at 5 cells drifting [0.12,0.04], B 0.28 at 3.5 cells drifting [-0.1,-0.03], Z Dist 1.06.
- **glass_boil**: dense 2-octave 9-cell fields at 0.45/0.4 amplitude sliding +/-0.15 horizontally, Z Dist 1.04.
- **slow_mirage**: broad 3-octave 2/1.5-cell fields at 0.12/0.14 drifting slowly, Z Dist 1.03.
- **turbulent_water**: A 0.3, 8 cells, 3 octaves drifting [0.2,0.1]; B 0.25, 6 cells, 2 octaves drifting [-0.15,0.05]; Z Dist 1.08.
- **transparent_boil**: 2-octave 4/3-cell fields with No/No wrap and Z Dist 1.25 for transparent borders.

## Caps, approximations and fuel

- **Sampling and fuel**: single shader, no passes/buffers, exactly one nearest source tap per pixel. Noise work is 2 fbm2 calls per active set, each summing clamp(Octaves,1,8) value-noise octaves: defaults (both 1 octave) evaluate 4 fbm2 octave units per pixel; worst case (both at 8 effective octaves) is 32 octave units per pixel. Fuel is linear in pixel count but scales with octave count, so prefer 1..3 octaves on HD/large frames and raise octaves sparingly; the SDK 1.8.0 per-pixel fuel allowance is designed to cover bounded shaders, and if a job exhausts fuel lower octaves or resolution. Early-outs: both amplitudes 0, or active matte 0, skips all fbm math (Z Dist/crop/wrap still apply); a zero-amplitude set skips its own noise pair; out-of-bounds pixels under No write zero without a source tap.
- **Approximations**: the two-channel fbm displacement construction, seed offsets (+1/+53 and coordinate shifts +17.31/-9.73), amplitude scale 0.15*min(W,H), frequency normalization to min(W,H), shift units (min-dimension units with subtraction from the lookup), additive superposition of both sets in one tap, fbm2 8-octave ceiling, and Z Dist being scaled by the matte are clean-room reconstructions from documented descriptions; the official internal noise generator and formulas are undocumented.
- **Ranges and clean-room caps**: amplitudes +/-4 (docs any), frequencies 0.01..128, octaves 1..10 (8 effective), seeds 0..1000, Z Dist 0.001..64, Blur Mask 0..8, crops 0..4096 px.
- **Not implemented / shared controls**: adaptive resampling (Filter on), Mocha tracking/masks, motion blur, OCIO color management, pixel-aspect overrides and host preset UI. Normal and As Premult coincide on premultiplied RGBA8.

## References

- Research summary: Boris FX Sapphire 2027 WarpBubble2 documentation (public docs, revision 9 November 2026), https://borisfx.com/documentation/sapphire/ae/warpbubble2/
