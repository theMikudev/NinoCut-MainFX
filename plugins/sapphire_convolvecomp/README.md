# ConvolveComp

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_convolvecomp`. Clean-room implementation of the Boris FX Sapphire 2027 Blur+Sharpen effect **ConvolveComp** (`S_ConvolveComp`) from public documentation only (official ConvolveComp page, summary index, general info). No Sapphire code, presets or binaries were used. Output is `rgba8`, same dimensions, premultiplied RGBA.

## Documented Sapphire behavior
- Convolves front and back images with a kernel and composites them using a matte. The kernel acts as a filter shape stamped at each source point according to local brightness; a circular/polygonal kernel can mimic RackDefocusComp, a starburst kernel can mimic GlareComp. Kernel size may differ between front and back.
- Inputs: Foreground (current layer), **Background** (defaults to None), **Matte** (alpha specifies Foreground opacities; defaults to the Foreground alpha; affected by Invert Matte and Matte Use), **Kernel** (optional filter shape image; only the part inside Kernel Crop1/Crop2 is considered).
- Controls: **Size Front**, **Size Back**, **Size Rel X**, **Size Rel Y**, **Kernel Center**, **Autocenter**, **Use Color Kernel**, **Show Kernel**, **Use Gamma**, **Matte Gamma**, **Boost Highlights**, **Hilight Threshold**, **Comp Premult**, **Front Brightness**, **Front Opacity**, **Front Threshold**, **Threshold Add Color**, **Back Brightness**, **Combine** (Convolve Only / Screen / Add / Difference), **Edge Mode** (Transparent / Repeat / Reflect), **Kernel Threshold**, **Clamp Below Thresh**, **Kernel Crop1**, **Kernel Crop2**, **Autoscale Mode** (Max Channel / Luma / Indep Channels / Count Nonzero / Kernel Size), **Matte Use** (Luma / Alpha), **Invert Matte**, **Soft Borders**, **Opacity** (All Opaque / Normal / As Premult), plus host widget toggles.

## NinoCut clean-room model
Public docs list controls, not formulas. The shader is a single fuel-bounded pass with a 9-probe stencil (same quadrature as the suite's Convolve remake):
- **Probes:** k = 0 center (0,0); axial (±1, 0), (0, ±1); diagonal (±0.7071, ±0.7071). Probe radii: with a kernel image `rx = min(0.5 * kw * Size * RelX, 32)`, `ry = min(0.5 * kh * Size * RelY, 32)`; without a kernel image `rx = min(4 * Size * RelX, 32)`, `ry = min(4 * Size * RelY, 32)` px. Front uses Size Front/RelX/RelY, Back uses Size Back/RelX/RelY (Size Back 0 collapses all Back probes to the pixel, so Back is not blurred). Both for Front and Back offsets are `(u * rx, v * ry)`.
- **Kernel weights:** when a `kernel` image is connected, each probe samples the kernel nearest at `(kcx + u*kw/2, kcy + v*kh/2)` with `kcx = (kw-1)/2 + (Autocenter ? 0 : Kernel Center.x * kw/2)` (same for y); probes outside `[Kernel Crop1, Kernel Crop2]` (normalized coordinates) are black. Raw R/G/B probe values pass Clamp Below Thresh: on = values below Kernel Threshold become 0; off = magnitudes below the threshold become 0. Use Color Kernel on keeps separate R/G/B weights; off converts each probe to Rec.709 luma used for all channels.
- **Autoscale:** sums are taken over the 9 probes. Max Channel = largest of the R/G/B sums (shared by all channels); Luma = sum of probe luminances; Indep Channels = separate per-channel sums; Count Nonzero = number of probes with nonzero weight; Kernel Size = 9. A zero normalizer yields zero weights. Without a kernel image the built-in stamp is already normalized: center weight 0.1708746, ring probe weight 0.1036420 (1 and exp(-0.5) divided by 1 + 8*exp(-0.5) = 5.852245).
- **Edge handling:** if the tap is outside the frame, Transparent (Edge Mode default) contributes zero; Repeat wraps coordinates (mod); Reflect mirrors coordinates. Soft Borders on forces transparent handling (zero out-of-frame taps) regardless of Edge Mode. Combined weight of a probe is the average `(kwr + kwg + kwb)/3`; probes whose total weight is zero are skipped entirely (early-out). All sampling is nearest (filter 0).
- **Front (source) working RGB:** with As Premult (`opacity`), stored RGB is used directly. Otherwise, if Comp Premult is on, RGB is un-premultiplied by the effective matte at the tap (`rgb / max(m, eps)`); if Comp Premult is off, RGB is used as straight. Effective matte `m` at a tap = (Matte input connected ? (Matte Use Alpha ? matte alpha : Rec.709 luma of matte RGB) : source alpha), optionally inverted, clamped 0..1, and forced to 0 for out-of-frame taps.
- **Front Threshold / Threshold Add Color / Boost Highlights:** per-channel threshold `t_c = Front Threshold + max(Threshold Add Color[c], 0)` is subtracted from working RGB (clamped at 0). Luma above Hilight Threshold is boosted by `1 + Boost Highlights * (luma - Hilight Threshold)`; working values are clamped to [0, 4].
- **Gamma:** Use Gamma `g` accumulates `pow(value, g)` per tap and raises the accumulated Front/Back RGB to `1/g` (skipped when g = 1). Matte Gamma `mg` does the same for the accumulated Front matte/opacity: `sum(w * pow(m, mg))` then `pow(sum, 1/mg)` (skipped when mg = 1).
- **Back (background) working RGB:** when a background input is connected: As Premult keeps stored RGB; otherwise RGB is un-premultiplied by the Back tap alpha (All Opaque also un-premultiplies by alpha). Back alpha accumulates linearly as `sum(w * alpha)` (All Opaque: in-frame weight sum). With no background input, Back is transparent black and no Back samples are taken.
- **Brightness and opacities:** convolved Front RGB is scaled by Front Brightness; convolved Back RGB by Back Brightness. Front opacity `c_fa`: All Opaque = Front Opacity; otherwise `clamp(convolved matte * Front Opacity, 0, 1)`. Back opacity `c_ba`: All Opaque = 1; otherwise `clamp(convolved back alpha, 0, 1)`.
- **Layers (premultiplied):** convolved Front `Fp = Front RGB * c_fa` (As Premult: stored convolved RGB * Front Opacity), convolved Back `Bp = Back RGB * c_ba`. Original Front `Op` uses the same threshold/highlight-boosted working RGB at the pixel times `oa0` = All Opaque ? Front Opacity : clamp(original matte * Front Opacity, 0, 1).
- **Combine:** base `X = Op + Bp * (1 - oa0)` (original Front over convolved Back), base alpha `xa = oa0 + c_ba * (1 - oa0)`. **Convolve Only** = `Fp + Bp * (1 - c_fa)`, alpha `c_fa + c_ba * (1 - c_fa)`. **Screen** = `1 - (1 - clamp(X)) * (1 - clamp(Fp))` with alpha `xa + c_fa * (1 - xa)`. **Add** = `X + Fp` with the same alpha. **Difference** = `|clamp(X) - clamp(Fp)|` with alpha `max(xa, c_fa)`.
- **Output:** All Opaque forces alpha 1 and clamps RGB to [0, 1]; Normal and As Premult clamp RGB to [0, output alpha]. All samples are nearest; out-of-frame transparency and skipped probes are not renormalized, so borders fade as expected from stamped convolution. Show Kernel is a host overlay toggle stored for parity only.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| size_front | float | 1 | 0..8 | Kernel size for Front convolution (0 = no spread). |
| size_back | float | 0 | 0..8 | Kernel size for Back convolution (0 = no back blur). |
| size_rel_x | float | 1 | 0..8 | Horizontal kernel stretch. |
| size_rel_y | float | 1 | 0..8 | Vertical kernel stretch. |
| kernel_center | vec2 | [0, 0] | normalized | Kernel center offset (ignored with Autocenter). |
| autocenter | bool | true | bool | Use kernel image center. |
| use_color_kernel | bool | false | bool | Per-channel kernel weights vs mono luma kernel. |
| show_kernel | bool | false | bool | Parity-only host overlay toggle. |
| use_gamma | float | 1 | 0.1..4 | Gamma around Front/Back convolution. |
| matte_gamma | float | 1 | 0.1..4 | Gamma around Front matte/opacity convolution. |
| boost_highlights | float | 0 | 0..8 | Highlight luma boost on Front. |
| hilight_threshold | float | 0.9 | 0..2 | Highlight luma threshold. |
| comp_premult | bool | true | bool | Foreground stored premultiplied by matte (on) or straight (off). |
| front_brightness | float | 1 | 0..8 | Convolved Front brightness scale. |
| front_opacity | float | 1 | 0..1 | Front opacity scale before compositing. |
| front_threshold | float | 0 | 0..4 | Per-channel threshold subtracted from Front before convolution. |
| threshold_add_color | color | [0, 0, 0] | >= 0 per channel | Per-channel addition to Front Threshold. |
| back_brightness | float | 1 | 0..8 | Convolved Back brightness scale. |
| combine | enum | Convolve Only | Convolve Only, Screen, Add, Difference | Front/Back/source combination mode. |
| edge_mode | enum | Transparent | Transparent, Repeat, Reflect | Out-of-frame tap handling. |
| kernel_threshold | float | 0.001 | 0..1 | Kernel probe values below this are treated as black. |
| clamp_below_thresh | bool | true | bool | Clamp below threshold to zero (on) or zero only magnitudes below threshold (off). |
| kernel_crop1 | vec2 | [-0.997, -0.747] | normalized | Upper-left kernel crop corner. |
| kernel_crop2 | vec2 | [0.997, 0.747] | normalized | Lower-right kernel crop corner. |
| autoscale_mode | enum | Max Channel | Max Channel, Luma, Indep Channels, Count Nonzero, Kernel Size | Kernel probe-sum normalization. |
| matte_use | enum | Alpha | Luma, Alpha | Matte input channel selection. |
| invert_matte | bool | false | bool | Invert the matte. |
| soft_borders | bool | false | bool | Force transparent out-of-frame taps. |
| opacity | enum | Normal | All Opaque, Normal, As Premult | Alpha/opacity model. |

## Inputs
| Name | Role | Required | Description |
| --- | --- | --- | --- |
| source | source | implicit | Foreground premultiplied RGBA8 layer (current layer). |
| background | background | no | Optional Back clip (`--effect-input background=<image>`), composited under the Front. |
| matte | matte | no | Optional matte (`--effect-input matte=<image>`): Foreground opacity (Alpha default, or Luma); also un-premultiplies/keys the Foreground when Comp Premult is on. |
| kernel | image | no | Optional kernel shape image (`--effect-input kernel=<image>`), sampled nearest at 9 probes. Without it a normalized 9-point Gaussian-ring stamp is used. |

## Presets
| Preset | Description |
| --- | --- |
| default_front_blur | Default light Gaussian-ring blur of the Foreground. |
| larger_front_soften | Larger, slightly stretched Foreground blur. |
| front_and_back_blur | Blurs Front (size 2) and Back (size 4) and composites. |
| front_glow_screen | Thresholded Front convolved and screened over the base for glow/glare. |
| front_glare_add | Stretched additive glare with highlight boost and Front Threshold. |
| difference_edges | Difference combine for a high-pass-like outline. |
| premult_backdrop | As Premult Front+Back convolution with Reflect edge mode. |
| color_kernel_star | Gamma 1.8 / Luma autoscale setup for use with an attached kernel image. |

## Fuel and clean-room notes (SDK 1.8.0)
- Single shader, no passes; 9 probes (center + 4 axial + 4 diagonal); nearest sampling throughout; zero-weight probes are skipped; Back samples only when a background input is connected; matte samples only when a matte input is connected; gamma pow calls only when Use Gamma/Matte Gamma != 1.
- Without a kernel input, loop 1 is skipped and normalized procedural weights are used; with a kernel input, loop 1 computes the autoscale sums from 9 nearest kernel probes (3 reads each).
- Approximations versus the undocumented Sapphire implementation: 9-probe stencil quadrature instead of integrating the whole kernel image; probe radii capped at 32 px; feature-film exact autoscale, kernel sampling, Combine and opacity formulas are clean-room interpretations from public control descriptions; Show Kernel is parity-only.
