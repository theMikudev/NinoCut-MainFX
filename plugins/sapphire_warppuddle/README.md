# WarpPuddle

Clean-room NinoCut MainFX remake of the documented **Boris FX Sapphire 2027 WarpPuddle** effect (plug-in id S_WarpPuddle; Sapphire Distort / Warps & Shake category). Only public research documentation was used; no Sapphire source code was copied. Every formula or unit not stated in the docs is a clean-room choice listed below.

## Behavior

WarpPuddle warps the source with a concentric-wave pattern around one adjustable puddle Center. Rel Height stretches the wave pattern vertically and Rotate Puddle rotates it; Phase Speed makes the waves travel outward automatically over time; Inner and Outer Radius limit where waves appear, and softness smooths the transition between wave and non-wave areas. Z Dist zooms the image, Wrap X/Y handles borders, and the optional matte scales warp amplitude.

## Inputs and output

- **source** (implicit, premultiplied RGBA8): the clip to warp.
- **matte** (optional extra input, role matte, RGBA8): gated by **use_mask**; its monochrome value scales warp amplitude by interpolating the sample coordinate between the untouched source and the warped coordinate.
- **Output**: rgba8, same dimensions, premultiplied RGBA clamped 0..1.

## Clean-room mapping

Pixel centers are (x, y), frame size (width, height), C = ((width-1)/2, (height-1)/2), puddle radius unit R = max(0.5*min(width,height), 0.001).

1. **Puddle center and local geometry.** p = C + Center*width (isotropic frame-width offset, Center clamped +/-8). dx = (x - px)/R, dy = (y - py)/R. Stretch first by Rel Height h: (dx, dy/h). Then rotate by r = radians(Rotate Puddle): qx = dx*cos r + (dy/h)*sin r, qy = -dx*sin r + (dy/h)*cos r; rho = hypot(qx, qy). The radial gradient of rho in screen space is gx = (qx*cos r - qy*sin r)/rho, gy = (qx*sin r + qy*cos r)/(h*rho). A circular pattern (h = 1) is unaffected by rotation.
2. **Envelopes.** Inner envelope ramps 0 to 1 with smoothstep x^2*(3-2x) over rho in [Inner Radius, Inner Radius + Inner Softness]; outer envelope ramps 1 to 0 over [Outer Radius - Outer Softness, Outer Radius]. Inside Inner Radius or at/outside Outer Radius there are no waves.
3. **Wave and displacement.** Phase = 2*pi*(rho*Frequency + Phase Start + Phase Speed*time) (phase parameters in cycles and cycles/second). Positive Phase Speed travels outward. Displacement = Amplitude * 0.15 * envelope * sin(phase) * (gx, gy); sample coordinate = zoomed base C + (p - C)*Z Dist minus R*displacement in pixels.
4. **Matte, wrap, sampling.** With use_mask on, the final coordinate is lerped from (x,y) toward the warped coordinate by the matte (scaling both waves and Z Dist). Wrap X/Y: No writes transparent black when outside [-0.5, width-0.5) x [-0.5, height-0.5); Tile repeats; Reflect mirrors. One nearest source tap (filter 0). All Opaque forces alpha 1; Normal/As Premult preserve premultiplied RGBA8.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| amplitude | float | 0.1 | -4..4 | Scales the amount of concentric-wave distortion (displacement = amplitude*0.15*envelope*sin(phase)*radius). Negative values invert the wave phase; 0 disables waves (Z Dist still applies). Docs default 0.1, range any; clean-room cap +/-4. |
| frequency | float | 8 | 0.01..64 | Frequency of the waves in cycles per puddle-radius unit (0.5*min(width,height)). Increase for more waves, decrease for fewer. Docs default 8, range 0.01 or greater; clean-room cap 64. |
| rel_height | float | 0.75 | 0.01..16 | Relative vertical height of the concentric wave pattern applied before rotation. Values above 1 stretch the pattern vertically; values below 1 widen it. Docs default 0.75, range 0.01 or greater; clean-room cap 16. |
| rotate_puddle | float | 0 | -3600..3600 | Rotates the stretched puddle pattern in degrees about Center. No visual effect when Rel Height is 1. Docs default 0, range any; clean-room cap +/-3600. |
| center | vec2 | [0,0] | any | Center of the puddle in screen coordinates relative to the frame center, isotropic frame-width units ([0,0] = frame center). Docs default [0 0], range any; shader clamps each axis to +/-8. |
| phase_start | float | 0 | -1000..1000 | Phase offset of the waves in cycles (multiplied by 2*pi internally). Docs default 0, range any; clean-room cap +/-1000. |
| phase_speed | float | 1 | -1000..1000 | Automatic wave speed in cycles per second: phase = rho*frequency + phase_start + phase_speed*time. Positive values travel outward from Center; negative values travel inward. Docs default 1, range any; clean-room cap +/-1000. |
| inner_radius | float | 0 | -8..8 | Radius (in 0.5*min(width,height) units) inside which no waves are generated; the wave ramps in from this radius across Inner Softness. Docs default 0, range any; clean-room cap +/-8. |
| inner_softness | float | 0.1 | 0.0056..8 | Width of the smoothstep phase-in region starting at Inner Radius. Docs default 0.1, range 0.0056 or greater; clean-room cap 8. |
| outer_radius | float | 1.4 | 0..8 | Radius at which wave distortion phases out to zero; no waves are generated at or beyond it. Docs default 1.4, range 0 or greater; clean-room cap 8. |
| outer_softness | float | 0.42 | 0.0056..8 | Width of the smoothstep phase-out region ending at Outer Radius. Docs default 0.42, range 0.0056 or greater; clean-room cap 8. |
| z_dist | float | 1 | 0.001..64 | Scales the distance of the source about the frame center. Greater than 1 samples farther out and makes the image smaller (useful with wrapped borders); less than 1 zooms in and can hide edge artifacts. Docs default 1, range 0.001 or greater; clean-room cap 64. |
| wrap_x | enum | Reflect | No, Tile, Reflect | Horizontal out-of-bounds access: No = transparent/black beyond source borders, Tile = repeat copies, Reflect = mirrored copies (period 2*width). Docs default for this effect: Reflect. |
| wrap_y | enum | Reflect | No, Tile, Reflect | Vertical out-of-bounds access: No = transparent/black beyond source borders, Tile = repeat copies, Reflect = mirrored copies (period 2*height). Docs default for this effect: Reflect. |
| filter | bool | true | true / false | Documented adaptive resampling toggle. Accepted for parity but a no-op in this clean-room build: sampling is always a single nearest source tap (input_* filter 0) to stay within SDK 1.8.0 fuel; prefilter the source externally if smoother edges are needed. |
| use_mask | bool | false | true / false | NinoCut adaptation: enables the optional matte input because omitted optional inputs sample as zero in DSL v3. Keep off when no matte is supplied. When on, the monochrome matte scales the warp amplitude by interpolating the sample coordinate between the untouched source and the warped coordinate. |
| mask_use | enum | Luma | Luma, Alpha | How the matte becomes a monochrome mask: Luma = Rec.709 luminance (0.2126R + 0.7152G + 0.0722B) of matte RGB; Alpha = matte alpha channel. Active only when use_mask is on. |
| blur_mask | float | 0 | 0..8 | Softens the matte before use. Clean-room approximation: sigma = blur_mask * 0.5 * min(width,height) pixels; below 0.001 sigma a single nearest matte tap is used, otherwise a fixed 5-tap cross (center plus +/-sigma on each axis) with Gaussian weights 1 and exp(-0.5). Docs default 0, range 0 or greater; clean-room cap 8. Active only when use_mask is on. |
| invert_mask | bool | false | true / false | Inverts the matte (1 - mask) so the effect is strongest where the matte is black instead of white. Active only when use_mask is on. |
| opacity | enum | Normal | All Opaque, Normal, As Premult | Opacity/transparency handling. All Opaque forces output alpha 1; Normal and As Premult both sample and output the working premultiplied RGBA8 data unchanged (they coincide in this single-sample nearest warp). |

