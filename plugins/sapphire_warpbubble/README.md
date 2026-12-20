# WarpBubble

Clean-room NinoCut MainFX remake of the documented **Boris FX Sapphire 2027 WarpBubble** effect (plug-in id S_WarpBubble; Sapphire Distort / Warps & Shake category). Only public research documentation was used; no Sapphire source code was copied. Every formula or unit not stated in the docs is a clean-room choice listed below.

## Behavior

WarpBubble displaces the source with a smooth, seeded, multi-octave noise field, producing heat-diffusion or underwater looks. Amplitude controls distortion strength, Frequency and Frequency Rel X set the bubble size and aspect, Octaves add finer fractal detail, and Shift Start / Shift Speed translate the pattern over time. Z Dist zooms the source, Wrap X/Y chooses how samples outside the source are filled, and the optional matte scales the warp amplitude.

## Inputs and output

- **source** (implicit, premultiplied RGBA8): the clip to warp.
- **matte** (optional extra input, role matte, RGBA8): documented Mask input. Because omitted optional inputs sample as zero in DSL v3, mask weighting is gated by **use_mask** (default false). The monochrome matte scales warp amplitude by moving the sample coordinate between the untouched source and the warped coordinate (gray values scale amplitude rather than cross-fading colors).
- **Output**: rgba8, same dimensions, premultiplied RGBA clamped 0..1.

## Clean-room mapping

Pixel centers are (x, y), frame size is (width, height), c = ((width-1)/2, (height-1)/2), m = min(width, height).

1. **Z Dist.** Base sample coordinate b = c + ((x,y) - c) * ZDist, so ZDist > 1 samples farther from center and shrinks the image; ZDist < 1 zooms in.
2. **Pattern coordinates.** With Shift = Shift Start + Shift Speed * time (time in seconds, frame units: x in frame widths, y in frame heights), u = (b - c)/m + Shift. u is rotated by Rotate Warp Dir (degrees) and scaled by Frequency (cells per m) and, on x only, Frequency Rel X, giving noise coordinates.
3. **Noise field.** Two normalized fbm fields are evaluated: n1 = 2*fbm2(nx, ny, seed+1, octaves) - 1 and n2 = 2*fbm2(nx+17.31, ny-9.73, seed+53, octaves) - 1. The (n1,n2) vector is rotated back by Rotate Warp Dir, giving displacement d.
4. **Displacement.** Warped coordinate f = b + d * (Amplitude * m * 0.25). At defaults Amplitude 0.25 the maximum offset is 0.0625*m pixels per axis.
5. **Matte amplitude.** Effective weight w = mask (1 when use_mask is off). Final coordinate q = mix((x,y), f, w): a black matte (w = 0) leaves the pixel untouched, gray scales amplitude continuously.
6. **Wrap and sampling.** Out-of-bounds behavior is applied per axis: No leaves the domain [0,width-0.5) x [0,height-0.5) and writes transparent black (0,0,0,0); Tile wraps with period width/height; Reflect mirrors with period 2*width/2*height. The wrapped coordinate is sampled with one nearest source tap (filter 0, clamp within normalized range) and clamped 0..1. All Opaque forces output alpha 1; Normal and As Premult preserve premultiplied RGBA8.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| amplitude | float | 0.25 | -4..4 | Scales the amount of warping distortion. Positive and negative values invert the displacement field; 0 disables the noise displacement. Docs default 0.25, range any; clean-room UI cap +/-4. |
| frequency | float | 16 | 0.01..128 | Frequency of the noise pattern in noise cells per minimum frame dimension. Increase for more, smaller bubbles; decrease for fewer, larger bubbles. Docs default 16, range 0.01 or greater; clean-room cap 128. |
| frequency_rel_x | float | 1 | 0.01..16 | Relative horizontal frequency. Increase for taller bubbles, decrease for wider ones. Docs default 1, range 0.01 or greater; clean-room cap 16. |
| octaves | int | 1 | 1..10 | Number of summed noise octaves where each octave doubles frequency and halves amplitude. Docs default 1, range 1 to 10; the shader clamps to 8 because fbm2 supports at most 8 octaves (9-10 act as 8). |
| seed | float | 0.23 | 0..1000 | Seed value for the deterministic noise generator. Different seeds give different bubble patterns; the same seed is repeatable. Docs default 0.23, range 0 or greater; clean-room cap 1000. |
| rotate_warp_dir | float | 0 | -3600..3600 | Rotation angle in degrees of the noise lattice and warping directions. Docs default 0, range any; clean-room cap +/-3600. |
| shift_start | vec2 | [0,0] | any | Translation of the bubble pattern in frame units (x in frame widths, y in frame heights), animated by time. Docs default [0 0], range any. |
| shift_speed | vec2 | [0.1,0] | any | Automatic pattern shift speed in frame units per second: shift = shift_start + shift_speed * time. Set to [0,0] and animate shift_start for exact variable-speed control. Docs default [0.1 0], range any. |
| z_dist | float | 1 | 0.001..64 | Scales the distance of the image about the frame center. Greater than 1 samples farther out and makes the image smaller; less than 1 zooms in. Docs default 1, range 0.001 or greater; clean-room cap 64. |
| wrap_x | enum | "Reflect" | No, Tile, Reflect | Horizontal out-of-bounds access: No = transparent/black beyond source borders, Tile = repeat copies, Reflect = mirrored copies (period 2*width). Docs default depends on effect. |
| wrap_y | enum | "Reflect" | No, Tile, Reflect | Vertical out-of-bounds access: No = transparent/black beyond source borders, Tile = repeat copies, Reflect = mirrored copies (period 2*height). Docs default depends on effect. |
| filter | bool | true | undefined..undefined | Documented adaptive resampling toggle. Accepted for parity but a no-op in this clean-room build: sampling is always a single nearest source tap (input_* filter 0) to stay within SDK 1.8.0 fuel; prefilter the source externally if smoother edges are needed. |
| opacity | enum | "Normal" | All Opaque, Normal, As Premult | Opacity/transparency handling. All Opaque forces output alpha 1; Normal and As Premult both sample and output the working premultiplied RGBA8 data unchanged (they coincide in this single-sample nearest warp). |
| use_mask | bool | false | undefined..undefined | NinoCut adaptation: enables the optional matte input because omitted optional inputs sample as zero in DSL v3. Keep off when no matte is supplied. When on, the monochrome matte scales the warp amplitude by interpolating the sample coordinate between the untouched source and the warped coordinate. |
| mask_use | enum | "Luma" | Luma, Alpha | How the matte becomes a monochrome mask: Luma = Rec.709 luminance (0.2126R + 0.7152G + 0.0722B) of matte RGB; Alpha = matte alpha channel. Active only when use_mask is on. |
| blur_mask | float | 0.05 | 0..8 | Softens the matte before use. Clean-room approximation: sigma = blur_mask * 0.5 * min(width,height) pixels; below 0.001 sigma a single nearest matte tap is used, otherwise a fixed 5-tap cross (center plus +/-sigma on each axis) with Gaussian weights 1 and exp(-0.5). Docs default 0, range 0 or greater; clean-room cap 8. Active only when use_mask is on. |
| invert_mask | bool | false | undefined..undefined | Inverts the matte (1 - mask) so the effect is strongest where the matte is black instead of white. Active only when use_mask is on. |

