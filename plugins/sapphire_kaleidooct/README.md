# KaleidoOct

Clean-room NinoCut MainFX remake of the documented **Boris FX Sapphire 2027 KaleidoOct** effect (catalog id fx-sapphire-kaleidooct; plug-in id com.themikudev.mainfx.sapphire_kaleidooct; Sapphire Stylize / Kaleidoscopes category). Only public research documentation was used; no Sapphire source code was copied. Every formula, unit or constant not stated in the docs is a clean-room choice listed below.

## Behavior

KaleidoOct reflects the source into nested octagonal shells made of 16 mirrored right triangles. Inside parameters modify the source image before reflection, Center and Z Dist transform the complete result including the reflected pattern, and Rotate changes only the reflecting mirrors.

## Inputs and output

- **source** (implicit, premultiplied RGBA8): current layer, the documented Source clip.
- **matte** (optional extra input, role matte, RGBA8): documented Mask input. Because omitted optional inputs sample as zero in DSL v3, mask cross-fade is gated by **use_mask** (default false). When on, white areas use the warped result and black areas keep the source clip. Sampled 1:1 at source pixel coordinates.
- **Output**: rgba8, same dimensions as the source, premultiplied RGBA clamped 0..1.

## Clean-room mapping

Pixel centers are (x, y), frame size is (width, height); angles are radians unless noted.

1. **Complete-result transform.** Pattern center cx = (width-1)/2 + center.x*width, cy = (height-1)/2 + center.y*width. Sample-space offset q = ((x-cx)*ZDist, (y-cy)*ZDist): larger Z Dist samples farther from Center, shrinking the pattern (zoom out).
2. **Mirror rotation.** Positive Rotate is clockwise on screen; inverse mapping gives mx = qx*cos(Rotate)+qy*sin(Rotate), my = -qx*sin(Rotate)+qy*cos(Rotate). Rotate changes only the reflecting mirrors.
3. **Polar fold into one right-triangle wedge.** Let r = hypot(mx,my) and theta = atan2(my,mx). Let a = pi/8 (22.5 degrees), sector width 2a = pi/4 (45 degrees) and m = mod(theta, 2a); the folded polar angle is phi = m if m <= a else 2a - m, so phi is in [0, pi/8]. This folds the circle into 8 apothem-centered sectors and mirrors each across its apothem, yielding 16 congruent right-triangle wedges around the center (each with central angle 22.5 degrees; the regular-octagon right triangle has its right angle at the edge midpoint).
4. **Octagonal shells.** Let circumradius R = 0.5*min(width,height), apothem A = R*cos(pi/8), and boundary radius along direction phi be rmax = A/cos(phi) (equals R at phi=pi/8). Normalize s = r/rmax and apply the radial triangle wave sf = 1 - |mod(s,2) - 1|, which mirrors at s = 1, 2, 3, ... The folded radius is rf = sf*rmax and the folded offset is ox = rf*cos(phi), oy = rf*sin(phi). Each radial band is a regular octagon filled by 16 mirrored right triangles, alternating outward/inward for nested shells.
5. **Inside transform.** Scale (ox,oy) by Inside Z Dist, rotate by -Inside Rotate, and subtract Inside Shift*width from the source frame center: tx = sx + irx - shift.x*width, ty = sy + iry - shift.y*width. Positive Inside Shift moves the source image right/down; positive Inside Rotate is clockwise; larger Inside Z Dist zooms the source out inside the mirrors.
6. **Kaleido Amount.** Sample coordinate = mix((x,y), (tx,ty), clamp(Kaleido Amount,0,1)); 0 is identity, 1 is the full octagonal pattern, values above 1 saturate.
7. **Wrap and sample.** Wrap X/Y independently: No gives transparent black outside the source, Tile repeats, Reflect mirrors around [0,size-1]. One nearest source sample (filter 0), component clamp 0..1.

