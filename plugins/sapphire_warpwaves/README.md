# WarpWaves

Clean-room NinoCut MainFX remake of the documented **Boris FX Sapphire 2027 WarpWaves** effect (plug-in id S_WarpWaves; Sapphire Distort / Warps & Shake category). Only public research documentation was used; no Sapphire source code was copied. Every formula or unit not stated in the docs is a clean-room choice listed below.

## Behavior

WarpWaves warps the source clip with a periodic plane-wave pattern. Amplitude sets distortion strength, Frequency sets how many waves fit across the frame, Angle rotates the wave pattern and propagation direction, and Displace Angle chooses whether the displacement pushes along the wave normal (compression-expansion, 0) or sideways across the wavefronts (90). Phase Start shifts the pattern and Phase Speed makes it travel automatically over time. Z Dist zooms the image before displacement, Wrap X/Y fill samples from outside the active box, and an optional matte scales warp amplitude.

## Inputs and output

- **source** (implicit, premultiplied RGBA8): the clip to warp.
- **matte** (optional extra input, role matte, RGBA8): documented Mask input, gated by **use_mask** (default false) because omitted optional inputs sample as zero in DSL v3. When on, the gray value (Luma or Alpha, optional Blur Mask and Invert Mask) scales warp amplitude by interpolating the sampled coordinate between the untouched source pixel and the fully warped coordinate.
- **Output**: rgba8, same dimensions, premultiplied RGBA clamped 0..1.

## Clean-room mapping

Pixel centers are (x, y), frame center c = ((width-1)/2, (height-1)/2), R = 0.5*min(width, height).

1. **Crop box.** Crop Left/Right/Top/Bottom (pixels, clamped 0..4096 and then to frame extent) define the active wrap domain [bx0..bx1] x [by0..by1]; with all crops 0 it is the whole frame.
2. **Z Dist.** With z = clamp(Z Dist, 0.001, 64), f = c + (p - c) * z. z > 1 samples farther out (image smaller); z < 1 enlarges. A slight zoom-in (z = 1.03..1.08) commonly hides border artifacts.
3. **Wave coordinates.** Normalize isotropic coordinates n = (f - c) / R. With a = radians(Angle), the along-wave coordinate is s = nx*cos(a) + ny*sin(a). At Angle 0 s = nx, so constant-phase wavefronts are vertical lines and positive Phase Speed makes them travel to the right. Positive angles rotate propagation clockwise on screen (y down); Angle 90 travels downward with horizontal wavefronts.
4. **Phase and waveform.** Phase in cycles is phi = Frequency * s - (Phase Start + Phase Speed * time); the waveform is sin(2*pi*phi), so Phase Start and Phase Speed are measured in cycles and cycles per second, and positive values translate the pattern in the direction of Angle. Frequency is clamped 0.01..128 cycles per R (docs default 8, range 0.1 or greater); Amplitude is clamped +/-8.
5. **Displacement.** Displacement magnitude in pixels is d = Amplitude * 0.25 * R * sin(2*pi*phi). The warp direction is radians(Angle + Displace Angle), giving displacement vector (cos, sin) * d. Displace Angle 0 pushes along the wave normal (compression-expansion waves); Displace Angle 90 pushes across the wavefronts (side-to-side shear). The sample coordinate is q = f + displacement. With Amplitude 0, q = f and only Z Dist applies.
6. **Matte scaling.** If use_mask is on, matte w at the output pixel (sigma = clamp(Blur Mask,0,8) * 0.5 * min(W,H) px; below 0.001 sigma one nearest tap, else a 5-tap cross with weights 1 and exp(-0.5); Invert Mask uses 1-w) scales the whole warp: final coordinate = p + (q - p) * w. A zero matte leaves the pixel untouched; when use_mask is off w = 1.
7. **Wrap and sampling.** With No, mapped coordinates outside [box_min - 0.5, box_max + 0.5) on either axis produce transparent black. Tile repeats the crop box; Reflect mirrors it with period 2*box size. The final value is one nearest source tap (input_* filter 0). All Opaque forces output alpha 1; Normal and As Premult keep premultiplied RGBA8 data.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| amplitude | float | 0.1 | -8..8 | Wave distortion strength; negative inverts the wave, 0 disables waves. |
| frequency | float | 8 | 0.01..128 cycles/R | Number of wave cycles per R = 0.5*min(W,H). |
| angle | float | 45 | -3600..3600 deg | Wave pattern rotation and propagation direction (0 = right, 90 = down). |
| displace_angle | float | 90 | -3600..3600 deg | Warp direction relative to Angle: 0 = compression-expansion, 90 = side-to-side. |
| phase_start | float | 0 | -1000..1000 cycles | Pattern shift along Angle. |
| phase_speed | float | 0 | -1000..1000 cycles/s | Automatic travel rate; effective phase = phase_start + phase_speed*time. |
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

- **default_waves**: documented defaults (Amplitude 0.1, Frequency 8, Angle 45, Displace Angle 90, Phase 0, Speed 0, Z Dist 1, Reflect/Reflect).
- **horizontal_flag**: 0.35 amplitude, 3.5 cycles/R, Angle 0, Displace Angle 0, Speed 0.4 cycles/s, Z Dist 1.05.
- **vertical_ripple**: 0.25 amplitude, 10 cycles/R downward, compression-expansion, Speed 0.8, Z Dist 1.03.
- **side_to_side**: 0.3 amplitude, 5 cycles/R, Angle 30, Displace Angle 90 lateral shear, Speed 0.5, Z Dist 1.05.
- **glass_ripple**: dense 16 cycles/R diagonal ripples, 0.55 amplitude, lateral displacement, Speed 1.2, Z Dist 1.08.
- **ink_twist**: 0.4 amplitude, 6 cycles/R at Angle 75 with 45-degree displacement and backward Speed -0.6, Z Dist 1.04.
- **transparent_wave**: No/No wrap with Z Dist 1.2 for transparent borders.

## Caps, approximations and fuel

- **Sampling and fuel**: single shader, no passes/buffers, exactly one nearest source tap per pixel. Early-outs: Amplitude 0 or an active matte of 0 skips all trig/wave math; out-of-bounds pixels with No wrap write zero without a source tap. Fuel linear in pixel count, HD-viable.
- **Approximations**: the sinusoidal waveform, R = 0.5*min(W,H) normalization, amplitude scale 0.25*R, phase in cycles (not radians), screen-clockwise positive Angle (y down), and Z Dist being scaled by the matte are clean-room reconstructions from documented descriptions; the official internal waveform/units are undocumented. High Frequency combined with high Amplitude produces sub-pixel folding that single nearest sampling does not filter.
- **Ranges and clean-room caps**: Amplitude +/-8, Frequency 0.01..128, Angle/Displace Angle +/-3600, Phase Start/Speed +/-1000, Z Dist 0.001..64, Blur Mask 0..8, crops 0..4096 px.
- **Not implemented / shared controls**: adaptive resampling (Filter on), Mocha tracking/masks, motion blur, OCIO color management, pixel-aspect overrides and host preset UI. Normal and As Premult coincide on premultiplied RGBA8.

## References

- Research summary: Boris FX Sapphire 2027 WarpWaves documentation (public docs, revision 9 November 2026), https://borisfx.com/documentation/sapphire/ae/warpwaves/
