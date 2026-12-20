# WarpCornerPin

Clean-room NinoCut MainFX remake of the documented **Boris FX Sapphire 2027 WarpCornerPin** effect (plug-in id S_WarpCornerPin; Sapphire Distort / Warps & Shake category). Only public research documentation was used; no Sapphire source code was copied. Every formula or unit not stated in the docs is a clean-room choice listed below.

## Behavior

WarpCornerPin applies a 3D perspective warp that aligns the source image corners with four specified points, useful for fitting a layer onto a billboard, screen or other planar surface. Corner1/2/3/4 are the lower-left, lower-right, upper-right and upper-left source corners in screen space. Bulge adds a directional perspective bend, Wrap X/Y handles outside access, Filter is a parity toggle and Opacity handles alpha.

## Inputs and output

- **source** (implicit, premultiplied RGBA8): the clip to warp.
- **Output**: rgba8, same dimensions, premultiplied RGBA clamped 0..1. Pixels not mapped from the source under No wrap are transparent black. No extra input is declared (the public effect-specific docs list no matte input for WarpCornerPin).

## Clean-room mapping

Pixel centers are (x, y), frame size is (width, height), center C = ((width-1)/2, (height-1)/2).

1. **Corner coordinate system.** Corner pins use per-axis normalized frame coordinates centered on the frame: x = -0.5/+0.5 at the left/right frame edges and y = -0.5/+0.5 at the top/bottom frame edges (clamped +/-16 in the shader). This makes identity corners [-0.5, 0.5] exact at every aspect ratio and preserves the documented Sapphire defaults, which intentionally form a twisted bow-tie quad.
2. **Forward homography.** Let p0 = Corner4 (source upper-left, u,v = 0,0), p1 = Corner3 (upper-right, 1,0), p2 = Corner2 (lower-right, 1,1), p3 = Corner1 (lower-left, 0,1). The closed-form square-to-quad homography in Heckbert form is X = (a*u + b*v + c)/(g*u + h*v + 1), Y = (d*u + e*v + f)/(g*u + h*v + 1), solved from p0..p3. Degenerate corner sets with near-zero determinant produce transparent black.
3. **Inverse mapping and Bulge.** For output pixel (x,y), dx = (x-cx)/(width-1), dy = (y-cy)/(height-1). Bulge first perturbs dx" = dx + bx*0.8*dx*(dx^2+dy^2), dy" = dy + by*0.8*dy*(dx^2+dy^2) with bx,by = clamp(Bulge, -1, 1); [0,0] is identity. The inverse homography (adjugate cofactors divided by the projective w) maps (dx",dy") back to source (u,v).
4. **Sampling.** sx = u*(width-1), sy = v*(height-1). Under Wrap No, coordinates outside [-0.5, width-0.5) x [-0.5, height-0.5) write transparent black; Tile repeats with period width/height; Reflect mirrors with period 2*width/2*height. Valid pixels use one nearest source tap (filter 0) with all channels clamped 0..1. All Opaque forces output alpha 1; Normal and As Premult preserve premultiplied RGBA8.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| corner1 | vec2 | [-0.806,0.133] | any | Output position of the source lower-left corner in frame-center-relative, per-axis normalized frame coordinates: x = -0.5/+0.5 at the left/right frame edges and y = -0.5/+0.5 at the top/bottom frame edges. Docs default [-0.806 0.133], range any; shader clamps each axis to +/-16. |
| corner2 | vec2 | [0.389,0.577] | any | Output position of the source lower-right corner in the same normalized frame coordinates (+/-0.5 = frame edges). Docs default [0.389 0.577], range any; shader clamps each axis to +/-16. |
| corner3 | vec2 | [-0.556,-0.441] | any | Output position of the source upper-right corner in the same normalized frame coordinates (+/-0.5 = frame edges). Docs default [-0.556 -0.441], range any; shader clamps each axis to +/-16. |
| corner4 | vec2 | [0.611,-0.485] | any | Output position of the source upper-left corner in the same normalized frame coordinates (+/-0.5 = frame edges). Docs default [0.611 -0.485], range any; shader clamps each axis to +/-16. |
| bulge | vec2 | [0,0] | any | Clean-room directional pincushion-like bulge about the frame center in normalized output coordinates: dx' = dx + bx*0.8*dx*(dx^2+dy^2), dy' = dy + by*0.8*dy*(dx^2+dy^2), clamped -1..1 per axis. [0,0] is identity. Public docs list range -1..1 and '1 = no distortion' while also listing default [0 0]; this build resolves the conflict as signed -1..1 around 0. |
| wrap_x | enum | No | No, Tile, Reflect | Horizontal out-of-bounds access: No = transparent/black beyond source borders, Tile = repeat copies, Reflect = mirrored copies (period 2*width). Docs default for this effect: No. |
| wrap_y | enum | No | No, Tile, Reflect | Vertical out-of-bounds access: No = transparent/black beyond source borders, Tile = repeat copies, Reflect = mirrored copies (period 2*height). Docs default for this effect: No. |
| filter | bool | true | true / false | Documented adaptive resampling toggle. Accepted for parity but a no-op in this clean-room build: sampling is always a single nearest source tap (input_* filter 0) to stay within SDK 1.8.0 fuel; prefilter the source externally if smoother edges are needed. |
| opacity | enum | Normal | All Opaque, Normal, As Premult | Opacity/transparency handling. All Opaque forces output alpha 1; Normal and As Premult both sample and output the working premultiplied RGBA8 data unchanged (they coincide in this single-sample nearest warp). |

