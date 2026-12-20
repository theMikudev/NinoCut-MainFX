# WarpPerspective

Clean-room NinoCut MainFX remake of the documented **Boris FX Sapphire 2027 WarpPerspective** effect (plug-in id S_WarpPerspective; Sapphire Distort / Warps & Shake category). Only public research documentation was used; no Sapphire source code was copied. Every formula or unit not stated in the docs is a clean-room choice listed below.

## Behavior

WarpPerspective projects the source clip onto a 3D plane with perspective. Latitude tilts the plane up or down, Swing rotates the image in its initial frame, Roll tilts the result side to side, Z Dist scales camera distance/zoom, Tele Lens Width telescopes the lens (zoom in with less perspective, or wider with more), and Shift Orig translates the image in its initial frame. Wrap X/Y controls outside access, Wrap Above Horizon repeats the image across the horizon at extreme tilts, and the optional matte scales warp amplitude.

## Inputs and output

- **source** (implicit, premultiplied RGBA8): the clip to project.
- **matte** (optional extra input, role matte, RGBA8): gated by **use_mask**; its monochrome value scales warp amplitude by interpolating the sample coordinate between the untouched source and the projected coordinate.
- **Output**: rgba8, same dimensions, premultiplied RGBA clamped 0..1. Invalid/horizon pixels and No-wrap out-of-bounds pixels are transparent black.

## Clean-room mapping

Pixel centers are (x, y), frame size (width, height), C = ((width-1)/2, (height-1)/2), W = max(width,1). Source plane coordinates are isotropic frame-width units centered on the frame.

