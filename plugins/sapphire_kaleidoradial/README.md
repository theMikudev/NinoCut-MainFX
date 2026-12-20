# KaleidoRadial

Clean-room NinoCut MainFX remake of the documented **Boris FX Sapphire 2027 KaleidoRadial** effect (catalog id fx-sapphire-kaleidoradial; plug-in id S_KaleidoRadial; Sapphire Stylize / Kaleidoscopes category). Only public research documentation was used; no Sapphire source code was copied. Every formula or unit not stated in the docs is a clean-room choice listed below.

## Behavior

KaleidoRadial simulates a conventional kaleidoscope with two or three mirrors: a pie-slice portion of the source appears through the angle between the mirrors, with mirror-reflected repetitions filling the rest of the frame. Slices sets the number of source-wedge copies around the central point. Rotate turns the whole pattern; Rotate Kaleido turns only the mirrors; Rotate Inside (plus Rotate Inside Speed * time) turns the image under the mirrors like rotating the object box of a traditional kaleidoscope; Shift Inside translates the source before reflection. Center and Z Dist transform the complete result.

## Inputs and output

- **source** (implicit, premultiplied RGBA8): current layer, the clip to warp.
- **matte** (optional extra input, role matte, RGBA8): documented Mask input. Because omitted optional inputs sample as zero in DSL v3, mask weighting is gated by **use_mask** (default false). For Radial the gray mask scales warping amplitude by moving the sample coordinate between original and folded positions, rather than color cross-fading. Sampled 1:1 at source pixel coordinates.
- **Output**: rgba8, same dimensions, premultiplied RGBA clamped 0..1.

## Clean-room mapping

Pixel centers are (x, y), frame size is (width, height), angles in radians.

1. **Center, Z Dist and whole Rotate.** Pattern center is cx = (width-1)/2 + center.x*width, cy = (height-1)/2 + center.y*width (normalized offset in frame-width units). Let q = ((x-cx)*ZDist, (y-cy)*ZDist): larger Z Dist samples farther from Center, shrinking the pattern (zoom out). Positive Rotate is clockwise on screen, so inverse-map by -Rotate: rx = qx*cos(Rotate)+qy*sin(Rotate), ry = -qx*sin(Rotate)+qy*cos(Rotate).
2. **Mirror wedge fold.** Let r = hypot(rx,ry) and theta = atan2(ry,rx). Rotate Kaleido rotates only the mirror boundaries: use angle theta_k = theta - RotateKaleido. With N = clamp(Slices, 0.01, 64) and wedge width W = 2*pi/N, compute raw = (theta_k + W/2)/W, slice index k = floor(raw), fraction f = raw - k, and local signed angle a = (f - 0.5)*W in [-W/2, W/2). For even k use source angle a; for odd k use -a. This makes each neighboring wedge a mirror reflection across the shared radial boundary: at f=0 and f=1 the sampled source angles match across the boundary, while each wedge spans the full W angle. Fractional Slices leave one partial wedge at the wrap seam, as documented.
3. **Wedge-to-source vector.** The source wedge vector is (wx,wy) = (r*cos(sa), r*sin(sa)), where sa is the parity-selected source angle and r is the pattern-space radius after Z Dist and whole Rotate. With Z Dist 1 and no Center offset, the wedge is copied at its original radius around the frame center. Rotating mirrors (Rotate Kaleido) changes where the wedge boundaries fall without rotating the sampled image inside them.
4. **Inside transform.** Let InsideAngle = Rotate Inside + Rotate Inside Speed * time (time in seconds; speed in degrees per second). Apply inverse rotation by -InsideAngle (positive = clockwise): ix = wx*cos(InsideAngle)+wy*sin(InsideAngle), iy = -wx*sin(InsideAngle)+wy*cos(InsideAngle). Then sample u = sx + ix - ShiftInside.x*width, v = sy + iy - ShiftInside.y*width, with source center (sx,sy) = ((width-1)/2,(height-1)/2). Positive Shift Inside moves the source content right/down before reflection. Rotate Inside and its Speed move the object box under the fixed mirror wedge layout.
5. **Kaleido Amount and matte amplitude.** Effective warp weight w = clamp(Kaleido Amount, 0, 1) * mask (mask = 1 when use_mask is off). Final coordinate = mix((x,y), (u,v), w), so 0 returns the untouched source, 1 is the full radial kaleidoscope, and a gray matte scales warp amplitude continuously. Values above 1 saturate.
6. **Wrap and sample.** Wrap selects out-of-bounds handling for the final coordinate: No leaves the coordinate unchanged and returns transparent black outside source bounds; Tile repeats the source (native repeat wrap); Reflect mirrors the source (native mirror wrap). Sample once with nearest filtering (filter 0) and clamp channels 0..1. All Opaque forces output alpha 1; Normal and As Premult preserve premultiplied RGBA8 and coincide.

