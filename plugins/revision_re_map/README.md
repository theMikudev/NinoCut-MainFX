# RE:Map

NinoCut MainFX clean-room effect `com.themikudev.mainfx.revision_re_map` (catalog slug `revision_re_map`, type effect). Clean-room remake of RE:Vision Effects **RE:Map** (public product page, release notes and tutorial/FAQ notes recorded in `vendor_revisionfx_details.md` and `research/docs/revision/remap.md`).

## Clean-room note

Public RE:Vision Effects documentation was consulted only for the documented capabilities and controls: UV mapping/rerendering with red 0->1 left-to-right and green 0->1 bottom-to-top UV ramps, straight UV maps, alpha-as-transparency in UV maps, tiling and Check UV mode, RE:Map Displace (Warp Amount default 1.0, Displacement Source, modulation channel such as Blue, Show Vectors process mode, Apply To Screen Coords / output Screen Coords, scale 0.0 producing a UV ramp), and RE:Map Planar (four-point perspective plane mapping and inverse mapping, Blend). The complete vendor manual is not published; internal algorithms, full parameter lists, defaults and ranges are undocumented. Every formula, bound, default and preset here is a clean-room choice.

## Behavior and formulas

All three modes run in one shader with no passes. `tiling` (`Clamp`/`Repeat`/`Mirror`) and `sampling` (`Nearest`/`Bilinear`) map to the sampler's wrap (0/1/2) and filter (0/1) arguments.

### UV Map mode
1. Sample the optional `map` input at `(x, y)` nearest clamp: `R`, `G`, `A`.
2. With `uv_alpha_transparency` on, recover straight UVs: `U = R / max(A, 1e-4)`, `V = G / max(A, 1e-4)`. Off: `U = R`, `V = G` and alpha is ignored.
3. **Check UV**: early-out diagnostic showing `(clamp(U,0,1), clamp(V,0,1), 0, A or 1)`; black when no `map` input is present.
4. Otherwise sample the texture at `tx = U * texW - 0.5`, `ty = (1 - V) * texH - 0.5` (V = 0 bottom, V = 1 top). The texture is the optional `texture` input when available, else the source layer. With alpha transparency on, the RGBA sample is multiplied by `A` (coverage); texels with `A < 1e-4` early-out to transparent.
5. Missing `map` input: early-out identity (source unchanged).

### Displace mode
- **Show Vectors** (`process_mode`): diagnostic early-out showing the raw map at `(x, y)`: `R = map R`, `G = map G`, `B = modulation channel value`, alpha 1. Without a map: neutral gray (0.5, 0.5, 0).
- **Vector field**: `mr = map R`, `mg = map G`; modulation `m` is the `modulation_channel` value (Luminance = 0.2126 R + 0.7152 G + 0.0722 B, Red, Green, Blue, Alpha, or None = 1.0). With `gain = Warp Amount * Disp Scale * m`: `dx = (mr - 0.5) * 2 * gain`, `dy = (mg - 0.5) * 2 * gain`.
- **Apply To Screen Coords** (output mode Screen Coords): instead of warping the image, output the UV ramp of the displaced screen coordinate: `R = clamp((x + dx)/(W-1), 0, 1)`, `G = clamp(1 - (y + dy)/(H-1), 0, 1)`, `B = 0`, `A = 1`. With `Disp Scale = 0` (and/or `Warp Amount = 0`) this is a pure screen UV ramp for generating UV maps.
- **Normal**: early-out when the vector is zero or no map/Warp Amount 0; otherwise sample the source at `(x + dx, y + dy)` with the chosen sampling and tiling.

### Planar mode (four-corner perspective)
- Corners `corner_top_left`, `corner_top_right`, `corner_bottom_right`, `corner_bottom_left` are normalized frame coordinates converted to continuous frame coordinates (`corner * frameSize`, pixel centers at +0.5).
- **Forward homography M** (unit square -> quad): Heckbert closed form with `dx1 = q1-q2`, `dx2 = q3-q2`, `dx3 = q0-q1+q2-q3` (and y equivalents), `den = dx1*dy2 - dx2*dy1`:
  `g = (dx3*dy2 - dx2*dy3)/den`, `h = (dx1*dy3 - dx3*dy1)/den`, `a = q1x-q0x+g*q1x`, `b = q3x-q0x+h*q3x`, `c = q0x`, `d = q1y-q0y+g*q1y`, `e = q3y-q0y+h*q3y`, `f = q0y`. Degenerate `|den| < 1e-6` falls back to the affine parallelogram `a = q1x-q0x, b = q3x-q0x, c = q0x, d = q1y-q0y, e = q3y-q0y, f = q0y, g = h = 0`.