## Presets

- **default_puddle**: Documented Sapphire 2027 defaults: Amplitude 0.1, Frequency 8, Rel Height 0.75, Center [0,0], Phase Speed 1, Inner 0/0.1, Outer 1.4/0.42, Z Dist 1, Reflect/Reflect wrap, Filter on.
- **rain_ripple**: Stronger, faster ripples centered off-axis with a tighter outer envelope and slight zoom-out.
- **pond_swell**: Broad low-frequency swells with a large soft outer radius and slow outward animation.
- **macro_drop**: Tight, high-frequency zoomed-in macro ripple confined near the frame center.
- **transparent_edge**: No-wrap puddle so areas displaced outside the source turn transparent black.
- **inward_ring**: Tall rotated puddle with negative Phase Speed pulling rings inward and a slight zoom-in.

## Caps, approximations and fuel

- **Wave model**: radial displacement uses the gradient of the elliptical radius so wave fronts move along local normals; displacement scale 0.15*R per unit Amplitude; phase parameters are interpreted in cycles (cycles/second for Phase Speed) rather than undocumented internal units. Radial envelopes are smoothstep ramps anchored at Inner/Outer Radius, approximating the documented phase-in/phase-out softness.
- **Sampling**: exactly one nearest source tap per pixel (input_* filter 0), single shader, no loops or passes. **Filter** is a no-op; prefilter the source externally for smoother edges.
- **Early-outs**: mask 0 returns the untouched source without wave math or resampling; amplitude 0 skips wave math and only applies Z Dist; zero envelope or degenerate rho skips wave displacement; Wrap No out-of-bounds pixels write transparent black without sampling.
- **Matte**: optional, sampled only when use_mask is true; sigma = blur_mask * 0.5 * min(width,height) pixels, one tap below 0.001 sigma else a fixed 5-tap cross with weights 1 and exp(-0.5).
- **Ranges and clean-room caps**: Amplitude +/-4; Frequency 0.01..64; Rel Height 0.01..16; Rotate Puddle +/-3600 degrees; Center +/-8 frame-width units; Phase Start/Speed +/-1000; Inner Radius +/-8; Outer Radius 0..8; softness 0.0056..8; Z Dist 0.001..64.
- **Not implemented / shared controls**: Crop Input Parameters, Mocha tracking/masks, motion blur, OCIO color management, pixel-aspect overrides, widgets and preset UI. Normal and As Premult coincide on premultiplied RGBA8.
- **Fuel**: one hypot, one sin, sin/cos of Rotate Puddle and a handful of arithmetic ops per pixel, then one nearest source tap; constant branches, no loops. Optional matte adds at most 5 nearest matte taps. Fuel linear in pixel count and HD-viable.

## References

- Research summary: Boris FX Sapphire 2027 WarpPuddle documentation (public docs, revision 9 November 2026), https://borisfx.com/documentation/sapphire/ae/warppuddle/
- Boris FX Sapphire product page: https://borisfx.com/products/sapphire/
