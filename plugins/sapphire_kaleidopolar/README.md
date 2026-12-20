# KaleidoPolar

Clean-room NinoCut MainFX remake of the documented **Boris FX Sapphire 2027 KaleidoPolar** effect (catalog id fx-sapphire-kaleidopolar; plug-in id S_KaleidoPolar; Sapphire Stylize / Kaleidoscopes category). Only public research documentation was used; no Sapphire source code was copied. Every formula or unit not stated in the docs is a clean-room choice listed below.

## Behavior

KaleidoPolar warps the source clip into a disk shape and reflects it radially, yielding the appearance of viewing the source through a reflective cylinder. Center, Z Dist, Rotate and Stretch transform the complete disk pattern. Angle Repeats sets how many mirrored copies of the source wrap around the center; Inside Shift Y moves the source up or down before radial reflection so the pattern radiates outward from the center. Kaleido Amount blends between the untouched source and the full warp.

## Inputs and output

- **source** (implicit, premultiplied RGBA8): current layer, the clip to warp.
- **matte** (optional extra input, role matte, RGBA8): documented Mask input. Because omitted optional inputs sample as zero in DSL v3, mask weighting is gated by **use_mask** (default false). For Polar the gray mask scales warping amplitude by moving the sample coordinate between original and warped positions, rather than color cross-fading. Sampled 1:1 at source pixel coordinates.
- **Output**: rgba8, same dimensions, premultiplied RGBA clamped 0..1.

## Clean-room mapping

Pixel centers are (x, y), frame size is (width, height), angles in radians.