## Presets

- **default_bubbles**: Documented Sapphire 2027 defaults: amplitude 0.25, frequency 16, 1 octave, seed 0.23, shift speed [0.1,0] moving right, Reflect wrap.
- **heat_haze**: Soft slow heat-haze shimmer: low amplitude, broad 3-octave noise drifting upward-right.
- **underwater**: Underwater refraction: stronger 4-octave distortion rotated 20 degrees with diagonal drift and slight zoom-in to hide borders.
- **glass_bubbles**: Wide, tall bubbles from reduced horizontal frequency with 2 octaves and a fresh seed.
- **strong_ripple**: Heavy 3-octave ripple rotated 45 degrees for stylized liquid distortion.
- **transparent_drift**: No-wrap variant: Z Dist 1.15 zoom-out with No/No wrap so exposed borders become transparent.

## Caps, approximations and fuel

- **Sampling**: one spatial nearest source sample per pixel (input_* filter 0, four channel reads), single shader, no passes or buffers. The documented **Filter** toggle is accepted for parity but is a no-op; prefilter the source externally if smoother edges are needed.
- **Noise**: Sapphire's noise basis is undocumented. This build uses two deterministic value-noise fbm2 fields with seeds seed+1 and seed+53 and a clean-room displacement scale Amplitude * min(W,H) * 0.25. Frequency is in noise cells per minimum frame dimension. Shift Start and Shift Speed are expressed in frame units (x in frame widths, y in frame heights); Shift Speed is multiplied by render time in seconds.
- **Early-outs**: when use_mask is on and the matte is 0, the whole warp is skipped and the original pixel (or alpha 1 for All Opaque) is returned. When Amplitude is 0 the noise is skipped and only the Z Dist / Shift-free identity mapping is sampled.
- **Octaves**: manifest accepts 1..10 per docs; the shader clamps to 8 (fbm2 maximum, octaves 9-10 behave as 8). Default is 1 octave, which is cheap; high octave counts multiply per-pixel noise work (2 fbm2 evaluations per pixel) and are the main fuel driver.
- **Matte**: optional, sampled only when use_mask is true. Sigma = blur_mask * 0.5 * min(width,height) pixels; below 0.001 sigma one nearest matte tap is used, otherwise a fixed 5-tap cross with Gaussian weights 1 and exp(-0.5) (approximation of Blur Matte, not an exact separable Gaussian). At most 5 matte taps per pixel.
- **Ranges and clean-room caps**: Amplitude clamped to +/-4; Frequency 0.01..128; Frequency Rel X 0.01..16; Seed 0..1000; Rotate Warp Dir capped +/-3600 degrees; Z Dist 0.001..64.
- **Not implemented / shared controls**: Crop Input Parameters (Crop Top/Bottom/Left/Right), Mocha tracking/masks, motion blur, OCIO color management, pixel-aspect overrides, Load/Save Preset UI and widgets are host/UI features outside this single-frame clean-room effect. Shared Matte is replaced by the optional gated matte. Normal and As Premult coincide because warping operates on premultiplied RGBA8.
- **Fuel**: default path (no mask, 1 octave) is two single-octave fbm2 evaluations, a few trig ops, two fbm2 calls and one nearest source tap per pixel. Fuel stays linear in pixel count; octaves above 1 and mask blur add bounded constant work.

## References

- Research summary: Boris FX Sapphire 2027 WarpBubble documentation (public docs, revision 9 November 2026), https://borisfx.com/documentation/sapphire/ae/warpbubble/
