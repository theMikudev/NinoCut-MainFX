# WarpWaves2

Clean-room NinoCut MainFX remake of the documented **Boris FX Sapphire 2027 WarpWaves2** effect (plug-in id S_WarpWaves2; Sapphire Distort / Warps & Shake category). Only public research documentation was used; no Sapphire source code was copied. Every formula or unit not stated in the docs is a clean-room choice listed below.

## Behavior

WarpWaves2 warps the source clip with two overlapping sets of travelling wave patterns, A and B. Each set has its own Amplitude, Frequency, Angle, Displace Angle, Phase Start and Phase Speed. Their displacement vectors are summed and the result is sampled once per pixel. Set A defaults to 6 cycles at 45 degrees moving forward at 1 cycle/s; set B defaults to 3 cycles at 15 degrees moving backward at -1 cycle/s, giving overlapping counter-travelling ripples. Z Dist zooms the image before displacement, Wrap X/Y handle off-box samples, and an optional matte scales warp amplitude.

## Inputs and output

- **source** (implicit, premultiplied RGBA8): the clip to warp.
- **matte** (optional extra input, role matte, RGBA8): documented Mask input, gated by **use_mask** (default false) because omitted optional inputs sample as zero in DSL v3. When on, the gray value (Luma or Alpha, optional Blur Mask and Invert Mask) scales warp amplitude by interpolating the sampled coordinate between the untouched source pixel and the fully warped coordinate.
- **Output**: rgba8, same dimensions, premultiplied RGBA clamped 0..1.

## Clean-room mapping

Pixel centers are (x, y), frame center c = ((width-1)/2, (height-1)/2), R = 0.5*min(width, height).

1. **Crop box.** Crop Left/Right/Top/Bottom (pixels, clamped 0..4096 and then to frame extent) define the active wrap domain [bx0..bx1] x [by0..by1]; all crops 0 is the whole frame.
2. **Z Dist.** With z = clamp(Z Dist, 0.001, 64), f = c + (p - c) * z. z > 1 samples farther out (image smaller); z < 1 enlarges. A slight zoom-in (1.03..1.08) helps hide edge artifacts.
3. **Isotropic coordinates.** n = (f - c) / R. For each set K in {A, B} with angle aK = radians(K Angle), the along-wave coordinate is sK = nx*cos(aK) + ny*sin(aK). Angle 0 makes vertical wavefronts travelling right; Angle 90 makes horizontal wavefronts travelling down (positive angles clockwise on screen).
4. **Per-set phase and displacement.** Phase in cycles is phiK = K Frequency * sK - (K Phase Start + K Phase Speed * time); the waveform is sin(2*pi*phiK). Frequencies are clamped 0.01..128 cycles per R and amplitudes +/-8. Displacement magnitude in pixels is dK = K Amplitude * 0.25 * R * sin(2*pi*phiK), directed along radians(K Angle + K Displace Angle). Displace Angle 0 pushes along the wave normal (compression-expansion); 90 pushes across the wavefronts (side-to-side). A zero amplitude disables that set and skips its trigonometric math.
5. **Combined warp.** Displacement = dispA + dispB; sample coordinate q = f + dispA + dispB. The two patterns therefore overlap and interfere in a single nearest source tap (rather than sequential resampling).
6. **Matte scaling.** If use_mask is on, matte w at the output pixel (sigma = clamp(Blur Mask,0,8) * 0.5 * min(W,H) px; below 0.001 sigma one nearest tap, else a 5-tap cross with weights 1 and exp(-0.5); Invert Mask uses 1-w) scales the whole warp: final coordinate = p + (q - p) * w. A zero matte leaves the pixel untouched; when use_mask is off w = 1.
7. **Wrap and sampling.** With No, mapped coordinates outside [box_min - 0.5, box_max + 0.5) on either axis produce transparent black. Tile repeats the crop box; Reflect mirrors it with period 2*box size. The final value is one nearest source tap (input_* filter 0). All Opaque forces output alpha 1; Normal and As Premult keep premultiplied RGBA8 data.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| a_amplitude | float | 0.06 | -8..8 | Wave set A strength; 0 disables A. |
| a_frequency | float | 6 | 0.01..128 cycles/R | Waves per R for set A. |
| a_angle | float | 45 | -3600..3600 deg | Wave/propagation angle of set A. |
| a_displace_angle | float | 0 | -3600..3600 deg | Warp direction of A relative to its Angle. |
| a_phase_start | float | 0 | -1000..1000 cycles | Phase shift of A along its Angle. |
| a_phase_speed | float | 1 | -1000..1000 cycles/s | Auto travel of A along its Angle. |
| b_amplitude | float | 0.12 | -8..8 | Wave set B strength; 0 disables B. |
| b_frequency | float | 3 | 0.01..128 cycles/R | Waves per R for set B. |
| b_angle | float | 15 | -3600..3600 deg | Wave/propagation angle of set B. |
| b_displace_angle | float | 0 | -3600..3600 deg | Warp direction of B relative to its Angle. |
| b_phase_start | float | 0 | -1000..1000 cycles | Phase shift of B along its Angle. |
| b_phase_speed | float | -1 | -1000..1000 cycles/s | Auto travel of B along its Angle (opposite to A by default). |
| z_dist | float | 1 | 0.001..64 | Zoom about frame center before wave displacement. |
| wrap_x / wrap_y | enum | "Reflect" | No, Tile, Reflect | Out-of-bounds access inside the crop box. |
| filter | bool | true | | Accepted for parity; no-op (one nearest tap). |
| opacity | enum | "Normal" | All Opaque, Normal, As Premult | All Opaque forces alpha 1; Normal and As Premult coincide. |
| use_mask | bool | false | | Enables matte amplitude scaling. |
| mask_use | enum | "Luma" | Luma, Alpha | Matte channel interpretation. |
| blur_mask | float | 0 | 0..8 | Softens the matte (5-tap cross). |
| invert_mask | bool | false | | Uses 1 - matte. |
| crop_left / crop_right / crop_top / crop_bottom | float | 0 | 0..4096 px | Crops the active processing/wrap box. |

