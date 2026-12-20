# WarpDrops

Clean-room NinoCut MainFX remake of the documented **Boris FX Sapphire 2027 WarpDrops** effect (plug-in id S_WarpDrops; Sapphire Distort / Warps & Shake category). Only public research documentation was used; no Sapphire source code was copied. Every formula or unit not stated in the docs is a clean-room choice listed below.

## Behavior

WarpDrops warps the source with several concentric-wave patterns, each radiating from its own center. Every region of the optional Centers clip brighter than Threshold Cntrs contributes an independent wave pattern, and its brightness scales the warping magnitude; Max Centers limits how many are considered. With a painted centers image containing white dots on black, each dot produces ripples; use WarpPuddle for a single puddle at an adjustable Center.

## Inputs and output

- **source** (implicit, premultiplied RGBA8): the clip to warp.
- **centers** (optional extra input, role map, RGBA8, defaults to None): wave-center map. In this clean-room build its red channel is probed at a fixed 4x4 lattice of anchor points inside the frame; anchors brighter than Threshold Cntrs act as centers with weight equal to their brightness. Omitted centers or no bright anchors leaves the image unwarped apart from Z Dist.
- **matte** (optional extra input, role matte, RGBA8): gated by **use_mask**; its monochrome value scales the warp amplitude by interpolating the sample coordinate between the untouched source and the warped coordinate.
- **Output**: rgba8, same dimensions, premultiplied RGBA clamped 0..1.

## Clean-room mapping

Pixel centers are (x, y), frame size (width, height), C = ((width-1)/2, (height-1)/2), puddle radius unit R = max(0.5*min(width,height), 0.001).

