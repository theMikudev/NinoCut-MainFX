# KaleidoTriangles

Clean-room NinoCut MainFX remake of the documented **Boris FX Sapphire 2027 KaleidoTriangles** effect (plug-in id com.themikudev.mainfx.sapphire_kaleidotriangles; Sapphire Kaleidoscopes category, S_KaleidoTriangles). Only public research documentation was used; no Sapphire source code was copied. Every formula, unit or constant not stated in the docs is a clean-room choice listed below.

## Behavior

KaleidoTriangles reflects the source clip into a pattern of equilateral triangles. The Inside parameters modify the Source image before reflection forms the pattern. Center and Z Dist transform the complete result, including the reflected pattern, whereas Rotate changes only the reflecting mirrors.

## Inputs and output

- **source** (implicit, premultiplied RGBA8): current layer, the documented Source clip.
- **matte** (optional extra input, role matte, RGBA8): documented Mask input. Because omitted optional inputs sample as zero in DSL v3, the matte path is gated by **use_mask** (default false). When on, white areas use the effect result and black areas keep the source clip (cross-fade at the output pixel). Sampled 1:1 at source pixel coordinates.
- **Output**: rgba8, same dimensions as the source, premultiplied RGBA clamped 0..1.

## Clean-room mapping

1. **Complete-result transform.** Pattern center cx = (W-1)/2 + center.x*W, cy = (H-1)/2 + center.y*W. Sample-space offset q = ((x-cx)*ZDist, (y-cy)*ZDist): larger Z Dist samples farther from center, shrinking the pattern (zoom out).
2. **Mirror rotation.** Positive Rotate is clockwise on screen; the inverse mapping rotates q by -Rotate: mx = qx*cos(Rotate)+qy*sin(Rotate), my = -qx*sin(Rotate)+qy*cos(Rotate). Rotate changes only the mirror axes, so the source orientation set by Inside parameters is independent of it.
3. **Equilateral triangle lattice fold.** With mirror-space triangle side L = 0.6*min(W,H) and H = L*sqrt(3)/2, the lattice is spanned by e1 = (L,0) and e2 = (L/2,H). Cell coordinates are computed as b = my/H, j = floor(b), bf = b - j; xs = mx - j*L/2, c = xs/L, i = floor(c), cf = c - i. The rhombic cell (cf,bf) in [0,1)^2 splits along cf+bf = 1 into two equilateral triangles; when cf+bf > 1 the point is reflected across that diagonal via (fc,fb) = (1-bf, 1-cf), otherwise (fc,fb) = (cf,bf). This folds every point into the canonical equilateral triangle with vertices (0,0), (1,0), (0,1) in (fc,fb) coordinates, tiling the mirror space with equilateral triangle facets.
4. **Centered mirror offset.** The canonical triangle is mapped back to mirror space centered on its centroid: ox = L*(fc + 0.5*fb - 0.5), oy = H*(fb - 1/3).
5. **Inside transform.** Scale the offset by Inside Z Dist (larger samples a wider source region, zooming the source out inside the mirrors), rotate by -Inside Rotate (positive = clockwise), then subtract Inside Shift*W from the source frame center: tx = scx + irx - shift.x*W, ty = scy + iry - shift.y*W.
6. **Kaleido Amount.** The sampled coordinate is mix((x,y), (tx,ty), clamp(Kaleido Amount, 0, 1)): 0 returns the untouched source, 1 is the full triangle pattern, fractional values glide continuously between them; values above 1 saturate.
7. **Wrap and sample.** Wrap X/Y independently: No leaves the coordinate unchanged (out-of-range pixels sample transparent black); Tile uses mod(q, size); Reflect mirrors around [0, size-1]. The coordinate is sampled once with nearest filtering (filter 0), clamp wrap and component clamp 0..1. The optional matte cross-fades original channels (black) and mapped channels (white); All Opaque forces output alpha 1, Normal and As Premult preserve premultiplied RGBA8.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| center | vec2 | [0,0] | vec2 | Pattern center as a normalized offset from the frame center in frame-width units ([0,0] = frame center; y also uses frame width). Docs default [0 0], range any; clean-room practical cap +/-8 frame widths. |
| z_dist | float | 2 | 0.001..64 | Scales the distance of the entire result from Center. Increase to zoom out (pattern shrinks), decrease to zoom in; default 2. Docs range 0.001 or greater; clean-room cap 64. |
| rotate | float | 0 | -3600..3600 | Rotates the kaleidoscope reflection pattern about Center by this many degrees (positive = clockwise on screen). Docs range any; clean-room cap +/-3600. |
| inside_shift | vec2 | [0,0] | vec2 | Translates the source image inside the kaleidoscope before it is reflected, as a normalized offset in frame-width units (positive moves the image right/down; y also uses frame width). Docs default [0 0], range any; clean-room practical cap +/-8 frame widths. |
| inside_z_dist | float | 1 | 0.001..64 | Zooms the source image in or out inside the kaleidoscope before reflection: larger values sample a wider source area so the source shrinks (zoom out) inside the mirrors. Default 1; docs range 0.001 or greater; clean-room cap 64. |
| inside_rotate | float | 0 | -3600..3600 | Rotates the source image inside the kaleidoscope before reflection (positive = clockwise). Default 0; docs range any; clean-room cap +/-3600. |
| kaleido_amount | float | 1 | 0..4 | Overall distortion amount: 0 leaves the source unchanged, 1 gives the normal kaleidoscope. Clean-room implementation interpolates the source coordinate from identity to the kaleidoscope mapping and saturates above 1. Docs range 0 or greater; UI cap 4. |
| wrap_x | enum | Reflect | No, Tile, Reflect | Horizontal out-of-bounds handling for source sampling: No = transparent black outside source bounds; Tile = repeat source copy; Reflect = mirror source at the edges. Docs default [Reflect Reflect]. |
| wrap_y | enum | Reflect | No, Tile, Reflect | Vertical out-of-bounds handling for source sampling: No = transparent black; Tile = repeat; Reflect = mirror. Docs default [Reflect Reflect]. |
| filter | bool | true | bool | Documented averaging-resampling toggle. Accepted for parity but a no-op in this clean-room build: sampling is always a single nearest source tap (filter 0) to keep HD fuel viable; enable external prefiltering if smoother edges are needed. |
| opacity | enum | Normal | All Opaque, Normal, As Premult | Opacity/transparency handling. All Opaque forces output alpha 1 and treats the source as opaque; Normal and As Premult both sample and output the working premultiplied RGBA8 data unchanged (they coincide in this single-sample warp). |
| use_mask | bool | false | bool | NinoCut adaptation: enables the optional matte/mask input because omitted optional inputs sample as zero in DSL v3. Keep off when no matte is supplied. White areas use the Mask effect result and black areas keep the source clip. |
| mask_use | enum | Luma | Luma, Alpha | How the matte/mask becomes a monochrome weight: Luma = Rec.709 luminance (0.2126R + 0.7152G + 0.0722B) of stored matte RGB; Alpha = matte alpha channel. Active only when use_mask is on. |
| blur_mask | float | 0.05 | 0..8 | Softens the matte/mask before use. Clean-room approximation: sigma = blur_mask * 0.5 * min(width,height) pixels; below 0.001 sigma a single matte tap is used, otherwise a fixed 5-tap cross (center plus +/-sigma on each axis) with Gaussian weights 1 and exp(-0.5). Docs default 0.05, range 0 or greater; clean-room cap 8. Active only when use_mask is on. |
| invert_mask | bool | false | bool | Inverts the matte/mask (1 - weight) so the effect is strongest where the matte is black instead of white. Active only when use_mask is on. |