## Presets

- **default_waves2**: documented defaults (A: 0.06, 6 cycles, 45 deg, displace 0, speed 1; B: 0.12, 3 cycles, 15 deg, displace 0, speed -1; Z Dist 1; Reflect/Reflect).
- **cross_ripple**: perpendicular compression-expansion sets (A: 0.15, 8 cycles, 0 deg, speed 1; B: 0.15, 5 cycles, 90 deg, speed -1; Z Dist 1.06).
- **diamond_lattice**: +/-45 degree sets at 6 cycles per R drifting in opposite directions (Z Dist 1.08).
- **shear_mesh**: both sets at Displace Angle 90 (A: 4 cycles at 20 deg speed 0.5; B: 7 cycles at -35 deg speed -0.4; Z Dist 1.06).
- **ocean_swell**: slow 3-cycle swell plus faster 9-cycle lateral chop at 35 degrees (Z Dist 1.05).
- **counter_travel**: identical 12-cycle sets at 60 degrees travelling at +2 and -2 cycles/s for standing-wave shimmer (Z Dist 1.04).
- **transparent_cross**: crossed +/-30 degree waves with No/No wrap and Z Dist 1.25 for transparent borders.

## Caps, approximations and fuel

- **Sampling and fuel**: single shader, no passes/buffers, exactly one nearest source tap per pixel. Early-outs: if both amplitudes are 0, or an active matte is 0, all trigonometric math is skipped (Z Dist/crop/wrap still apply); within the wave block a zero-amplitude set skips its own trig pair; out-of-bounds pixels with No wrap write zero without a source tap. Fuel linear in pixel count, HD-viable.
- **Approximations**: sinusoidal waveform, R = 0.5*min(W,H) normalization, amplitude scale 0.25*R, phase in cycles, clockwise screen-angle convention, additive superposition of both displacement vectors in one tap, and Z Dist being scaled by the matte are clean-room reconstructions from documented descriptions; the official internal formulas/units are undocumented. High Frequency combined with high Amplitude produces sub-pixel folding that single nearest sampling does not filter.
- **Ranges and clean-room caps**: amplitudes +/-8, frequencies 0.01..128, angles/displace angles +/-3600, phase start/speed +/-1000, Z Dist 0.001..64, Blur Mask 0..8, crops 0..4096 px.
- **Not implemented / shared controls**: adaptive resampling (Filter on), Mocha tracking/masks, motion blur, OCIO color management, pixel-aspect overrides and host preset UI. Normal and As Premult coincide on premultiplied RGBA8.

## References

- Research summary: Boris FX Sapphire 2027 WarpWaves2 documentation (public docs, revision 9 November 2026), https://borisfx.com/documentation/sapphire/ae/warpwaves2/
