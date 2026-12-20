# DefocusPrism

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_defocusprism`. Clean-room implementation of the Boris FX Sapphire 2027 Blur+Sharpen effect **DefocusPrism** (`S_DefocusPrism`) from public documentation only (official DefocusPrism page, summary index, general info). No Sapphire code, presets or binaries were used. Output is `rgba8`, same dimensions, premultiplied RGBA.

## Documented Sapphire behavior
- Defocuses the source clip's color channels into rings; the rings have differing widths.
- Inputs: Source (current layer) and optional **Mask** (white uses the result, black uses the Source).
- Controls: **Defocus Width**, **Rel Height**, **Shape** (Circle, 3..8 sides), **Show Shape**, **Roundness**, **Rotate**, **Bokeh**, **Lens Noise**, **Noise Freq**, **Noise Freq Rel X**, **Noise Seed**, **Gauss Blur**, **Use Gamma**, **Boost Highlights**, **Hilight Threshold**, **Brightness**, **Offset Darks**, **Scale Color**, **Chroma Sep**, **Chroma Ringthick**, **Chroma Distort**, **Mix With Source**, **Edge Mode** (Transparent / Repeat / Reflect), **Opacity** (All Opaque / Normal / As Premult), **Mask Use** (Luma / Alpha), **Blur Mask**, **Invert Mask**, **Show Defocus Width** (host widget toggle).

## NinoCut clean-room model
Public docs list controls, not formulas. The shader is a single fuel-bounded pass:
- **Ring kernel (9 fixed taps):** one center tap plus 8 ring taps at fixed 45-degree directions (k = 1..8). The outer ring radius is `R = min(width, height) * 0.5 * Defocus Width` (Defocus Width capped 0..2) and each tap is stretched vertically by Rel Height. Odd taps sit on the inner band radius `R * max(0.05, 1 - 0.5 * Chroma Ringthick)`, even taps on the outer band radius `R * (1 + 0.5 * Chroma Ringthick)`, so Chroma Ringthick controls the radial ring width. No trig is needed for tap directions or for Circle.
- **Channel rings (Chroma Sep):** each channel uses its own ring radius: red `R * (1 + 0.5 * Chroma Sep)`, green `R`, blue `R * (1 - 0.5 * Chroma Sep)` (Chroma Sep clamped -1..1). Ring taps therefore read only one channel each (3 reads per tap instead of 4-12).
- **Iris shape:** for polygon shapes (3..8 sides) the ring radius is multiplied by `iris_r(local angle)` evaluated in the rotated iris frame (`local = (k-1)*45deg - Rotate`). `polyf = cos(pi/n) / cos(mod(ang + pi/n, 2pi/n) - pi/n)` is the regular-polygon boundary radius; Roundness blends `polyf` toward 1 for 0..1, pinches sides (cos(n*ang) modulation) for negative values and pinches corners for values above 1, with a floor of 0.15. Circle ignores Roundness. Show Shape draws this same shape field `clamp((iris_r - r)*6 + 0.5, 0, 1)` over a centered preview radius `clamp(Defocus Width*0.5, 0.02, 0.45) * min(w,h)`, modulated by Bokeh, as opaque grayscale.
- **Weights and Bokeh:** center weight `wc = clamp(0.25 + 0.2*Bokeh, 0.02, 0.45)`, shared across channels; the 8 ring taps share `(1 - wc)/8`. Negative Bokeh darkens the center (ring-like defocus), positive Bokeh brightens the core.
- **Lens Noise:** optional (only when Lens Noise > 0): each ring tap weight is multiplied by `max(0, 1 + Lens Noise * 0.8 * (noise2(...) - 0.5))`, with noise coordinates `(x + cos*rg)/w * Noise Freq * Noise Freq Rel X` and `(y + sin*rg*relH)/h * Noise Freq` using Noise Seed. The center tap is not noised.
- **Chroma Distort:** radial chromatic aberration applied to the R and B ring/channel tap positions around the frame center: R tap position is scaled by `1 + 0.05 * Chroma Distort * r^2` and B by `1 - 0.05 * Chroma Distort * r^2`, where `r^2` is the normalized squared radius of that tap. G is unwarped.
- **Gauss Blur:** compact approximation (extra work only when Gauss Blur > 0): blends the ring result with a 5-tap cross average of the straight source (center weight 1, four axial taps at half the defocus radius at `y * Rel Height` with weight `exp(-0.5) = 0.6065`) by `gauss/(1+gauss) * 0.6`. It is not a separable multi-pass Gauss blur.
- **Highlight boost and gamma:** straight working values are scaled by `1 + Boost Highlights * (luma - Hilight Threshold)` when luma exceeds the threshold, clamped to [0, 1]. Use Gamma `g` accumulates `pow(v, g)` per tap and raises the sum to `1/g` (skipped when g = 1). Accumulated weights are not renormalized, so skipped taps (Transparent edge mode or Lens Noise) darken/lighten as they would in a stamp convolution.
- **Edge Mode / Soft edges:** Transparent drops out-of-frame taps (zero, no renormalization); Repeat wraps coordinates (mod); Reflect mirrors coordinates. All sampling is nearest (filter 0), no bilinear taps.
- **Opacity:** Normal un-premultiplies each tap by its own alpha and, after processing, premultiplies the straight result by the center pixel alpha (alpha itself is not defocused); All Opaque ignores alpha, un-premultiplies stored RGB by tap alpha and outputs alpha 1; As Premult keeps stored premultiplied RGB working values (RGB is clamped to source alpha on output).
- **Result:** working straight (or stored premultiplied for As Premult) result is scaled by Brightness, gets `c + Offset Darks * max(1 - c, 0)`, is multiplied by Scale Color (per channel), clamped to [0, 1] and mixed with the source by Mix With Source.
- **Mask input:** when a mask image is supplied, the mask is sampled at the pixel (Luma = Rec.709 luminance of the mask RGB, or Alpha), optionally inverted, and the final premultiplied result is interpolated between the stored source and the effect output (white = result, black = source). Blur Mask is stored for parity only; the mask is not blurred (no extra mask taps).
- **Show Defocus Width** is a host widget toggle and not part of this manifest.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| defocus_width | float | 0.088 | 0..2 | Ring width as a fraction of the short frame side; ring radius = 0.5 * Defocus Width * min(w, h). |
| rel_height | float | 1 | 0.01..8 | Relative vertical iris/ring height. |
| shape | enum | Circle | Circle, 3 sides..8 sides | Iris shape. |
| show_shape | bool | false | bool | Grayscale iris preview instead of the defocused result. |
| roundness | float | 0 | -4..4 | Polygon roundness / star / flower modifier. |
| rotate | float | 0 | -360..360 deg | Rotates the iris shape. |
| bokeh | float | 0 | -1..1 | Center weight of the ring kernel (negative = ring-like, positive = brighter core). |
| lens_noise | float | 0 | 0..4 | Deterministic weight noise on ring taps. |
| noise_freq | float | 40 | 0.01..200 | Lens noise frequency. |
| noise_freq_rel_x | float | 1 | 0.01..16 | Relative horizontal noise frequency. |
| noise_seed | float | 0.123 | 0..100 | Lens noise seed. |
| gauss_blur | float | 0 | 0..4 | Blends in a compact 5-tap cross Gaussian source average. |
| use_gamma | float | 1 | 0.1..4 | Gamma around the convolution. |
| boost_highlights | float | 0 | 0..4 | Highlight luma boost. |
| hilight_threshold | float | 0.9 | 0..2 | Highlight luma threshold. |
| brightness | float | 1 | 0..4 | Result brightness scale. |
| offset_darks | float | 0 | -1..1 | Adds gray to darker regions. |
| scale_color | color | [1, 1, 1] | 0..4 per channel | Per-channel color scale. |
| chroma_sep | float | 0.3 | -1..1 | Separation of the R/G/B channel rings. |
| chroma_ringthick | float | 0.3 | 0.01..1 | Radial thickness of each channel ring. |
| chroma_distort | float | 0 | -8..8 | Radial chromatic aberration around the frame edges. |
| mix_with_source | float | 0 | 0..1 | 0 = defocused result, 1 = source. |
| edge_mode | enum | Reflect | Transparent, Repeat, Reflect | Out-of-frame tap handling. |
| opacity | enum | Normal | All Opaque, Normal, As Premult | Alpha/opacity processing model. |
| mask_use | enum | Luma | Luma, Alpha | Mask channel selection. |
| blur_mask | float | 0.05 | 0..4 | Parity only; mask is not blurred in this compact build. |
| invert_mask | bool | false | bool | Inverts the mask. |

## Inputs
| Name | Role | Required | Description |
| --- | --- | --- | --- |
| source | source | implicit | Premultiplied RGBA8 layer to process. |
| mask | matte | no | Optional mask image (`--effect-input mask=<image>`): white = result, black = source. |

## Presets
| Preset | Description |
| --- | --- |
| default_prism | Default circle ring with separated R/G/B rings. |
| soft_neutral | Neutral soft defocus without color ring separation. |
| six_blade_hex | Hexagonal iris with brighter core and light lens noise. |
| ring_bokeh | Ring-like defocus (negative Bokeh) with thick channel rings and boosted highlights. |
| triplet_star | Star-pinched triangle iris with strong ring separation and radial chroma distortion. |
| heavy_gauss_soften | Wide five-sided defocus with compact Gauss smoothing and source mix. |
| shape_preview | Show Shape preview for tuning Shape, Roundness and Rotate. |

## Fuel and clean-room notes (SDK 1.8.0)
- Single shader, no passes; 9 fixed taps (center + 8 ring taps), one channel read per ring tap and nearest sampling throughout.
- No trig for Circle or for tap directions (fixed 45-degree constants). Polygon shapes call one cos-based radius function per ring tap.
- Noise runs only when Lens Noise > 0; Gauss taps (4 extra taps) only when Gauss Blur > 0; gamma pow calls only when Use Gamma != 1; Chroma Distort coordinate warp only when Chroma Distort != 0; mask reads only when a mask input is connected; Show Shape and zero-width early paths skip the ring loop entirely.
- Approximations versus the undocumented Sapphire implementation: 8-direction ring sampling instead of full circular integration; polygon radius at 8 fixed directions; Gauss Blur as a blended 5-tap cross average; Blur Mask parity-only.