The mapped source coordinate is then blended with the original pixel by **Kaleido Amount** (0 = identity, 1 = full mapping), wrapped per axis, and sampled once. The optional matte then cross-fades original channels and mapped channels. All Opaque forces output alpha 1; Normal and As Premult both preserve the working premultiplied RGBA8 values.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| center | vec2 | [0,0] | vec2 | Pattern center as a normalized offset from the frame center in frame-width units ([0,0] = frame center). Docs default [0 0], range any; clean-room practical cap +/-8 frame widths. |
| z_dist | float | 2 | 0.001..64 | Scales distance of the entire result from Center. Increase to zoom out (pattern shrinks), decrease to zoom in; default 2. Docs range 0.001 or greater; clean-room cap 64. |
| rotate | float | 0 | -3600..3600 | Rotates the kaleidoscope pattern about Center by this many degrees (positive = clockwise on screen). Docs range any; clean-room cap +/-3600. |
| inside_shift | vec2 | [0,0] | vec2 | Translates the source image inside the kaleidoscope before reflection, as a normalized offset in frame-width units (positive moves the image right/down). Docs default [0 0], range any; clean-room practical cap +/-8 frame widths. |
| inside_z_dist | float | 1 | 0.001..64 | Zooms the source image inside the kaleidoscope before reflection: larger values sample a wider source area so the source shrinks (zoom out) inside the mirrors. Default 1; docs range 0.001 or greater; clean-room cap 64. |
| inside_rotate | float | 0 | -3600..3600 | Rotates the source image inside the kaleidoscope before reflection (positive = clockwise). Default 0; docs range any; clean-room cap +/-3600. |
| kaleido_amount | float | 1 | 0..4 | Overall distortion amount: 0 leaves the source unchanged, 1 gives the normal kaleidoscope. Clean-room implementation interpolates the source coordinate from identity to the kaleidoscope mapping and saturates above 1. Docs range 0 or greater; UI cap 4. |
| wrap_x | enum | Reflect | No, Tile, Reflect | Horizontal out-of-bounds handling for source sampling: No = transparent black outside source bounds; Tile = repeat source copy; Reflect = mirror source at the edges. Docs default [Reflect Reflect]. |
| wrap_y | enum | Reflect | No, Tile, Reflect | Vertical out-of-bounds handling for source sampling: No = transparent black; Tile = repeat; Reflect = mirror. Docs default [Reflect Reflect]. |
| filter | bool | true | bool | Documented adaptive resampling toggle. Accepted for parity but a no-op in this clean-room build: sampling is always a single nearest source tap (filter 0) to keep HD fuel viable; enable external prefiltering if smoother edges are needed. |
| opacity | enum | Normal | All Opaque, Normal, As Premult | Opacity/transparency handling. All Opaque forces output alpha 1 and treats the source as opaque; Normal and As Premult both sample and output the working premultiplied RGBA8 data unchanged (they coincide in this single-sample warp). |
| use_mask | bool | false | bool | NinoCut adaptation: enables the optional matte input because omitted optional inputs sample as zero in DSL v3. Keep off when no matte is supplied. For lattice kaleidoscopes white areas use the warped result and black areas keep the source; for Polar/Radial the mask scales warp amplitude. |
| mask_use | enum | Luma | Luma, Alpha | How the matte becomes a monochrome mask: Luma = Rec.709 luminance (0.2126R + 0.7152G + 0.0722B) of stored matte RGB; Alpha = matte alpha channel. Active only when use_mask is on. |
| blur_mask | float | 0.05 | 0..8 | Softens the matte before use. Clean-room approximation: sigma = blur_mask * 0.5 * min(width,height) pixels; below 0.001 sigma a single matte tap is used, otherwise a fixed 5-tap cross (center plus +/-sigma on each axis) with Gaussian weights 1 and exp(-0.5). Docs default 0.05, range 0 or greater; clean-room cap 8. Active only when use_mask is on. |
| invert_mask | bool | false | bool | Inverts the matte (1 - mask) so the effect weight is strongest where the matte is black instead of white. Active only when use_mask is on. |

## Presets

- **default_octagon**: Documented Sapphire 2027 defaults: octagonal right-triangle mirror pattern at Z Dist 2 with Reflect/Reflect wrap and Normal opacity.
- **nested_octagons**: Larger inner octagon (Z Dist 1.25), half-step mirror rotation 11.25, Inside Z Dist 1.2 and Reflect wrap.
- **mandala_rings**: Many nested octagonal shells: Z Dist 3, Rotate 22.5, Inside Z Dist 1.6 and Tile/Tile wrap.
- **offset_crystal**: Off-center crystal with Center [0.1,0.08], Z Dist 1.7, Rotate -15, Inside Shift [0.12,0.05], Inside Z Dist 0.9 and Inside Rotate 20.
- **turquoise_morph**: Half-strength distortion (Kaleido Amount 0.5) with Z Dist 1.8, Rotate 15 and Reflect wrap.
- **black_tiles**: Tight zoom (Z Dist 0.9) with Inside Z Dist 0.75 and No/No wrap for black transparent borders outside the source.

## Caps, approximations and fuel

- **Sampling**: one spatial nearest source sample per pixel (input_* filter 0, four channel reads), in a single shader with no passes or buffers. The documented **Filter** toggle is accepted for parity but is a no-op in this build; prefilter the plate externally if smoother edges are needed.
- **Early-outs**: when Kaleido Amount is 0 or the active matte weight is 0, the shader skips all mapping and source resampling and leaves the original pixel untouched (except All Opaque forcing alpha 1).
- **Bounded matte taps**: the optional matte is sampled only when use_mask is true. With blur_mask sigma = blur_mask * 0.5 * min(width, height) below 0.001 it uses one nearest tap; otherwise a fixed 5-tap cross (center plus +/-sigma on X and Y, weights 1 and exp(-0.5)); at most 5 spatial matte taps per pixel (15 channel reads in Luma mode). This is an approximation of the documented Gaussian matte blur, not a full separable or pixel-exact Gaussian.
- **Amount**: Kaleido Amount is clamped to 0..1 internally; values above 1 saturate to the normal kaleidoscope mapping. The documented range is 0 or greater; the UI exposes 0..4 for authoring safety.
- **Ranges**: rotations and rotations inside are capped +/-3600 degrees; Z Dist and Inside Z Dist are clamped 0.001..64; Center and Inside Shift are normalized offsets with practical cap +/-8 frame widths. Wrap No returns transparent black outside the source.
- **Geometry is a clean-room reconstruction**: Sapphire does not document its lattice folding, tile size, radial ring spacing or wrap reflection details. This build uses 8 apothem directions x 2 mirror halves = 16 right-triangle wedges folded by angle and nested regular-octagon shells of circumradius 0.5*min(W,H) with radial triangle-wave reflection; at the exact center atan2(0,0)=0 selects the wedge axis.
- **Opacity**: Normal and As Premult coincide because the single nearest sample and channel cross-fade operate directly on premultiplied RGBA8 data; All Opaque sets alpha 1.
- **Not implemented**: shared Mocha tracking/masks, motion blur, OCIO color management, pixel-aspect overrides, Load/Save Preset UI, on-screen widgets and the Crop Input parameters. Shared Mocha controls are replaced by the optional gated matte.
- **Fuel**: default path (use_mask off) performs one source tap (four channels), a handful of trig/fold operations and constant-size branches per pixel. Mask enabled adds at most 5 nearest matte spatial taps. No loops over image dimensions, so fuel stays linear in pixel count and viable at HD.
