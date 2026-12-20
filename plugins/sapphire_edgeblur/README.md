# EdgeBlur

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_edgeblur` (catalog `fx-sapphire-edgeblur`). Clean-room implementation of the Boris FX Sapphire 2027 Blur+Sharpen effect **EdgeBlur** (`S_EdgeBlur`), built only from public documentation (official EdgeBlur page, Sapphire summary index and general info). No Sapphire code, presets or binaries were used. Output is `rgba8`, same dimensions, premultiplied RGBA.

## Documented Sapphire behavior
- Detects edges (in the optional Edge_Source clip, or in the main Source when Edge_Source is not connected) and applies blur to the Source only at those locations.
- **Blur Width** sets the blur width (default 0.112); **Edge Width** sets the width of the edge area to blur within (default 0.112); **Edge Strength** scales how much of the blurred source replaces the edges (default 0.5); **Edge Threshold** removes minor edges/speckles (default 0).
- **Show**: Result (source with blurred edges) or Edges (only the edge image, for tuning).
- **Subpixel** enables subpixel blur widths for smooth animation.
- **Matte Use** Luma/Alpha reduces an optional matte; **Opacity** Normal / All Opaque / As Premult; **Show Blur Width** is an AE/Premiere on-screen widget toggle.

## NinoCut clean-room model (public docs give controls, not formulas)
- **Edge gradient (pass `edge_p`):** Rec.709 luma of the optional `edge_source` input (or `source` if unavailable) is sampled nearest at x±1 and y±1; central differences `gx = (L(x+1,y)-L(x-1,y))/2`, `gy = (L(x,y+1)-L(x,y-1))/2`; edge amount `e = clamp((hypot(gx,gy) - Edge Threshold) * 4, 0, 1)`. Edge Threshold is in luma-gradient units (0 = every non-flat area is an edge).
- **Edge band (passes `edge_h`, `edge_v`):** a soft max-tent dilation grows the edge map. Half-width `h = 0.5 * clamp(Edge Width, 0, 4) * frame dimension` (width for horizontal, height for vertical). Five nearest taps at `round(k/2 * h)`, `k = -2..2`, are scaled by tent falloff `1 - 0.25*|k|` (1, 0.75, 0.5) and combined with max. Edge Width below ~1 px leaves the edge map un-grown (1 px edges). Both passes read nearest (`filter 0`) and skip when the band is smaller than half a pixel.
- **Blur (passes `blur_h`, `blur_v`):** separable 5-tap Gaussian `w_k = exp(-0.5 k^2)` at offsets `(k/2) * h`, `h = 0.5 * clamp(Blur Width, 0, 4) * frame dimension`. Subpixel on: fractional offsets with bilinear pass/source samples; off: offsets rounded to whole pixels and nearest samples. Blur Width 0 skips the loops and passes the working values through.
- **Opacity model:** Normal un-premultiplies source RGB, blurs straight RGB + alpha, blends at edges and re-premultiplies by the resulting alpha. All Opaque ignores input alpha (work alpha 1, output alpha 1). As Premult processes stored premultiplied RGB + alpha directly and outputs premultiplied values without re-multiplication.
- **Edge replacement (shader):** `amount = clamp(grown_edge * Edge Strength * 2, 0, 1)`; working result `mix(work_source, work_blurred, amount)`, converted back to premultiplied output per Opacity.
- **Show = Edges:** outputs the grown edge map (0..1) as grayscale RGB with alpha 1; matte, opacity and blur are bypassed.
- **Optional matte (input `matte`):** auto-detected with `input_available("matte")` (no adapter switch). `matte = clamp(Rec.709 luma of stored matte RGB, 0, 1)` for Matte Use Luma or `clamp(matte alpha, 0, 1)` for Alpha; the Result is interpolated `mix(source, result, matte)` in stored premultiplied space. Without a matte input the effect applies everywhere. EdgeBlur has no Invert Matte control in the researched docs, so none is exposed.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| blur_width | float | 0.112 | 0..4 (x frame dimension) | Blur width at edges as a fraction of the frame dimension (horizontal uses width, vertical uses height). Fixed 5-tap Gaussian per axis. |
| edge_width | float | 0.112 | 0..4 (x frame dimension) | Width of the edge band to blur within, as a fraction of the frame dimension. |
| edge_strength | float | 0.5 | 0..4 (x) | Scales how much blurred source replaces edges (amount = clamp(grown_edge * edge_strength * 2, 0, 1)). |
| edge_threshold | float | 0 | 0..4 (luma gradient) | Subtracted from the gradient magnitude before edge detection; removes minor edges/speckles. |
| show | enum | "Result" | Result, Edges | Result = source with blurred edges; Edges = grown edge map preview (grayscale, alpha 1). |
| subpixel | bool | true | bool | On: bilinear blur taps for fractional widths. Off: rounded whole-pixel blur taps (nearest). |
| matte_use | enum | "Luma" | Luma, Alpha | How the optional matte input is reduced to monochrome. |
| opacity | enum | "Normal" | All Opaque, Normal, As Premult | Alpha/opacity processing model. |
| show_blur_width | bool | true | bool | AE/Premiere on-screen widget toggle; stored for parity, no pixel effect. |

## Inputs
| Name | Role | Required | Description |
| --- | --- | --- | --- |
| source | source | implicit | Premultiplied RGBA8 layer to process. |
| edge_source | image | no | Optional Edge Source clip (`--effect-input edge_source=<image>`); its Rec.709 luma drives edge detection. Falls back to source when absent. |
| matte | matte | no | Optional restriction matte (`--effect-input matte=<image>`); bright areas receive the effect. |

## Presets
| Preset | Description |
| --- | --- |
| default_soft_edges | Documented defaults (Blur Width 0.112, Edge Width 0.112, Edge Strength 0.5, Edge Threshold 0). |
| crisp_antialias | Narrow edge band, small blur, stronger replacement. |
| heavy_edge_soften | Wide blur and wide edge band at full replacement. |
| threshold_clean | Ignores minor gradients and blurs only strong edges. |
| edges_preview | Show = Edges preview of the grown edge map. |
| premult_glow_edges | As Premult, whole-pixel taps, stronger replacement. |
| all_opaque_bloom | All Opaque fast path with moderate blur and band. |

## Caps, approximations and fuel
- Documented "0 or greater" ranges are capped to finite manifest bounds: Blur Width and Edge Width 0..4 (frame fraction, modeled like Sapphire Blur's Blur Amount), Edge Strength 0..4, Edge Threshold 0..4. Out-of-range values are clamped in the shader.
- Public docs do not specify EdgeBlur's edge operator, edge-band growth, blur filter or width units. NinoCut uses central-difference luma gradients, a 5-tap separable max-tent edge band, a frame-fraction width convention, and a bounded 5-tap Gaussian per axis. Edge Width < ~1 px keeps sharp 1-px edges; large widths are sparsely sampled and can show tent steps.
- Subpixel applies to the blur taps only; edge-band taps are nearest whole-pixel offsets. Show = Edges bypasses matte and opacity.
- **Fuel / passes:** 5 `rgba32f` passes + shader (6 of 8). Typical work per pixel: `edge_p` 12 nearest reads; `edge_h`/`edge_v` up to 5 nearest pass reads each (skipped when half-width < 0.5 px); `blur_h` up to 5 samples x 4 channels (20 reads, bilinear when Subpixel is on) and `blur_v` 5 x 4 bilinear pass reads (both shrink to 4 nearest reads at Blur Width 0); shader reads 1 pass tap, 4 source channels and 1 matte read (or 3 for Luma) only when the matte input exists. No width-dependent tap count.