1. **Centers lattice.** The optional Centers clip is probed at 16 anchor pixels: anchor k (0..15, row-major, col = k mod 4, row = floor(k/4)) at apx = ((col+0.5)/4)*(width-1), apy = ((row+0.5)/4)*(height-1). Only the first clamp(floor(Max Centers), 1, 16) anchors are scanned. An anchor with red-channel brightness L > Threshold Cntrs is active and contributes weight L (clamped 0..1). Connected-component centroids and exact painted areas are not computed.
2. **Local wave geometry.** For each active anchor and output pixel, dx = (x - apx)/R, dy = (y - apy)/R. Rotate into the pattern frame by r = radians(Rotate Rel H): qx = dx*cos r + dy*sin r, qy = (-dx*sin r + dy*cos r)/Rel Height; rho = hypot(qx, qy). Rel Height > 1 makes taller wave fronts; rotating a circle (Rel Height = 1) has no visual effect. The radial gradient of rho in screen space is gx = (qx*cos r - qy*sin r/Rel Height)/rho, gy = (qx*sin r + qy*cos r/Rel Height)/rho.
3. **Envelopes and wave.** Inner envelope ramps 0 to 1 with smoothstep x^2*(3-2x) over rho in [Inner Radius, Inner Radius + Inner Softness]; outer envelope ramps 1 to 0 over [Outer Radius - Outer Softness, Outer Radius]; inside Inner Radius or at/outside Outer Radius the envelope is 0. Phase = 2*pi*(rho*Frequency + Phase Start + Phase Speed*time) (phase parameters in cycles and cycles/second). Displacement per center = Amplitude * 0.15 * L * envelope * sin(phase) * (gx, gy).
4. **Accumulation, zoom and sampling.** Sum displacements over all active anchors. Base sample coordinate = C + (p - C)*Z Dist; final coordinate = base - R * sum(displacement). With use_mask on, the coordinate is lerped from (x,y) toward this final coordinate by the matte. Wrap X/Y: No writes transparent black when the coordinate leaves [-0.5, width-0.5) x [-0.5, height-0.5); Tile repeats; Reflect mirrors. One nearest source tap (filter 0). All Opaque forces alpha 1; Normal/As Premult preserve premultiplied RGBA8.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| amplitude | float | 1 | -4..4 | Scales the amount of concentric-wave displacement. Positive and negative values invert the wave phase; 0 disables wave motion (Z Dist still applies). Docs default 1, range any; clean-room cap +/-4. |
| frequency | float | 8 | 0.01..64 | Frequency of the waves in cycles per puddle-radius unit (0.5*min(width,height)). Increase for more waves, decrease for fewer. Docs default 8, range 0.01 or greater; clean-room cap 64. |
| rel_height | float | 1 | 0.01..16 | Relative vertical height of each concentric wave pattern. Values above 1 stretch the wave fronts vertically after rotation; 1 gives circles (so Rotate Rel H has no visual effect). Docs default 1, range 0.01 or greater; clean-room cap 16. |
| rotate_rel_h | float | 0 | -3600..3600 | Rotation in degrees of each stretched wave pattern about its center. No visual effect when Rel Height is 1. Docs default 0, range any; clean-room cap +/-3600. |
| threshold_cntrs | float | 0.6 | 0..4 | An anchor of the Centers clip contributes a wave center only when its red-channel brightness exceeds this value; that brightness then scales the wave magnitude. Docs default 0.6, range 0 or greater; clean-room cap 4. |
| max_centers | int | 20 | 1..64 | Maximum number of centers considered. The clean-room shader scans a fixed 4x4 lattice of 16 anchors, so values above 16 behave as 16; 1..16 enables the first k anchors in row-major order. Docs default 20, range 1 or greater; clean-room manifest cap 64. |
| phase_start | float | 0 | -1000..1000 | Phase offset of the waves in cycles (multiplied by 2*pi internally). Docs default 0, range any; clean-room cap +/-1000. |
| phase_speed | float | 0 | -1000..1000 | Automatic wave phase speed in cycles per second: phase = rho*frequency + phase_start + phase_speed*time. Positive values travel outward from each center; negative values travel inward. Docs default 0, range any; clean-room cap +/-1000. |
| inner_radius | float | 0 | -8..8 | Radius (in 0.5*min(width,height) units) inside which wave distortion is zero; the wave ramps in from this radius across Inner Softness. Docs default 0, range any; clean-room cap +/-8. |
| inner_softness | float | 0.1 | 0.0028..8 | Width of the smoothstep phase-in region starting at Inner Radius. Docs default 0.1, range 0.0028 or greater; clean-room cap 8. |
| outer_radius | float | 0.5 | 0..8 | Radius where wave distortion phases out to zero; no waves are generated at or beyond it. Docs default 0.5, range 0 or greater; clean-room cap 8. |
| outer_softness | float | 0.5 | 0.0056..8 | Width of the smoothstep phase-out region ending at Outer Radius. Docs default 0.5, range 0.0056 or greater; clean-room cap 8. |
| z_dist | float | 1 | 0.001..64 | Scales the distance of the source about the frame center. Greater than 1 samples farther out and makes the image smaller; less than 1 zooms in. Wave centers stay at their painted screen locations. Docs default 1, range 0.001 or greater; clean-room cap 64. |
| wrap_x | enum | Reflect | No, Tile, Reflect | Horizontal out-of-bounds access: No = transparent/black beyond source borders, Tile = repeat copies, Reflect = mirrored copies (period 2*width). Docs default for this effect: Reflect. |
| wrap_y | enum | Reflect | No, Tile, Reflect | Vertical out-of-bounds access: No = transparent/black beyond source borders, Tile = repeat copies, Reflect = mirrored copies (period 2*height). Docs default for this effect: Reflect. |
| filter | bool | true | true / false | Documented adaptive resampling toggle. Accepted for parity but a no-op in this clean-room build: sampling is always a single nearest source tap (input_* filter 0) to stay within SDK 1.8.0 fuel; prefilter the source externally if smoother edges are needed. |
| use_mask | bool | false | true / false | NinoCut adaptation: enables the optional matte input because omitted optional inputs sample as zero in DSL v3. Keep off when no matte is supplied. When on, the monochrome matte scales the warp amplitude by interpolating the sample coordinate between the untouched source and the warped coordinate. |
| mask_use | enum | Luma | Luma, Alpha | How the matte becomes a monochrome mask: Luma = Rec.709 luminance (0.2126R + 0.7152G + 0.0722B) of matte RGB; Alpha = matte alpha channel. Active only when use_mask is on. |
| blur_mask | float | 0 | 0..8 | Softens the matte before use. Clean-room approximation: sigma = blur_mask * 0.5 * min(width,height) pixels; below 0.001 sigma a single nearest matte tap is used, otherwise a fixed 5-tap cross (center plus +/-sigma on each axis) with Gaussian weights 1 and exp(-0.5). Docs default 0, range 0 or greater; clean-room cap 8. Active only when use_mask is on. |
| invert_mask | bool | false | true / false | Inverts the matte (1 - mask) so the effect is strongest where the matte is black instead of white. Active only when use_mask is on. |
| opacity | enum | Normal | All Opaque, Normal, As Premult | Opacity/transparency handling. All Opaque forces output alpha 1; Normal and As Premult both sample and output the working premultiplied RGBA8 data unchanged (they coincide in this single-sample nearest warp). |