1. **Output plane and inverse Roll.** X = (x-cx)/W, Y = (y-cy)/W. Inverse camera roll r = radians(clamp(Roll, +/-3600)): Xt = X*cos r + Y*sin r, Yt = -X*sin r + Y*cos r (positive Roll rotates the result clockwise on screen).
2. **Forward 3D model.** Source point s = (sx, sy) in frame-width units. Initial frame: q = R_swing * s + (Shift.x, Shift.y*height/W), with R_swing the y-down clockwise rotation by radians(Swing). Pitch about the horizontal axis by L = radians(clamp(Latitude, -89, 89)): x1 = qx, y1 = qy*cos L, z1 = qy*sin L (positive latitude tips the image top away from camera). With tele = clamp(Tele Lens Width, 0.2, 3), z = clamp(Z Dist, 0.001, 64), D = z*tele and focal = tele^2: Xt = tele^2 * x1/(D - z1), Yt = tele^2 * y1/(D - z1). At zero tilt the image scale is tele/z, so Z Dist > 1 moves farther/shrinks and Tele > 1 zooms in; relative perspective depends on 1/(z*tele), so Tele > 1 also flattens perspective while Tele < 1 widens it.
3. **Inverse projection.** qy = Yt*D / (tele^2*cos L + Yt*sin L), denom = D - qy*sin L, qx = Xt*denom/tele^2. If the Y denominator is near zero or denom <= 0 the ray meets the horizon/behind-camera region: with Wrap Above Horizon off the pixel is invalid (transparent black); with it on denom is mirrored to |denom| so the image repeats across the horizon. Coordinates beyond 1e8 pixels are rejected as near-horizon guards.
4. **Inverse Swing and Shift.** u = (qx - Shift.x, qy - Shift.y*height/W); sx = u.x*cos(swing) + u.y*sin(swing), sy = -u.x*sin(swing) + u.y*cos(swing); source pixel = (cx + sx*W, cy + sy*W).
5. **Matte, wrap, sampling.** With use_mask on, the final coordinate is lerped from (x,y) toward the projected coordinate by the matte. Wrap X/Y: No makes coordinates outside [-0.5, size-0.5) transparent black; Tile repeats; Reflect mirrors. One nearest source tap (filter 0). All Opaque forces output alpha 1; Normal/As Premult preserve premultiplied RGBA8.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| latitude | float | 35 | -89..89 | Tilts the source plane up or down in 3D. Positive latitude tips the top of the image away from the camera so it foreshortens/down; negative tips the top toward the camera. Near +/-90 degrees the plane approaches edge-on. Docs default 35, range -89 to 89. |
| swing | float | 0 | -3600..3600 | In-plane rotation of the image in its initial frame before the 3D tilt (degrees, positive = clockwise on screen). Docs default 0, range any; clean-room cap +/-3600. |
| roll | float | 0 | -3600..3600 | Camera roll: rotates the projected result from side to side in degrees (positive = clockwise on screen). Docs default 0, range any; clean-room cap +/-3600. |
| z_dist | float | 3 | 0.001..64 | Scales the camera distance: greater than 1 moves the image farther away and makes it smaller with less perspective; less than 1 brings it closer, enlarges it and strengthens perspective. Docs default 3, range 0.001 or greater; clean-room cap 64. |
| tele_lens_width | float | 1 | 0.2..3 | Lens telescoping. Increase to zoom in with less perspective (effective focal = tele^2, camera distance = z_dist*tele); decrease for a wider viewing angle, smaller image and stronger perspective. Docs default 1, range 0.2 to 3. |
| shift_orig | vec2 | [0,0] | any | Translates the source image in its initial (pre-tilt) frame: x in frame widths, y in frame heights; positive moves the image right/down. Applied as q = R_swing*source + shift before the 3D projection. Docs default [0 0], range any; shader clamps each axis to +/-8. |
| wrap_x | enum | Tile | No, Tile, Reflect | Horizontal out-of-bounds access: No = transparent/black beyond source borders, Tile = repeat copies, Reflect = mirrored copies (period 2*width). Docs default for this effect: Tile. |
| wrap_y | enum | Tile | No, Tile, Reflect | Vertical out-of-bounds access: No = transparent/black beyond source borders, Tile = repeat copies, Reflect = mirrored copies (period 2*height). Docs default for this effect: Tile. |
| wrap_above_horizon | bool | false | true / false | When Latitude tilts the plane far enough toward edge-on, regions whose projection crosses behind the camera (the horizon) are normally invalid. When enabled, the inverse depth is mirrored across the horizon (denom = /denom/) so the image repeats on both sides of the horizon; Wrap X/Y then tiles or reflects those coordinates. Docs default off. |
| filter | bool | true | true / false | Documented adaptive resampling toggle. Accepted for parity but a no-op in this clean-room build: sampling is always a single nearest source tap (input_* filter 0) to stay within SDK 1.8.0 fuel; prefilter the source externally if smoother edges are needed. |
| use_mask | bool | false | true / false | NinoCut adaptation: enables the optional matte input because omitted optional inputs sample as zero in DSL v3. Keep off when no matte is supplied. When on, the monochrome matte scales the warp amplitude by interpolating the sample coordinate between the untouched source and the warped coordinate. |
| mask_use | enum | Luma | Luma, Alpha | How the matte becomes a monochrome mask: Luma = Rec.709 luminance (0.2126R + 0.7152G + 0.0722B) of matte RGB; Alpha = matte alpha channel. Active only when use_mask is on. |
| blur_mask | float | 0 | 0..8 | Softens the matte before use. Clean-room approximation: sigma = blur_mask * 0.5 * min(width,height) pixels; below 0.001 sigma a single nearest matte tap is used, otherwise a fixed 5-tap cross (center plus +/-sigma on each axis) with Gaussian weights 1 and exp(-0.5). Docs default 0, range 0 or greater; clean-room cap 8. Active only when use_mask is on. |
| invert_mask | bool | false | true / false | Inverts the matte (1 - mask) so the effect is strongest where the matte is black instead of white. Active only when use_mask is on. |
| opacity | enum | Normal | All Opaque, Normal, As Premult | Opacity/transparency handling. All Opaque forces output alpha 1; Normal and As Premult both sample and output the working premultiplied RGBA8 data unchanged (they coincide in this single-sample nearest warp). |

