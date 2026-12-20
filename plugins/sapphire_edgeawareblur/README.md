# EdgeAwareBlur

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_edgeawareblur`. Clean-room implementation of the Boris FX Sapphire 2027 Blur+Sharpen effect **EdgeAwareBlur** (`S_EdgeAwareBlur`) from public documentation only (official EdgeAwareBlur page, summary index, general info). No Sapphire code, presets or binaries were used. Output is `rgba8`, same dimensions, premultiplied RGBA.

## Documented Sapphire behavior
- Blurs areas of similar color; edges between regions of different colors are preserved.
- Inputs: Source (current layer), optional **Edge_Source** (image used to compute edge strength; defaults to the Source, a different image of the same size gives artistic effects) and optional **Matte** (blur only in bright matte areas; affected by Invert Matte and Matte Use).
- Controls: **Blur Amount**, **Blur Rel** (X & Y), **Edge Threshold**, **Edge Smooth**, **Use Alpha Edges**, **Blur Type** (Sharp Edges / Soft Edges / Softer Edges), **Filter** (Box / Triangle / Gauss / Smooth), **Subpixel**, **Invert Matte**, **Matte Use** (Luma / Alpha), **Opacity** (All Opaque / Normal / As Premult), **Show Blur Amount** (host widget toggle).

## NinoCut clean-room model
Public docs list controls, not formulas. The plugin uses two fuel-bounded passes:
- **Pass `ea_e` (edge strength map):** reads the Edge Source (or the main source when no edge_source input is connected) nearest at (x±1, y) and (x, y±1). `gx = 0.5*|L(x+1,y) - L(x-1,y)|`, `gy = 0.5*|L(x,y+1) - L(x,y-1)|` where L is Rec.709 luma. When Use Alpha Edges is on, half the alpha differences across the same neighbours are added. Edge strength `e = clamp((gx + gy + ga - 0.5*Edge Threshold) * 8, 0, 1)`, stored in R/G/B (A = 1).
- **Blur radius:** `rx = 0.5 * Blur Amount * Blur Rel.x * width`, `ry = 0.5 * Blur Amount * Blur Rel.y * height` (Blur Amount capped 0..2, Blur Rel components 0..4). If the amount is 0 or both radii are below 0.5 px, the source passes through unchanged.
- **9 fixed taps:** center plus 8 taps at fixed directions k = 1..8: axial (1,0), (0,1), (-1,0), (0,-1) at normalized distance u = 1 and diagonal (±0.7071, ±0.7071) at u = 0.7071; offsets are `(dir.x * rx, dir.y * ry)`.
- **Sampling:** Sharp Edges with Subpixel on samples bilinearly (filter 1) at fractional offsets; every other mode (and Sharp Edges with Subpixel off) rounds offsets to whole pixels and samples nearest (filter 0), which is the fuel-bounded default path. Coordinates are clamped at frame borders.
- **Working domain:** Normal un-premultiplies each tap RGB by its own alpha and premultiplies the final straight result by the center alpha; All Opaque un-premultiplies stored RGB by tap alpha, ignores alpha and outputs alpha 1; As Premult keeps stored premultiplied RGB. Alpha itself is not blurred.
- **Range weight (per tap):** `d = max(|R_t - R_c|, |G_t - G_c|, |B_t - B_c|)` of working RGB, `et = max(Edge Threshold, 0.01)`. Edge-map values `ce` (center) and `te` (tap) are read from pass `ea_e` at the same offsets. Blur Type:
  - **Sharp Edges:** `rw = (1 - smoothstep(0.85*et, 1.15*et, d)) * (1 - max(ce, te))` — hard region gate plus edge-map rejection, which reinforces strong edges (watercolor/cartoon look).
  - **Soft Edges:** `rw = 1 - smoothstep(0.5*et, 1.5*et, d)` — natural bilateral falloff.
  - **Softer Edges:** `rw = (1 - smoothstep(et, 3*et, d)) * (1 - 0.5*max(ce, te))` — lets pixels near edges blur slightly (soft-focus look).
- **Spatial weight (Filter):** Box = 1; Triangle = `1 - u`; Gauss = `exp(-4.5*u^2)`; Smooth = `exp(-2.25*u^2)` (broader Gaussian used as a compact stand-in for repeated Gaussian filtering; there is no second smoothing pass). Center tap weight is 1.
- **Normalization and matte:** accumulated RGB is divided by the sum of tap weights (center + 8 taps). When the `matte` input is connected, its value (Luma = Rec.709 of matte RGB, or Alpha; inverted by Invert Matte) mixes between the center working pixel (0) and the normalized blurred result (1).
- **Early-outs:** zero Blur Amount / sub-half-pixel radii skip the tap loop; Edge Smooth is stored for parity only (the edge source is not pre-blurred, keeping pass 1 at four luma probes); matte reads happen only when a matte input is connected; Show Blur Amount is a host widget toggle.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| blur_amount | float | 0.4 | 0..2 | Blur width scale (tap radius = 0.5*amount*rel*frame dimension). |
| blur_rel | vec2 | [1, 1] | 0..4 per axis | Relative horizontal/vertical blur widths. |
| edge_threshold | float | 0.1 | 0..1 | Color-range tolerance and edge-map gradient floor (half value). |
| edge_smooth | float | 0 | 0..4 | Parity only; edge source is not pre-blurred. |
| use_alpha_edges | bool | false | bool | Adds alpha gradient to the edge map. |
| blur_type | enum | Sharp Edges | Sharp Edges, Soft Edges, Softer Edges | Range-weight kernel style. |
| filter | enum | Gauss | Box, Triangle, Gauss, Smooth | Spatial tap weighting. |
| subpixel | bool | true | bool | Bilinear taps for Sharp Edges (off / other types = nearest rounded). |
| invert_matte | bool | false | bool | Inverts the matte. |
| matte_use | enum | Luma | Luma, Alpha | Matte channel selection. |
| opacity | enum | Normal | All Opaque, Normal, As Premult | Alpha/opacity processing model. |
| show_blur_amount | bool | true | bool | Host widget toggle; no pixel effect. |

## Inputs
| Name | Role | Required | Description |
| --- | --- | --- | --- |
| source | source | implicit | Premultiplied RGBA8 layer to process. |
| edge_source | image | no | Optional edge source image (`--effect-input edge_source=<image>`); defaults to the main source. |
| matte | matte | no | Optional matte (`--effect-input matte=<image>`): blur applies only in bright matte areas. |

## Presets
| Preset | Description |
| --- | --- |
| default_sharp_edges | Default Sharp Edges Gauss blur. |
| watercolor_cartoon | Stronger Sharp Edges Box blur for flat poster-like regions. |
| soft_natural | Soft Edges bilateral blur. |
| softer_softfocus | Softer Edges soft-focus blur. |
| triangle_median_look | Triangle-filter Sharp Edges blur. |
| smooth_antialias | Broader Smooth filter with Soft Edges. |
| horizontal_streak | Horizontal-only EdgeAwareBlur (Blur Rel Y = 0). |
| premult_matte_alpha | As Premult processing with inverted Alpha matte. |

## Fuel and clean-room notes (SDK 1.8.0)
- Two passes: edge map (4 luma probes, 12 channel reads; alpha probes only when Use Alpha Edges is on) and final shader (9 taps, nearest sampling by default, bilinear only when Sharp Edges + Subpixel).
- Early-outs: zero amount / sub-pixel radii copy the source; edge-map pass has no smoothing taps; matte reads only when connected.
- Approximations versus the undocumented Sapphire implementation: 9-tap bilateral-style quadrature instead of an iterative/multi-pass edge-aware filter; edge map from 1-px central luma/alpha differences; Smooth filter as a broader Gaussian in the same single tap set; Edge Smooth parity-only.