## Presets

- **default_bowtie**: Documented Sapphire 2027 default pins (a twisted bow-tie quad), Bulge [0,0], No/No wrap, Filter on.
- **identity_frame**: Undistorted full-frame mapping with the four corners at the frame edges.
- **billboard_tilt**: Receding screen/billboard quad narrower at the top, transparent outside.
- **keystone_top**: Top edge narrowed symmetrically for keystone correction.
- **rotated_screen**: Skewed and rotated screen placement in the upper-right frame area.
- **tiled_quad**: Smaller quad with horizontal tiling and vertical reflection filling the surrounding frame.
- **bulged_card**: Full-frame mapping with directional Bulge to bend perspective across both axes.

## Caps, approximations and fuel

- **Sampling**: one nearest source sample per pixel (input_* filter 0), single shader, no loops, no passes or buffers. **Filter** is accepted for parity but is a no-op; prefilter the source externally for smoother edges.
- **Projective model**: the public docs call this a 3D perspective warp but do not give the formula. This build uses an exact planar homography in per-axis frame-normalized coordinates, so straight source lines stay straight inside the pinned quad and all four corners land exactly on the pins.
- **Bulge approximation**: the docs list Bulge default [0,0] with range -1..1 and also say "a value of 1 gives no distortion". To keep the documented default an identity, this build treats Bulge as signed -1..1 around 0 and implements a radial pincushion-like perturbation about the frame center in output space; it is not a true bulge projection along the quad axes.
- **Defaults note**: the documented default pins form a self-crossing bow-tie quad, kept for parity as `default_bowtie`; use `identity_frame` for an undistorted mapping.
- **Early-outs / guards**: degenerate forward or inverse homography returns transparent black; projective w near zero returns transparent black; Wrap No out-of-bounds pixels skip sampling. Identity-frame inputs still run the closed-form inversion (constant arithmetic, no loops).
- **Ranges and clean-room caps**: corners clamped +/-16 frame units; Bulge clamped -1..1 per axis.
- **Not implemented / shared controls**: Crop Input Parameters, Mocha tracking/masks, motion blur, OCIO color management, pixel-aspect overrides, preset UI and Show Corner1-4 widget toggles are outside this single-frame effect. Normal and As Premult coincide on premultiplied RGBA8.
- **Fuel**: closed-form constants plus one nearest source tap per valid pixel; constant branches, no loops. Fuel linear in pixel count and HD-viable.

## References

- Research summary: Boris FX Sapphire 2027 WarpCornerPin documentation (public docs, revision 9 November 2026), https://borisfx.com/documentation/sapphire/ae/warpcornerpin/
- Boris FX Sapphire product page: https://borisfx.com/products/sapphire/