## Presets

- **default_triangles**: Documented Sapphire 2027 defaults: equilateral triangle mirror lattice at Z Dist 2, Reflect/Reflect wrap, Normal opacity.
- **spinning_prism**: Rotated triangle mirrors (Rotate 30) with larger Z Dist 2.4, Inside Z Dist 1.25, Inside Rotate -15 and Tile/Tile wrap.
- **offset_triad**: Off-center triangle field shifted by Center [0.12,-0.08] with Z Dist 1.4, Rotate -20, Inside Shift [0.15,-0.1], Inside Z Dist 0.8 and Inside Rotate 30.
- **dense_triangles**: Dense equilateral mirror field: Z Dist 4, Rotate 15, Inside Z Dist 1.5 and Reflect/Reflect wrap.
- **soft_morph_tri**: Half-strength distortion (Kaleido Amount 0.45) with Rotate 10, gliding from the untouched source toward the triangle pattern.
- **void_edges_tri**: Frame-filling crystal with tight Z Dist 1.2, Rotate 20, Inside Z Dist 1.8 and No/No wrap for transparent-black borders.

## Caps, approximations and fuel

- **Sampling**: one spatial nearest source sample per pixel (input_* filter 0, four channel reads), single shader, no passes or buffers. The documented **Filter** toggle is accepted for parity but is a no-op; prefilter the plate externally if smoother edges are needed.
- **Early-outs**: when Kaleido Amount is 0 or the active matte weight is 0, the shader skips all mapping and source resampling and leaves the original pixel untouched (except All Opaque forcing alpha 1).
- **Bounded matte taps**: the optional matte is sampled only when use_mask is true; blur_mask sigma below 0.001 uses one nearest tap, otherwise a fixed 5-tap cross (weights 1 and exp(-0.5)), at most 5 matte taps per pixel. Approximation of Gaussian matte blur.
- **Amount**: Kaleido Amount is clamped to 0..1 internally; values above 1 saturate to the normal mapping. The documented range is 0 or greater; the UI exposes 0..4 for authoring safety.
- **Ranges**: rotations and inside rotations are capped +/-3600 degrees; Z Dist and Inside Z Dist are clamped 0.001..64; Center and Inside Shift are normalized offsets with practical cap +/-8 frame widths. Wrap No returns transparent black outside the source.
- **Geometry is a clean-room reconstruction**: Sapphire does not document its mirror-lattice folding, facet size or centering. This build uses equilateral triangles of side 0.6*min(W,H) in mirror space via the rhombic cell + diagonal fold, with the canonical triangle centered on its centroid; this yields mirrored equilateral facets that tile the plane seamlessly.
- **Opacity**: Normal and As Premult coincide because the single nearest sample and channel cross-fade operate directly on premultiplied RGBA8; All Opaque sets alpha 1.
- **Not implemented**: shared Mocha tracking/masks, motion blur, OCIO color management, pixel-aspect overrides, Load/Save Preset UI, on-screen widgets and Crop Input parameters.
- **Fuel**: default path (use_mask off) does one source tap (four channels), a handful of arithmetic/fold operations and constant-size branches per pixel; mask enabled adds at most 5 nearest matte taps. No loops over image dimensions or facet counts, so fuel stays linear in pixel count and viable at HD.