At default values (Slices 6, Z Dist 1, all rotations 0 at time 0, Shift Inside 0, Reflect wrap) the frame shows six mirror-reflected wedges around the center; setting Rotate Inside Speed to 0 freezes the default 30 deg/s auto-rotation.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| center | vec2 | [0,0] | vec2 | Pattern center as a normalized offset from the frame center in frame-width units ([0,0] = frame center). Docs default [0 0], range any; clean-room practical cap +/-8 frame widths. |
| z_dist | float | 1 | 0.001..64 | Scales distance of the entire result from Center. Increase to zoom out (pattern shrinks), decrease to zoom in; default 1. Docs range 0.001 or greater; clean-room cap 64. |
| slices | float | 6 | 0.01..64 | Number of source-wedge copies (mirror slices) broken up around the center. Integer values give full symmetry; fractional values leave one fractional slice. Docs default 6, range 0.01 or greater; clean-room cap 64. |
| rotate | float | 0 | -3600..3600 | Rotates the kaleidoscope pattern about Center by this many degrees (positive = clockwise on screen). Docs range any; clean-room cap +/-3600. |
| rotate_kaleido | float | 0 | -3600..3600 | Rotates the kaleidoscope mirror layout itself without rotating the image inside it (positive = clockwise). Docs default 0, range any; clean-room cap +/-3600. |
| rotate_inside | float | 0 | -3600..3600 | Rotates the image under the kaleidoscope about Center, like turning the object box at the end of a traditional kaleidoscope (positive = clockwise). Docs default 0, range any; clean-room cap +/-3600. |
| rotate_inside_speed | float | 30 | -3600..3600 | Auto-rotates the image under the kaleidoscope over time, adding speed * time seconds to Rotate Inside. Docs default 30, range any; clean-room cap +/-3600. |
| shift_inside | vec2 | [0,0] | vec2 | Translates the source image inside the kaleidoscope before reflection, in frame-width units (positive shifts content right/down). Docs default [0 0], range any; clean-room practical cap +/-8 frame widths. |
| kaleido_amount | float | 1 | 0..4 | Overall distortion amount: 0 leaves the source unchanged, 1 gives the normal kaleidoscope. Clean-room implementation interpolates the source coordinate from identity to the kaleidoscope mapping and saturates above 1. Docs range 0 or greater; UI cap 4. |
| wrap | enum | Reflect | No, Tile, Reflect | Out-of-bounds source sampling for the folded wedge coordinate: No = transparent black outside source bounds; Tile = repeat source; Reflect = mirror source at edges. Docs default Reflect. |
| filter | bool | true | bool | Documented adaptive resampling toggle. Accepted for parity but a no-op in this clean-room build: sampling is always a single nearest source tap (filter 0) to keep HD fuel viable; enable external prefiltering if smoother edges are needed. |
| opacity | enum | Normal | All Opaque, Normal, As Premult | Opacity/transparency handling. All Opaque forces output alpha 1 and treats the source as opaque; Normal and As Premult both sample and output the working premultiplied RGBA8 data unchanged (they coincide in this single-sample warp). |
| use_mask | bool | false | bool | NinoCut adaptation: enables the optional matte input because omitted optional inputs sample as zero in DSL v3. Keep off when no matte is supplied. For lattice kaleidoscopes white areas use the warped result and black areas keep the source; for Polar/Radial the mask scales warp amplitude. |
| mask_use | enum | Luma | Luma, Alpha | How the matte becomes a monochrome mask: Luma = Rec.709 luminance (0.2126R + 0.7152G + 0.0722B) of stored matte RGB; Alpha = matte alpha channel. Active only when use_mask is on. |
| blur_mask | float | 0.05 | 0..8 | Softens the matte before use. Clean-room approximation: sigma = blur_mask * 0.5 * min(width,height) pixels; below 0.001 sigma a single matte tap is used, otherwise a fixed 5-tap cross (center plus +/-sigma on each axis) with Gaussian weights 1 and exp(-0.5). Docs default 0.05, range 0 or greater; clean-room cap 8. Active only when use_mask is on. |
| invert_mask | bool | false | bool | Inverts the matte (1 - mask) so the effect weight is strongest where the matte is black instead of white. Active only when use_mask is on. |