1. **Center and complete-result transform.** Pattern center is cx = (width-1)/2 + center.x*width, cy = (height-1)/2 + center.y*width (normalized offset in frame-width units; y also uses width for isotropic units). Let q = ((x-cx)*ZDist/Stretch.x, (y-cy)*ZDist/Stretch.y). Larger Z Dist samples farther from Center so the disk shrinks (zoom out); larger Stretch.x or Stretch.y samples closer on that axis, stretching the result wider or taller.
2. **Rotate.** Positive Rotate is clockwise on screen; inverse mapping rotates q by -Rotate: rx = qx*cos(Rotate)+qy*sin(Rotate), ry = -qx*sin(Rotate)+qy*cos(Rotate).
3. **Disk radius and radial reflection.** With base radius R = 0.5*min(width,height), normalized radius rn = hypot(rx,ry)/R. The radial triangle wave rf = 1 - |mod(rn, 2) - 1| maps rn in [0,1] (the central disk) top-to-bottom across the source and reflects at rn = 1, 2, 3, ... so outer rings mirror back inward. Radial reflection fills frame corners and produces the concentric "through a cylinder" look.
4. **Angular mirror wedges.** Let theta = atan2(ry,rx), N = clamp(Angle Repeats, 0.01, 64), wedge width W = 2*pi/N and half-width H = W/2. Compute ap = mod(theta + H, W) - H in [-H,H), mirror to phi = |ap| in [0,H], and normalize t = phi/H. Each wedge spans the full source width: at wedge center (phi=0) source u = left edge, at wedge boundary (phi=H) source u = right edge. Because |ap| is symmetric, each wedge is a mirror copy about its center, and adjacent wedges meet continuously at their boundaries (N mirrored copies around the circle; even N avoids a seam where copy 0 meets copy N-1).
5. **Polar-to-source coordinates.** Let (sx,sy) = ((width-1)/2, (height-1)/2). u = sx + (2*t - 1)*0.5*width; v = sy + Inside Shift Y*height + (2*rf - 1)*0.5*height. At disk center rf = 0 samples the source top row and at disk radius R (rf = 1) the bottom row; outside R the triangle wave mirrors radial bands. Positive Inside Shift Y moves the source image up (sample coordinate increases) so reflected copies radiate outward.
6. **Kaleido Amount and matte amplitude.** Effective warp weight w = clamp(Kaleido Amount, 0, 1) * mask (mask = 1 when use_mask is off). The final source coordinate is mix((x,y), (u,v), w), so Kaleido Amount 0 returns the untouched source, 1 is the full disk warp, and a gray matte scales the warp amplitude continuously. Values above 1 saturate.
7. **Sampling.** One nearest source sample (filter 0). KaleidoPolar has no documented Wrap control, so source borders use fixed mirror wrap (wrap code 2) to keep reflected bands continuous. Channels are clamped 0..1. All Opaque forces output alpha 1; Normal and As Premult preserve premultiplied RGBA8 and coincide.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| center | vec2 | [0,0] | vec2 | Pattern center as a normalized offset from the frame center in frame-width units ([0,0] = frame center). Docs default [0 0], range any; clean-room practical cap +/-8 frame widths. |
| z_dist | float | 1 | 0.001..64 | Scales distance of the entire result from Center. Increase to zoom out (pattern shrinks), decrease to zoom in; default 1. Docs range 0.001 or greater; clean-room cap 64. |
| rotate | float | 0 | -3600..3600 | Rotates the polar disk pattern about Center (positive = clockwise on screen). Docs default 0, range any; clean-room cap +/-3600. |
| stretch | vec2 | [1,1] | vec2 | Scales the horizontal (x) and vertical (y) size of the result: larger values stretch that axis wider/taller. Docs default [1 1], range 0.1 or greater; clean-room clamp 0.1..64 in the shader. |
| inside_shift_y | float | 0 | -8..8 | Shifts the source image up inside the disk before radial reflection (positive moves the image up by this fraction of frame height, negative down), causing the reflected pattern to radiate outward from center. Docs default 0, range any; clean-room cap +/-8. |
| angle_repeats | float | 6 | 0.01..64 | Number of mirrored copies of the source wrapped around the disk (each wedge spans 360/Angle Repeats degrees). Docs recommends even integers for a seamless join; default 6, range 0.01 or greater; clean-room cap 64. |
| kaleido_amount | float | 1 | 0..4 | Overall distortion amount: 0 leaves the source unchanged, 1 gives the normal kaleidoscope. Clean-room implementation interpolates the source coordinate from identity to the kaleidoscope mapping and saturates above 1. Docs range 0 or greater; UI cap 4. |
| filter | bool | true | bool | Documented adaptive resampling toggle. Accepted for parity but a no-op in this clean-room build: sampling is always a single nearest source tap (filter 0) to keep HD fuel viable; enable external prefiltering if smoother edges are needed. |
| opacity | enum | Normal | All Opaque, Normal, As Premult | Opacity/transparency handling. All Opaque forces output alpha 1 and treats the source as opaque; Normal and As Premult both sample and output the working premultiplied RGBA8 data unchanged (they coincide in this single-sample warp). |
| use_mask | bool | false | bool | NinoCut adaptation: enables the optional matte input because omitted optional inputs sample as zero in DSL v3. Keep off when no matte is supplied. For lattice kaleidoscopes white areas use the warped result and black areas keep the source; for Polar/Radial the mask scales warp amplitude. |
| mask_use | enum | Luma | Luma, Alpha | How the matte becomes a monochrome mask: Luma = Rec.709 luminance (0.2126R + 0.7152G + 0.0722B) of stored matte RGB; Alpha = matte alpha channel. Active only when use_mask is on. |
| blur_mask | float | 0.05 | 0..8 | Softens the matte before use. Clean-room approximation: sigma = blur_mask * 0.5 * min(width,height) pixels; below 0.001 sigma a single matte tap is used, otherwise a fixed 5-tap cross (center plus +/-sigma on each axis) with Gaussian weights 1 and exp(-0.5). Docs default 0.05, range 0 or greater; clean-room cap 8. Active only when use_mask is on. |
| invert_mask | bool | false | bool | Inverts the matte (1 - mask) so the effect weight is strongest where the matte is black instead of white. Active only when use_mask is on. |

