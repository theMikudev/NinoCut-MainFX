# Convolve

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_convolve` (catalog `fx-sapphire-convolve`). Clean-room implementation of the Boris FX Sapphire 2027 Blur+Sharpen effect **Convolve** (`S_Convolve`) from public documentation only (official Convolve page, summary index, general info). No Sapphire code, presets or binaries were used. Output is `rgba8`, same dimensions, premultiplied RGBA.

## Documented Sapphire behavior
- Convolves the source with a kernel: at each source point a copy of the kernel is stamped according to that point's brightness. A circular/polygonal kernel resembles RackDefocus, a starburst kernel resembles Glare.
- Inputs: Source (current layer) and optional **Kernel** (filter shape image, black around the edges, non-black center; only the part inside Kernel Crop1/Crop2 is considered).
- **Kernel Size**, **Kernel Rel Width**, **Kernel Rel Height**, **Kernel Center**, **Autocenter**, **Use Color Kernel**, **Show Kernel**, **Kernel Threshold**, **Clamp Below Thresh**, **Kernel Crop1/Crop2**, **Autoscale Mode** (Max Channel, Luma, Indep Channels, Count Nonzero, Kernel Size).
- **Use Gamma**, **Boost Highlights**, **Hilight Threshold**, **Brightness**, **Chroma Distort**, **Threshold**, **Threshold Add Color**, **Combine** (Convolve Only / Screen / Add / Difference), **Mix With Source**, **Edge Mode** (Transparent / Repeat / Reflect), **Soft Borders**, **Opacity** (All Opaque / Normal / As Premult), **Show Kernel Size**, **Show Kernel Crop**.

## NinoCut clean-room model (public docs give controls, not formulas)
- **9-probe stencil:** the kernel is evaluated at nine probes `k = 0..8`: center (0,0), axial (±u, 0), (0, ±v) and diagonal (±0.7071u, ±0.7071v). Probe radii: with a kernel image input `rx = min(0.5 * kw * Kernel Size * RelWidth, 48)`, `ry = min(0.5 * kh * Kernel Size * RelHeight, 48)` (px); without a kernel input `rx = min(4 * Kernel Size * RelWidth, 48)`, `ry = min(4 * Kernel Size * RelHeight, 48)`. This sparse quadrature keeps the cost fixed and inside the SDK 1.8.0 fuel budget instead of integrating every kernel pixel.
- **Procedural kernel (no kernel input connected):** weights are 1.0 at the center probe and 0.6065 (`exp(-0.5)`) at the 8 ring probes — a compact 9-point Gaussian-ring stamp.
- **Kernel image sampling:** when `kernel` is supplied, each probe samples the kernel image nearest at `(kcx + u * kw/2, kcy + v * kh/2)`, where `u`, `v` are the normalized probe offsets in [-1, 1] and `kcx = (kw-1)/2 + (Autocenter ? 0 : Kernel Center.x * kw/2)` (same for y). Probes outside `[Kernel Crop1, Kernel Crop2]` (normalized kernel coordinates) are black.
- **Kernel threshold:** Clamp Below Thresh on: values below Kernel Threshold become 0; off: values whose magnitude is below the threshold become 0. **Use Color Kernel** on keeps separate R/G/B weights; off reduces each probe to Rec.709 luma applied to all channels.
- **Autoscale:** sums are taken over the 9 probe weights (Max Channel = largest of the R/G/B sums shared by all channels; Luma = sum of kernel luminances; Indep Channels = separate per-channel sums; Count Nonzero = number of probes with nonzero weight; Kernel Size = 9). A zero normalizer yields a zero result.
- **Source taps (per probe, skipped when the probe weight is zero):** tap position `(x + u*rx, y + v*ry)`. **Edge Mode / Soft Borders:** with Soft Borders on, any tap outside the frame (pixel centers 0..width-1, 0..height-1) contributes zero while normalizers stay unchanged; with Soft Borders off, Edge Mode selects Transparent (zero outside), Repeat (wrap) or Reflect (mirror) for out-of-frame taps. **Chroma Distort:** R is sampled at `c + (p - c) * (1 + 0.05 * Chroma Distort * r^2)` and B at `c + (p - c) * (1 - 0.05 * Chroma Distort * r^2)`, with `c` the frame center and `r^2` the normalized squared radius of the tap.
- **Opacity domain:** Normal un-premultiplies each tap by its alpha, convolves straight RGB and re-premultiplies the result by the source pixel's alpha; All Opaque ignores alpha (output alpha 1); As Premult convolves stored premultiplied RGB directly. Alpha is not convolved.
- **Source processing:** threshold `t_c = Threshold + max(Threshold Add Color[c], 0)` is subtracted per channel (clamped at 0). Luma above Hilight Threshold is boosted by `1 + Boost Highlights * (luma - Hilight Threshold)`. Use Gamma `g` accumulates `pow(v, g)` and outputs `pow(acc, 1/g)` (skipped at g = 1). Brightness scales the convolved result.
- **Combine and mix:** Convolve Only = convolved; Screen = `1 - (1 - conv)(1 - src)` (clamped); Add = `conv + src`; Difference = `|conv - src|`, where `src` is the working-domain source at the pixel (after threshold/highlight boost, before gamma). Mix With Source interpolates toward `src`. Final RGB is clamped to [0, 1] (and to output alpha in Normal mode).
- **Show Kernel / Show Kernel Size / Show Kernel Crop** are documentation-only overlay toggles in After Effects/Premiere; NinoCut stores them for parity without drawing an overlay.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| kernel_size | float | 1 | 0..8 | Scales kernel radius/footprint (1 = original). Procedural base radius 4 px; image probes span half the kernel image. |
| kernel_rel_width | float | 1 | 0..8 | Horizontal stretch of the kernel footprint. |
| kernel_rel_height | float | 1 | 0..8 | Vertical stretch of the kernel footprint. |
| kernel_center | vec2 | [0, 0] | any | Kernel center offset in normalized kernel units; ignored when Autocenter is on. |
| autocenter | bool | true | bool | Uses the kernel image center and ignores Kernel Center. |
| use_color_kernel | bool | false | bool | Per-channel kernel weights (on) or mono luma kernel (off). |
| show_kernel | bool | false | bool | Overlay toggle stored for parity; no pixel effect. |
| use_gamma | float | 1 | 0.1..4 | Gamma around convolution; > 1 keeps highlights bright. |
| boost_highlights | float | 0 | 0..8 | Scales luma above Hilight Threshold before convolution. |
| hilight_threshold | float | 0.9 | 0..2 | Highlight luma threshold. |
| brightness | float | 1 | 0..8 | Scales convolved result brightness. |
| chroma_distort | float | 0 | -8..8 | Radial R outward / B inward sampling for color fringing. |
| threshold | float | 0 | 0..4 | Subtracted from each source channel before convolution. |
| threshold_add_color | color | [0, 0, 0] | 0..2 per channel | Per-channel addition to Threshold. |
| combine | enum | "Convolve Only" | Convolve Only, Screen, Add, Difference | Combination of convolved image with source. |
| mix_with_source | float | 0 | 0..1 | 0 = combined result, 1 = source. |
| edge_mode | enum | "Transparent" | Transparent, Repeat, Reflect | Out-of-frame tap handling (both axes). |
| kernel_threshold | float | 0.001 | 0..1 | Kernel values below this treated as black. |
| clamp_below_thresh | bool | true | bool | Clamp below threshold to 0 (on) or only zero magnitudes below threshold (off). |
| kernel_crop1 | vec2 | [-0.997, -0.747] | normalized | Upper-left kernel crop corner. |
| kernel_crop2 | vec2 | [0.997, 0.747] | normalized | Lower-right kernel crop corner. |
| autoscale_mode | enum | "Max Channel" | Max Channel, Luma, Indep Channels, Count Nonzero, Kernel Size | Probe-sum kernel normalization. |
| soft_borders | bool | false | bool | On: out-of-frame taps contribute transparent zero; Off: Edge Mode applies. |
| opacity | enum | "Normal" | All Opaque, Normal, As Premult | Alpha/opacity processing model. |
| show_kernel_size | bool | true | bool | UI widget toggle; no pixel effect. |
| show_kernel_crop | bool | false | bool | UI widget toggle; no pixel effect. |

## Inputs
| Name | Role | Required | Description |
| --- | --- | --- | --- |
| source | source | implicit | Premultiplied RGBA8 layer to process. |
| kernel | image | no | Optional kernel image (`--effect-input kernel=<image>`). Black background, non-black center. Sampled nearest at 9 normalized probe positions. |

## Presets
| Preset | Description |
| --- | --- |
| default_soft_stamp | Documented defaults with the built-in 9-point Gaussian-ring stamp. |
| defocus_blur | Compact circular stamp (Size 0.6, Rel 1.2/1.2). |
| starburst_glare | Wide flat stamp (Size 1.8, Rel 2.4/0.35) screened at Brightness 1.6. |
| highlight_glow | Threshold 0.55 + Boost Highlights 1.2, Screen, Brightness 1.8. |
| add_bloom | Threshold 0.4, Add combine, Brightness 1.25, Size 1.4. |
| gamma_highlights | Use Gamma 2.2, Size 1.5. |
| reflect_edges | Edge Mode Reflect, Size 1.3, RelHeight 0.8. |
| chromatic_stamp | Chroma Distort 1.5, Screen, Brightness 1.5, Threshold 0.3. |
| color_kernel_tint | Use Color Kernel on, Use Gamma 2.5, Screen, Threshold 0.2, Brightness 1.8. |
| count_nonzero_bloom | Count Nonzero autoscale, Screen, Threshold 0.5, Brightness 1.2. |

## Caps, approximations and fuel
- Documented "any"/"0 or greater" ranges are capped to finite bounds: Kernel Size / Rel Width / Rel Height 0..8 (probe footprint capped at 48 px), Use Gamma 0.1..4, Boost Highlights 0..8, Hilight Threshold 0..2, Brightness 0..8, Chroma Distort -8..8, Threshold 0..4, Threshold Add Color 0..2, Edge Mode/Crop normalized as documented.
- Public docs do not specify the kernel sampling grid, procedural fallback kernel, width units, autoscale math or combine thresholds. NinoCut evaluates the kernel at 9 probes instead of all kernel pixels (sparse quadrature, not exact integration of large kernels), uses the built-in Gaussian-ring stamp when no kernel input is connected, approximate geometric centering for Autocenter, radial coordinate scaling for Chroma Distort, and soft threshold subtraction for Threshold. Large kernels or high-frequency kernel images can alias because of the 9-probe sampling.
- Edge Mode is exposed as one enum applied to both axes; Show Kernel is a stored parity toggle without overlay drawing.
- **Fuel / passes:** 1 shader, 0 extra passes. Loop 1: 9 probes x 3 kernel reads only when a kernel input exists (0 source reads); without a kernel input it is arithmetic only. Loop 2: up to 9 probes x (1 alpha + 3 RGB nearest reads) = 36 source reads, plus up to 27 kernel reads when a kernel exists; probes with zero kernel weight are skipped before any source read. Center source re-read uses 1 alpha + 3 RGB reads. Cost is independent of Kernel Size.