- **Pin Texture to Quad**: inverts M via its adjugate/determinant; for output pixel `P = (x+0.5, y+0.5)`, `(u,v) = M^-1(P)`. Inside `u,v in [0,1]` (or always when Tiling is Repeat/Mirror), sample the texture (`texture` input, else source) at `(u*texW-0.5, v*texH-0.5)`; outside with Clamp the warped value is transparent.
- **Texture from Quad**: for output texture pixel `(u,v) = ((x+0.5)/W, (y+0.5)/H)`, compute `P = M(u,v)` and sample the planar image (`map` input, else source) at `(P.x-0.5, P.y-0.5)` when inside the frame (or always with Repeat/Mirror); outside the frame the source pixel is kept.
- **Blend**: output = `mix(source, mapped, Blend/100)` per premultiplied channel; Blend 0 is an early-out. Default corners (0,0)-(1,0)-(1,1)-(0,1) with the source as texture/image form an exact identity.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| mode | enum | `"UV Map"` | UV Map, Displace, Planar | Main | Operating mode. |
| check_uv | bool | `false` | bool | UV Map | UV Map diagnostic view (red = U, green = V, blue = 0). |
| uv_alpha_transparency | bool | `true` | bool | UV Map | Treat UV map alpha as transparency and unpremultiply straight UVs. |
| tiling | enum | `"Clamp"` | Clamp, Repeat, Mirror | Sampling | Texture wrapping. |
| sampling | enum | `"Bilinear"` | Nearest, Bilinear | Sampling | Texture filtering. |
| blend | float | `100` | 0..100 % | Planar | Mix mapped result with original source (0 = early-out). |
| warp_amount | float | `1` | 0..4 x | Displace | Displacement amount multiplier (0 = identity / pure ramp). |
| displacement_scale | float | `50` | 0..500 px | Displace | Pixels of displacement at full vector deflection. |
| modulation_channel | enum | `"Blue"` | Luminance, Red, Green, Blue, Alpha, None | Displace | Channel modulating vector magnitude. |
| process_mode | enum | `"Normal"` | Normal, Show Vectors | Displace | Normal warp or vector-field diagnostic. |
| apply_to_screen_coords | bool | `false` | bool | Displace | Output the displaced screen coordinate as a UV ramp. |
| corner_top_left | vec2 | `[0, 0]` | normalized | Planar | Quad top-left corner. |
| corner_top_right | vec2 | `[1, 0]` | normalized | Planar | Quad top-right corner. |
| corner_bottom_right | vec2 | `[1, 1]` | normalized | Planar | Quad bottom-right corner. |
| corner_bottom_left | vec2 | `[0, 1]` | normalized | Planar | Quad bottom-left corner. |
| mapping_direction | enum | `"Pin Texture to Quad"` | Pin Texture to Quad, Texture from Quad | Planar | Pin texture into the quad or unwrap the planar image into texture space. |

## Presets

| Preset | Description |
| --- | --- |
| uv_remap | Standard UV rerender: straight UV map, alpha transparency, clamp tiling, bilinear. |
| uv_tiled_repeat | UV rerender with repeating UVs beyond 0..1. |
| uv_mirror_nearest | Mirrored tiling, nearest sampling, alpha ignored. |
| check_uv_map | Diagnostic red/green view of the UV map. |
| displace_blue_mod | Displacement warp with Blue modulation (Warp Amount 1, Disp Scale 50 px). |
| show_vectors | Diagnostic vector-field view. |
| uv_ramp_generator | Pure screen-coordinate UV ramp (zero gain) for generating UV maps. |
| displace_screen_coords | Luminance-modulated screen-coordinate UV ramp output. |
| planar_pin | Four-corner perspective pin into a tilted quad. |
| planar_inverse_texture | Unwrap the planar quad image into texture space. |
| planar_feathered | Corner pin blended 65% over the original source. |

## Inputs and output

Implicit `source` (premultiplied RGBA), optional `map` (role `map`) and optional `texture` (role `image`). `rgba8`, dimensions `same`, premultiplied RGBA at source dimensions.

## Caps, approximations, and fuel

- **Mode subset**: the vendor ships RE:Map as a plug-in set (RE:Map UV, Inverse UV, Displace, Planar, Distort, Transform). This plugin supplies one compact effect with UV Map, Displace and Planar modes; standalone RE:Map Distort, RE:Map Transform (UV-to-MV transposition) and the caricature distortion are not implemented.
- **Filtering**: only Nearest and Bilinear sampling are available. The vendor's supersampling (2x2/3x3/4x4 oversampling, Less Memory), mipmapping, adaptive sharpening, Edges Threshold and anti-aliased UV-edge handling are not implemented. UV coordinates are read at pixel centers from the 8-bit map input (RV8), so precision is limited to 8-bit UV maps; the vendor notes 8-bit UV maps are insufficient for precise coordinates.
- **UV convention**: red = U left-to-right 0..1, green = V bottom-to-top 0..1, straight (unpremultiplied) UVs with alpha as transparency, per the vendor FAQ/tutorial notes. No gamma/linear conversion or 16-bit/float input path exists in the RGBA8 input model.
- **Displace**: vector field convention R = horizontal, G = vertical centered at 0.5, scaled by Warp Amount * Disp Scale * modulation channel; Smear, Feedback, Accumulate Folds, forward-warp accumulation and invalid-pixel handling are not implemented. Show Vectors displays the raw map with modulation in blue. Apply To Screen Coords emits a UV ramp (R = U, G = V bottom-to-top, B = 0); pure ramp at zero gain.
- **Planar**: closed-form projective homography (Heckbert); Blend mixes the mapped result with the original source pixel. The vendor's Layer Grow Size, GPU option and non-100% float blending notes are not separately modelled.
- **Inputs fallback**: missing `map` leaves UV Map/Displace as identity (Check UV black) and makes Planar fall back to the source layer; missing `texture` makes UV Map and Planar Pin sample the source layer.
- **Fuel (SDK 1.8.0, 2,000,000,000 cap at HD)**: single shader, no passes, no loops. UV Map: 3 map reads + 4 texture reads (7 reads/px; 3 reads for Check UV/transparent texels; 0 reads when no map). Displace: Show Vectors 2-4 reads, pure ramp 0-2 reads, normal warp 2-4 map reads + 4 source reads (6-8 reads/px; 0 extra reads when early-out). Planar: 4 texture/planar reads + 4 default source reads (8 reads/px; Planar Pin uses 4 texture reads, Texture from Quad 4 planar reads). All paths stay well under 10 reads per pixel with bilinear filtering.