## Presets

- **default_cylinder**: Documented Sapphire 2027 defaults: reflective disk with 6 mirrored angle repeats, Z Dist 1, Stretch [1,1], Inside Shift Y 0 and Normal opacity.
- **sixfold_disk**: Zoomed-out six-copy disk: Z Dist 1.35, Rotate 15, Inside Shift Y 0.08.
- **eightfold_ripple**: Eight mirrored repeats with Z Dist 2.2, horizontal Stretch 1.25 and Inside Shift Y 0.18.
- **sixteenfold_cyclone**: Dense 16-copy pinch: Z Dist 1.8, Rotate 30, Stretch [1,1.4] and Inside Shift Y -0.12.
- **wide_mirror**: Four broad repeats with zoom-in Z Dist 0.85, Rotate -20, Stretch [1.6,0.9] and Inside Shift Y 0.25.
- **subtle_warp**: Gentle 45% polar warp (Kaleido Amount 0.45), 10 repeats, Z Dist 1.2 and Inside Shift Y 0.05.

## Caps, approximations and fuel

- **Sampling**: one spatial nearest source sample per pixel (input_* filter 0, four channel reads), single shader, no passes or buffers. The documented **Filter** toggle is accepted for parity but is a no-op in this build; prefilter the source externally if smoother edges are needed.
- **Early-outs**: when effective warp weight w = clamp(Kaleido Amount,0,1)*mask is 0, the shader skips all mapping and source resampling and leaves the original pixel untouched (except All Opaque forcing alpha 1).
- **Bounded matte taps**: the optional matte is sampled only when use_mask is true. Sigma = blur_mask * 0.5 * min(width, height). Below 0.001 sigma uses one nearest tap; otherwise a fixed 5-tap cross (center plus +/-sigma on X and Y with weights 1 and exp(-0.5)), at most 5 spatial matte taps per pixel (15 channel reads in Luma). This approximates Gaussian Blur Mask and is not an exact separable Gaussian.
- **Amount**: effective amplitude clamps to 0..1; values above 1 saturate. UI exposes 0..4 for authoring safety though docs say 0 or greater.
- **Ranges**: Z Dist clamped 0.001..64; Stretch clamped 0.1..64 per axis in the shader (vec2 has no manifest min/max); Rotate capped +/-3600 degrees; Inside Shift Y capped +/-8 frame heights; Angle Repeats clamped 0.01..64 copies.
- **Clean-room geometry**: Sapphire does not document its polar-to-source placement, disk radius, source row direction, or border handling. This build uses disk radius 0.5*min(W,H), maps normalized folded radius 0..1 from source top row to bottom row and back in mirror bands, maps each mirrored wedge across the full source width, and fixes mirror wrap at source borders. The disk center is a polar singularity: atan2(0,0)=0 selects t=0 (source left edge) and rf=0 (source top row) at the exact center pixel.
- **Opacity**: Normal and As Premult coincide because sampling and coordinate interpolation operate directly on premultiplied RGBA8. All Opaque sets alpha 1.
- **Not implemented / shared controls**: the documented **Crop Input Parameters** are not implemented. Mocha tracking/masks, motion blur, OCIO color management, pixel-aspect overrides, Load/Save Preset UI and on-screen widgets are host/UI features outside this single-frame clean-room effect. Shared Mask is replaced by the optional gated matte.
- **Fuel**: default path (use_mask off) is a single source tap, a few trig/atan2 operations and constant branches per pixel. Mask enabled adds at most 5 nearest matte spatial taps. No loops over image dimensions; fuel is linear in pixel count and HD-viable.

## References

- Research summary: Boris FX Sapphire 2027 KaleidoPolar documentation (public docs, revision 9 November 2026), https://borisfx.com/documentation/sapphire/ae/kaleidopolar/
