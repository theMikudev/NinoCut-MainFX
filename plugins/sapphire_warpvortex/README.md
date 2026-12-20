# WarpVortex

Clean-room NinoCut MainFX remake of the documented **Boris FX Sapphire 2027 WarpVortex** effect (plug-in id S_WarpVortex; Sapphire Distort / Warps & Shake category). Only public research documentation was used; no Sapphire source code was copied. Every formula or unit not stated in the docs is a clean-room choice listed below.

## Behavior

WarpVortex twists the source clip into a vortex around a selectable Center. Vortex Start sets the twist referenced to the edge of the frame, Vortex Speed animates it automatically over time, Angle Offset adds a regular rotation (negative values can counter-rotate the rim), Inner Radius phases the twist in near the center to calm distortion and aliasing there, and Z Dist zooms the image before the vortex is applied.

## Inputs and output

- **source** (implicit, premultiplied RGBA8): the clip to warp.
- **matte** (optional extra input, role matte, RGBA8): documented Mask input, gated by **use_mask** (default false) because omitted optional inputs sample as zero in DSL v3. When on, the gray value (Luma or Alpha, optional Blur Mask and Invert Mask) scales warp amplitude by interpolating the sampled coordinate between the untouched source pixel and the fully warped coordinate.
- **Output**: rgba8, same dimensions, premultiplied RGBA clamped 0..1.

## Clean-room mapping

Pixel centers are (x, y), frame center c = ((width-1)/2, (height-1)/2), R = 0.5*min(width, height).

1. **Crop box.** Crop Left/Right/Top/Bottom (pixels, clamped 0..4096 and then to the frame extent) define the wrap domain [bx0..bx1] x [by0..by1]; all crops 0 means the whole frame.
2. **Z Dist.** With z = clamp(Z Dist, 0.001, 64), the pre-vortex coordinate is f = c + (p - c) * z. z > 1 samples farther out (image looks smaller); z < 1 enlarges.
3. **Vortex center and radius.** v = c + Center * width (isotropic frame-width units for both axes, each axis clamped +/-8). Relative vector r = f - v, radius in pixels rho_px = hypot(r), normalized radius rho = rho_px / R. The edge of the frame corresponds approximately to rho = 1 along the short dimension.
4. **Twist profile.** Effective vortex V = clamp(Vortex Start,-3600,3600) + clamp(Vortex Speed,-3600,3600) * time, in approximate degrees at rho = 1. Inner Radius I is clamped 0..8 in units of R. For rho > 0, the vortex term is V * smoothstep(0, I, rho) / rho when I > 0, and V / rho when I = 0; at the exact center the term is 0. This gives a fluid-like 1/r swirl that equals V degrees at the edge, grows toward the center, and is smoothly phased in from 0 over 0 < rho < I so the very center does not alias. Total angular displacement is theta = Angle Offset + vortex term, reduced modulo 2*pi. Positive theta turns the picture clockwise on screen.
5. **Sampling coordinate.** The pre-vortex coordinate f is rotated about v by -theta to obtain the sample coordinate q: q = v + [cos(theta) rx + sin(theta) ry, -sin(theta) rx + cos(theta) ry]. With Z Dist 1, Center 0, Vortex Speed 0 and Angle Offset 0, q = p. A negative Angle Offset with positive Vortex makes the rim (where the vortex term is about V) and the inner region (where the term can exceed |Angle Offset|) rotate in opposite directions.
6. **Matte scaling.** If use_mask is on, the matte value w at the output pixel (sigma = clamp(Blur Mask,0,8) * 0.5 * min(W,H) px; below 0.001 one nearest tap, else a 5-tap cross with weights 1 and exp(-0.5); Invert Mask uses 1-w) scales the whole warp: final coordinate = p + (q - p) * w. A zero matte leaves the pixel untouched; when use_mask is off w = 1.
7. **Wrap and sampling.** With No, mapped coordinates outside [box_min - 0.5, box_max + 0.5) on either axis produce transparent black. Tile repeats the crop box; Reflect mirrors it with period 2*box size. The final value comes from exactly one nearest source tap (input_* filter 0). All Opaque forces output alpha 1; Normal and As Premult keep the premultiplied RGBA8 data.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| vortex_start | float | 36 | -3600..3600 deg | Twist at the edge of the frame; positive turns clockwise. |
| vortex_speed | float | 0 | -3600..3600 deg/s | Automatic twist speed; effective Vortex = start + speed*time. |
| angle_offset | float | 0 | -3600..3600 deg | Regular rotation added to the vortex; negative can counter-rotate inner and outer regions. |
| center | vec2 | [0,0] | +/-8 per axis | Vortex center offset from frame center in frame-width units. |
| inner_radius | float | 0.042 | 0..8 (units of R) | Smoothstep phase-in radius at the center. |
| z_dist | float | 1 | 0.001..64 | Zoom of the image about the frame center before vortexing. |
| wrap_x / wrap_y | enum | "Reflect" | No, Tile, Reflect | Out-of-bounds access inside the crop box. |
| filter | bool | true | | Accepted for parity; no-op (always one nearest tap). |
| opacity | enum | "Normal" | All Opaque, Normal, As Premult | All Opaque forces alpha 1; Normal and As Premult coincide. |
| use_mask | bool | false | | Enables optional matte amplitude scaling. |
| mask_use | enum | "Luma" | Luma, Alpha | Matte channel interpretation. |
| blur_mask | float | 0 | 0..8 | Softens the matte (5-tap cross approximation). |
| invert_mask | bool | false | | Uses 1 - matte. |
| crop_left / crop_right / crop_top / crop_bottom | float | 0 | 0..4096 px | Crops the active processing/wrap box. |