## Presets

- **default_radial**: Documented Sapphire 2027 defaults: 6 slices, Z Dist 1, no rotations, Rotate Inside Speed 30 deg/s, Reflect wrap and Normal opacity.
- **static_six**: Six-slice mirror with auto-rotation stopped (speed 0), Rotate Inside 20 and Z Dist 1.25.
- **twelve_mirrors**: Dense 12-slice wheel with Z Dist 2, Rotate 15, Rotate Kaleido 7.5, Rotate Inside 45, speed 0 and Shift Inside [0.12,-0.06].
- **triangular_box**: Three-slice triangular mirror with Z Dist 1.4, Rotate Kaleido -10, Rotate Inside Speed 60 and Tile wrap.
- **spinning_infinity**: Fast 24-slice wheel: Z Dist 1.7, Rotate Kaleido 5, Rotate Inside Speed 90, Shift Inside [0,0.1] and Reflect wrap.
- **morph_radial**: Half-strength radial warp (Kaleido Amount 0.5), 8 slices, Z Dist 1.1, Rotate Inside 15, speed 0 and No wrap.

## Caps, approximations and fuel

- **Sampling**: one spatial nearest source sample per pixel (input_* filter 0, four channel reads), single shader, no passes or buffers. The documented **Filter** toggle is accepted for parity but is a no-op in this build; prefilter the source externally for smoother edges.
- **Early-outs**: when effective warp weight w = clamp(Kaleido Amount,0,1)*mask is 0, the shader skips all mapping and source resampling and leaves the original pixel untouched (except All Opaque forcing alpha 1). When Wrap is No and the final coordinate is outside source bounds, channels are set to transparent black without source channel reads.
- **Bounded matte taps**: the optional matte is sampled only when use_mask is true. Sigma = blur_mask * 0.5 * min(width, height). Below 0.001 sigma uses one nearest tap; otherwise a fixed 5-tap cross (center plus +/-sigma on X and Y with weights 1 and exp(-0.5)), at most 5 spatial matte taps per pixel (15 channel reads in Luma). This approximates Gaussian Blur Mask and is not an exact separable Gaussian.
- **Amount**: effective amplitude clamps to 0..1; values above 1 saturate. UI exposes 0..4 for authoring safety though docs say 0 or greater.
- **Ranges**: Z Dist clamped 0.001..64; Slices clamped 0.01..64; Rotate, Rotate Kaleido, Rotate Inside and Rotate Inside Speed capped +/-3600; Center and Shift Inside are normalized offsets with practical cap +/-8 frame widths. Rotate Inside Speed is evaluated from source time (seconds), so default 30 makes still backgrounds animate over a sequence; set it to 0 for static output.
- **Clean-room geometry**: Sapphire does not document its mirror-fold parity, source radius scaling, inside rotation sign conventions, or wrap reflection boundary. This build alternates mirror parity per wedge, maps pattern radius directly to source wedge radius after Z Dist scaling, treats positive rotations as clockwise on screen, and relies on the native sampler for Tile/Reflect wrap. At the exact center atan2(0,0)=0 selects wedge 0's boundary sample.
- **Opacity**: Normal and As Premult coincide because sampling and coordinate interpolation operate directly on premultiplied RGBA8. All Opaque sets alpha 1.
- **Not implemented / shared controls**: the documented **Crop Input Parameters** are not implemented. Mocha tracking/masks, motion blur, OCIO color management, pixel-aspect overrides, Load/Save Preset UI and on-screen widgets are host/UI features outside this clean-room effect. Shared Mask is replaced by the optional gated matte.
- **Fuel**: default path (use_mask off) is a single source tap, a few trig/atan2/floor/mod operations and constant branches per pixel. Mask enabled adds at most 5 nearest matte spatial taps. No loops over image dimensions; fuel is linear in pixel count and HD-viable.
