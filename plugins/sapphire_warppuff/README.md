# WarpPuff

Clean-room NinoCut MainFX remake of the documented **Boris FX Sapphire 2027 WarpPuff** effect (plug-in id S_WarpPuff; Sapphire Distort / Warps & Shake category). Only public research documentation was used; no Sapphire source code was copied. Every formula or unit not stated in the docs is a clean-room choice listed below.

## Behavior

WarpPuff warps the source clip according to the gradient of its own (optionally smoothed) luminance. By default brighter regions puff outward and darker regions shrink inward, like using the image as a soft lens. Direction `Shrivel` or a negative Amount reverses the effect, Rotate Warp Dir turns the displacement field sideways so similar tones twist, and Wrap X/Y plus the Crop parameters control where samples come from outside the active rectangle.

## Inputs and output

- **source** (implicit, premultiplied RGBA8): the clip to warp.
- **matte** (optional extra input, role matte, RGBA8): documented Mask input, gated by **use_mask** (default false) because omitted optional inputs sample as zero in DSL v3. When on, the gray value (Luma or Alpha, optional Blur Mask and Invert Mask) scales the warp amplitude by interpolating the sampled coordinate between the untouched source pixel and the fully warped coordinate.
- **Output**: rgba8, same dimensions, premultiplied RGBA clamped 0..1.

## Clean-room mapping

Pixel centers are (x, y), frame size is (width, height), m = min(width, height).

1. **Crop box.** Crop Left/Right/Top/Bottom (pixels, clamped 0..4096 and then to the frame extent) define the active box [bx0..bx1] x [by0..by1]; with all crops 0 this is the whole frame. Mapping, wrapping and out-of-bounds tests are relative to this box.
2. **Smoothed luminance gradient.** Smoothness S is clamped 0..4 and converted to a probe distance d = max(1, 0.025 * S * m) pixels. Four nearest source probes at (x-d, y), (x+d, y), (x, y-d), (x, y+d) are mapped through the active crop box and per-axis wrap (No clamps probes to the box edge so the lens field has no artificial crop-edge spike). Their Rec.709 luma values L-, L+, U, D give gx = (L+ - L-)/(2d), gy = (D - U)/(2d): a central-difference gradient smoothed over a 2d stencil. This is the clean-room approximation of "blur the source before determining warp directions and amounts".
3. **Displacement.** Let Amount A be clamped to +/-8, Direction sign s = +1 for Puff and -1 for Shrivel, and Rotate Warp Dir r in degrees (positive = clockwise on screen). Rotate the gradient, (rgx, rgy) = rot(r) * (gx, gy), then dx = rgx * A * s * 0.4 * m and dy = rgy * A * s * 0.4 * m. The vector length is capped at |A| * 0.0625 * m so sharp low-smoothness edges cannot explode. Sampling at p + d moves the sample uphill toward brighter centers, which expands bright areas outward and shrinks dark ones (Puff); Shrivel or a negative Amount reverses it. Rotating the displacement relative to the gradient produces twist instead of pure expansion.
4. **Matte scaling.** If use_mask is on, the matte value w is evaluated at the output pixel (sigma = clamp(Blur Mask,0,8) * 0.5 * m pixels; below 0.001 sigma one nearest tap, otherwise a fixed 5-tap cross with weights 1 and exp(-0.5); Invert Mask computes 1-w). The final coordinate is p + d * w, so a zero matte leaves the pixel untouched and partial matte values scale the warp continuously. When use_mask is off, w = 1.
5. **Wrap and sampling.** With No, a mapped coordinate outside [box_min - 0.5, box_max + 0.5) on either axis produces transparent black. Tile repeats the crop box with its own period; Reflect mirrors it with period 2*box size. The final source value uses exactly one nearest tap (input_* filter 0). All Opaque forces output alpha 1; Normal and As Premult preserve the premultiplied RGBA8 data.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| direction | enum | "Puff" | Puff, Shrivel | Puff expands brighter areas and shrinks darker ones; Shrivel reverses both. |
| amount | float | 0.5 | -8..8 | Scales distortion; negative flips puffs/shrivels. 0 preserves the source. Docs default 0.5, range any. |
| smoothness | float | 0.4 | 0..4 | Gradient stencil radius d = max(1, 0.025*S*min(W,H)) px; 0 gives per-pixel probes. Docs default 0.4, range 0+. |
| rotate_warp_dir | float | 0 | -3600..3600 | Rotates the displacement direction in degrees (positive clockwise on screen), twisting similar tones. |
| wrap_x / wrap_y | enum | "Reflect" | No, Tile, Reflect | Out-of-bounds access inside the crop box. |
| filter | bool | true | | Accepted for parity; no-op because sampling is always one nearest tap. |
| opacity | enum | "Normal" | All Opaque, Normal, As Premult | All Opaque forces alpha 1; Normal and As Premult coincide on premultiplied RGBA8. |
| use_mask | bool | false | | Enables the optional matte amplitude scaling. |
| mask_use | enum | "Luma" | Luma, Alpha | Matte channel interpretation. |
| blur_mask | float | 0 | 0..8 | Softens the matte; 5-tap cross approximation as above. |
| invert_mask | bool | false | | Uses 1 - matte. |
| crop_left / crop_right / crop_top / crop_bottom | float | 0 | 0..4096 px | Crops the active processing/wrap box. |

## Presets

- **default_puff**: documented defaults (Puff, Amount 0.5, Smoothness 0.4, Rotate 0, Reflect/Reflect).
- **shrivel_dark**: Shrivel at 0.6; darker regions expand and highlights pinch inward.
- **swirl_twist**: Puff at 0.8 with Smoothness 0.8 and Rotate Warp Dir 35 for clockwise liquid twisting.
- **broad_bloom**: gentle Puff at 0.45 with large Smoothness 1.8 for a soft, broad highlight bloom.
- **crisp_glass**: Puff 1.2 with tiny Smoothness 0.2 and Rotate Warp Dir -50 for crisp refracted edges.
- **transparent_edges**: No/No wrap at Amount 0.7, Rotate 15, Smoothness 1.0 so exposed borders turn transparent.

## Caps, approximations and fuel

- **Sampling and fuel**: single shader, no passes/buffers. The normal path performs four nearest luminance probes (four RGBA source taps total, each used for RGB luma) plus one nearest source tap per pixel. Early-outs: Amount 0, or matte 0 with use_mask on, skip all probes and warp math, leaving the untouched source tap; out-of-bounds pixels write zero without any source tap. Fuel is linear in pixel count, HD-viable.
- **Approximations**: Smoothness is a four-probe central-difference stencil rather than a true Gaussian pre-blur; displacement scale (0.4*m), magnitude cap (0.0625*|Amount|*m), probe spacing (0.025*S*m), clockwise screen-angle rotation and the crop-box wrap mapping are clean-room reconstructions. The matte scales the warp amplitude rather than cross-fading the final image, per the docs. Blur Mask uses a fixed 5-tap Gaussian-weighted cross.
- **Ranges and clean-room caps**: Amount +/-8 (docs any), Smoothness 0..4 (docs 0+), Rotate Warp Dir +/-3600, Blur Mask 0..8, crops 0..4096 px.
- **Not implemented / shared controls**: adaptive resampling (Filter on), Mocha tracking/masks, motion blur, OCIO color management, pixel-aspect overrides and host preset UI are outside this single-frame effect. Normal and As Premult coincide on premultiplied RGBA8.

## References

- Research summary: Boris FX Sapphire 2027 WarpPuff documentation (public docs, revision 9 November 2026), https://borisfx.com/documentation/sapphire/ae/warppuff/