## Presets

- **default_vortex**: documented defaults (Vortex Start 36, Speed 0, Angle Offset 0, Center [0,0], Inner Radius 0.042, Z Dist 1, Reflect/Reflect).
- **slow_spin**: Vortex 90, Speed 45 deg/s, Inner Radius 0.06, Z Dist 1.03 for continuous clockwise whirl.
- **counter_rotate**: Vortex 72 with Angle Offset -110 so the rim turns counter-clockwise while the center still spins clockwise.
- **gentle_twirl**: Vortex 18, Inner Radius 0.12, Z Dist 1.03 for subtle low-distortion swirls.
- **whirlpool**: Vortex 140, Speed 60 deg/s, Angle Offset 20, Center [0.05,-0.02], Inner Radius 0.05, Z Dist 1.08.
- **off_center_black**: Center [0.22,-0.12], No/No wrap, Z Dist 1.15 for transparent exposed borders.

## Caps, approximations and fuel

- **Sampling and fuel**: single shader, no passes/buffers, exactly one nearest source tap per pixel. Early-outs: if Vortex and Angle Offset are both zero, all vortex math (hypot, smoothstep, sin/cos) is skipped and only Z Dist/crop/wrap apply (with Z Dist 1 the tap is the pixel itself); with use_mask on and matte 0 the warp block and sampling math are skipped; out-of-bounds pixels under No write zero without a source tap. Fuel linear in pixel count, HD-viable.
- **Approximations**: the 1/r vortex twist referenced to rho = 1, the smoothstep phase-in over Inner Radius, screen-clockwise sign convention, Center in isotropic frame-width units, R = 0.5*min(W,H) normalization, and Z Dist being scaled by the matte are clean-room reconstructions from the documented behavior. The docs do not publish the internal falloff formula; this build uses the fluid-like profile described above.
- **Ranges and clean-room caps**: Vortex Start/Speed/Angle Offset +/-3600 (docs any), Inner Radius 0..8 (docs 0+), Center +/-8 per axis, Z Dist 0.001..64, Blur Mask 0..8, crops 0..4096 px.
- **Not implemented / shared controls**: adaptive resampling (Filter on), Mocha tracking/masks, motion blur, OCIO color management, pixel-aspect overrides and host preset UI. Normal and As Premult coincide on premultiplied RGBA8.

## References

- Research summary: Boris FX Sapphire 2027 WarpVortex documentation (public docs, revision 9 November 2026), https://borisfx.com/documentation/sapphire/ae/warpvortex/