## Presets

- **default_drops**: Documented Sapphire 2027 defaults: Amplitude 1, Frequency 8, Rel Height 1, Threshold 0.6, Max Centers 20, Phase Speed 0, Inner 0/0.1, Outer 0.5/0.5, Z Dist 1, Reflect/Reflect wrap, Filter on.
- **rain_ripples**: Faster, tighter outward ripples with mild vertical squash and rotation.
- **big_slow_swells**: Broad, slow outward swells from larger center regions.
- **elliptical_pulses**: Tall rotated elliptical pulses with an initial phase offset.
- **transparent_dots**: Slightly zoomed-out no-wrap variant so displaced borders become transparent black.
- **inward_tide**: Negative Phase Speed pulls wave fronts inward toward each center.
- **dense_centers**: Lower threshold and full 16-anchor count for busy painted Centers clips with dense high-frequency ripples.

## Caps, approximations and fuel

- **Centers approximation**: Sapphire extracts connected bright regions from a Centers clip and uses each region's centroid and brightness x area. Without multi-pass region labeling this single-shader remake probes a fixed 4x4 lattice (16 anchors) and uses the anchor position and red-channel brightness (> Threshold Cntrs) as center and weight; `Max Centers` is clamped to 16. Small painted dots not near an anchor are missed; paint dots around the 4x4 anchor lattice ((col+0.5)/4, (row+0.5)/4) or paint larger blobs for predictable results. No Centers clip means no waves.
- **Sampling**: exactly one nearest source tap per pixel (input_* filter 0) after accumulation; **Filter** is a no-op. Single shader, no buffers or passes.
- **Wave model**: radial displacement uses the gradient of the elliptical radius so wave fronts move along local normals; displacement scale 0.15*R per unit Amplitude; phase parameters are interpreted in cycles rather than undocumented internal units. Radial envelopes are smoothstep ramps anchored at Inner/Outer Radius, approximating the documented phase-in/phase-out softness.
- **Early-outs**: mask 0 skips all wave and source resampling and returns the untouched source; missing Centers input, amplitude 0, or all anchors at/below Threshold skip the wave loop entirely and only apply Z Dist; per-anchor envelope 0 skips its trig; wrap No out-of-bounds pixels skip sampling.
- **Matte**: optional, sampled only when use_mask is true; sigma = blur_mask * 0.5 * min(width,height) pixels, one tap below 0.001 sigma else a fixed 5-tap cross with weights 1 and exp(-0.5).
- **Ranges and clean-room caps**: Amplitude +/-4; Frequency 0.01..64; Rel Height 0.01..16; Rotate Rel H +/-3600 degrees; Threshold Cntrs 0..4; Max Centers 1..64 in manifest (shader caps to 16); Phase Start/Speed +/-1000; Inner/Outer Radius +/-8 / 0..8; softness 0.0028..8 / 0.0056..8; Z Dist 0.001..64.
- **Not implemented / shared controls**: connected-component center extraction, exact brightness x area scaling, Crop Input Parameters, Mocha tracking/masks, motion blur, OCIO, pixel-aspect overrides, widgets and preset UI. Normal and As Premult coincide on premultiplied RGBA8.
- **Fuel**: 16 center brightness taps per pixel in the worst case (skipped when Centers absent/amplitude 0/matte 0), active-anchor hypot/sin only for bright anchors with non-zero envelope, and exactly one nearest source tap. Up to 5 extra matte taps when use_mask is on. Fuel linear in pixel count and HD-viable.

## References

- Research summary: Boris FX Sapphire 2027 WarpDrops documentation (public docs, revision 9 November 2026), https://borisfx.com/documentation/sapphire/ae/warpdrops/
- Boris FX Sapphire product page: https://borisfx.com/products/sapphire/