## Presets

- **default_tilt**: Documented Sapphire 2027 defaults: Latitude 35, Z Dist 3, Tele Lens Width 1, Swing/Roll/Shift 0, Tile/Tile wrap, Filter on.
- **identity_flat**: Untilted, unscaled full-frame identity mapping with transparent outside pixels.
- **billboard**: Mildly tilted billboard card at a medium distance with transparent corners.
- **dutch_camera**: Tilted plane with a 12-degree Dutch roll and slight right shift.
- **sideways_swing**: Pre-rotated plane tilted 30 degrees with a small downward shift.
- **wide_angle**: Short camera distance and tele width 0.5 for a smaller, wide-angle perspective with strong foreshortening, reflected fill.
- **horizon_tile**: Extreme 75-degree pitch with Wrap Above Horizon enabled and reflected tiling across the horizon.
- **push_in_tilt**: Closer camera (Z Dist 0.7) with a gentle 18-degree tilt, 10-degree swing and -6-degree roll; transparent outside.

## Caps, approximations and fuel

- **Projection convention**: public docs do not publish the matrices or focal formula. This build uses a clean-room pinhole plane model with camera distance D = Z Dist * Tele Lens Width, focal = Tele Lens Width^2, pitch about X, inverse camera roll, and pre-tilt Swing/Shift. Positive Latitude tips the top away; zero tilt with Z Dist 1 and Tele 1 is exact identity.
- **Tele/Z Dist coupling**: Tele Lens Width simultaneously zooms (scale tele/z at center) and changes perspective strength (1/(z*tele)); this is a clean-room interpretation of "increase to zoom in with less perspective, decrease for wider viewing angle with more perspective". Z Dist 3 default makes the tilted card about 1/3 frame width at center, matching "moves it farther away and makes it smaller".
- **Wrap Above Horizon**: approximated by mirroring the inverse depth across the horizon (denom -> |denom|) when the forward ray would pass behind the camera; coordinates are then wrapped by Wrap X/Y. Pixels extremely close to the horizon (>1e8 px) or with a near-zero Y denominator become transparent black to keep numbers finite.
- **Sampling**: exactly one nearest source tap per pixel (input_* filter 0), single shader, no loops. **Filter** is a no-op; prefilter the source externally for smoother edges.
- **Early-outs**: mask 0 skips projection and returns the untouched source; identity parameters (Latitude 0, Swing 0, Roll 0, Shift 0, Tele 1, Z Dist 1) skip all trig/projection and sample directly; invalid/horizon pixels and Wrap No out-of-bounds pixels write transparent black without sampling.
- **Matte**: optional, sampled only when use_mask is true; sigma = blur_mask * 0.5 * min(width,height) pixels, one tap below 0.001 sigma else a fixed 5-tap cross with weights 1 and exp(-0.5).
- **Ranges and clean-room caps**: Latitude -89..89; Swing/Roll +/-3600 degrees; Z Dist 0.001..64; Tele Lens Width 0.2..3; Shift Orig +/-8 frame units per axis.
- **Not implemented / shared controls**: Crop Input Parameters, Mocha tracking/masks, motion blur, OCIO color management, pixel-aspect overrides, preset UI and widgets. Normal and As Premult coincide on premultiplied RGBA8.
- **Fuel**: one guarded inverse projection (sin/cos of roll, latitude and swing, one pinhole division) plus one nearest source tap per valid pixel; no loops. Optional matte adds at most 5 nearest matte taps. Fuel linear in pixel count and HD-viable.

## References

- Research summary: Boris FX Sapphire 2027 WarpPerspective documentation (public docs, revision 9 November 2026), https://borisfx.com/documentation/sapphire/ae/warpperspective/
- Boris FX Sapphire product page: https://borisfx.com/products/sapphire/
