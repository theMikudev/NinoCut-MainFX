# RackDefocus

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_rackdefocus`. Clean-room implementation of the Boris FX Sapphire 2027 Blur+Sharpen effect **RackDefocus** (`S_RackDefocus`) from public documentation only (official RackDefocus page, summary index, general info). No Sapphire code, presets or binaries were used. Output is `rgba8`, same dimensions, premultiplied RGBA.

## Documented Sapphire behavior
- Creates a defocused version of the source clip by convolving with a circle of confusion; bright spots become clean defocused shapes rather than being smoothed away. Iris shape is set with Shape / Points, Roundness and Rotate; Use Gamma changes the relative brightness of blurred highlights.
- Inputs: Source (current layer) and optional **Mask** (white uses the result, black uses the Source; affected by Invert Mask and Mask Use).
- Controls: **Mode** (Defocus Color / Defocus Mono), **Defocus Width**, **Rel Height**, **Shape** (Circle, 3..8 sides), **Show Shape**, **Roundness**, **Rotate**, **Bokeh**, **Lens Noise**, **Noise Freq**, **Noise Freq Rel X**, **Noise Seed**, **Gauss Blur**, **Use Gamma**, **Boost Highlights**, **Hilight Threshold**, **Chroma Distort**, **Color Fringing**, **Brightness**, **Offset Darks**, **Mix With Source**, **Edge Mode** (Transparent / Repeat / Reflect), **Soft Borders**, **Opacity** (All Opaque / Normal / As Premult), **Mask Use** (Luma / Alpha), **Blur Mask**, **Invert Mask**, **Show Defocus Width** (host widget toggle).

## NinoCut clean-room model
Public docs list controls, not formulas. The shader is a single fuel-bounded pass:
- **Iris kernel (9 fixed taps):** one center tap plus 8 boundary taps at fixed 45-degree directions (k = 1..8; constants, no trig). Iris radius `R = min(width, height) * 0.5 * Defocus Width` (Defocus Width capped 0..2), y offsets stretched by Rel Height.
- **Iris shape:** for polygon shapes (3..8 sides) the boundary radius is multiplied by `iris_r(sides, roundness)` evaluated at local angle `(k-1)*45deg - Rotate`, so the polygon rotates relative to the fixed tap grid. `polyf = cos(pi/n) / cos(mod(ang + pi/n, 2pi/n) - pi/n)` is the regular polygon radius; Roundness blends `polyf` toward 1 for 0..1, adds a star modulation `1 - 0.35*roundness*cos(n*ang)` for negative values and a flower modulation `1 - 0.15*(roundness-1)*cos(n*ang)` above 1, with a 0.15 floor. Circle ignores Roundness. Show Shape draws this same shape field `clamp((iris_r - r)*6 + 0.5, 0, 1)` over a centered preview radius `clamp(Defocus Width*0.5, 0.02, 0.45)*min(w,h)`, modulated by Bokeh, as opaque grayscale.
- **Weights and Bokeh:** center weight `wc = clamp(0.25 + 0.2*Bokeh, 0.02, 0.45)`; the 8 boundary taps share `(1 - wc)/8`. Negative Bokeh darkens the center into a ring-like defocus; positive Bokeh brightens the core.
- **Lens Noise:** optional (only when Lens Noise > 0): each boundary tap weight is multiplied by `max(0, 1 + Lens Noise*0.8*(noise2(...) - 0.5))` at noise coordinates `(x + cos*rg)/w * Noise Freq * Noise Freq Rel X` and `(y + sin*rg*relH)/h * Noise Freq` with Noise Seed. The center tap is not noised.
- **Color Fringing:** ring radius per channel: red `rg * max(0.05, 1 + 0.2*Color Fringing)`, green `rg`, blue `rg * max(0.05, 1 - 0.2*Color Fringing)`; in Defocus Mono all three use the green radius. Each tap reads only one channel per ring (plus alpha when un-premultiplying).
- **Chroma Distort:** radial chromatic aberration on the R and B tap coordinates around the frame center: R positions scale by `1 + 0.05*Chroma Distort*r^2` and B positions by `1 - 0.05*Chroma Distort*r^2` (r^2 normalized squared radius of the tap). G is unwarped.
- **Mono mode:** working values are converted to Rec.709 luma before accumulation; the result is replicated to R, G and B.
- **Highlight boost and gamma:** straight working values are scaled by `1 + Boost Highlights*(luma - Hilight Threshold)` when luma exceeds the threshold, clamped to [0, 1]. Use Gamma `g` accumulates `pow(v, g)` per tap and raises the sum to `1/g` (skipped when g = 1).
- **Gauss Blur:** compact approximation, extra work only when Gauss Blur > 0: blends the iris result with a 5-tap cross average of the working source (center weight 1, four axial taps at half the defocus radius at `y * Rel Height` with weight `exp(-0.5) = 0.6065`) by `gauss/(1+gauss)*0.6`.
- **Edge Mode / Soft Borders:** Transparent drops out-of-frame taps (zero contribution, no renormalization); Repeat wraps (mod); Reflect mirrors. Soft Borders on forces transparent handling regardless of Edge Mode. All sampling is nearest (filter 0).
- **Opacity:** Normal un-premultiplies each tap by its alpha, processes straight RGB and premultiplies the result by the center pixel alpha (alpha is not defocused); All Opaque ignores alpha (un-premultiplies by tap alpha) and outputs alpha 1; As Premult keeps stored premultiplied RGB working values (RGB clamped to source alpha on output).
- **Result:** working result is scaled by Brightness, gets `c + Offset Darks*max(1 - c, 0)`, is clamped and mixed with the source by Mix With Source.
- **Mask input:** when connected, mask = Rec.709 luma of mask RGB or mask alpha (`mask_use`), optionally inverted; the final stored output is interpolated between the source and the effect result. Blur Mask is stored for parity only (mask is not blurred). Show Defocus Width is a host widget toggle with no pixel effect.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| mode | enum | Defocus Color | Defocus Color, Defocus Mono | Color or monochrome defocus. |
| defocus_width | float | 0.088 | 0..2 | Defocus width as a fraction of the short frame side. |
| rel_height | float | 1 | 0.01..8 | Relative vertical iris height. |
| shape | enum | Circle | Circle, 3 sides..8 sides | Iris shape. |
| show_shape | bool | false | bool | Grayscale iris preview. |
| roundness | float | 0 | -4..4 | Polygon roundness / star / flower modifier. |
| rotate | float | 0 | -360..360 deg | Rotates the iris shape. |
| bokeh | float | 0 | -1..1 | Center weight of the iris kernel. |
| lens_noise | float | 0 | 0..4 | Deterministic weight noise on boundary taps. |
| noise_freq | float | 40 | 0.01..200 | Lens noise frequency. |
| noise_freq_rel_x | float | 1 | 0.01..16 | Relative horizontal noise frequency. |
| noise_seed | float | 0.123 | 0..100 | Lens noise seed. |
| gauss_blur | float | 0 | 0..4 | Blends in a compact 5-tap cross Gaussian source average. |
| use_gamma | float | 1 | 0.1..4 | Gamma around the convolution. |
| boost_highlights | float | 0 | 0..4 | Highlight luma boost. |
| hilight_threshold | float | 0.9 | 0..2 | Highlight luma threshold. |
| chroma_distort | float | 0 | -8..8 | Radial chromatic aberration around frame edges. |
| color_fringing | float | 0 | -4..4 | Per-channel focal radius (color rings around objects). |
| brightness | float | 1 | 0..4 | Result brightness scale. |
| offset_darks | float | 0 | -1..1 | Adds gray to darker regions. |
| mix_with_source | float | 0 | 0..1 | 0 = defocused result, 1 = source. |
| edge_mode | enum | Reflect | Transparent, Repeat, Reflect | Out-of-frame tap handling. |
| soft_borders | bool | false | bool | Forces transparent out-of-frame handling. |
| opacity | enum | Normal | All Opaque, Normal, As Premult | Alpha/opacity processing model. |
| mask_use | enum | Luma | Luma, Alpha | Mask channel selection. |
| blur_mask | float | 0.05 | 0..4 | Parity only; mask is not blurred in this compact build. |
| invert_mask | bool | false | bool | Inverts the mask. |
| show_defocus_width | bool | true | bool | Host widget toggle; no pixel effect. |

## Inputs
| Name | Role | Required | Description |
| --- | --- | --- | --- |
| source | source | implicit | Premultiplied RGBA8 layer to process. |
| mask | matte | no | Optional mask image (`--effect-input mask=<image>`): white = result, black = source. |

## Presets
| Preset | Description |
| --- | --- |
| default_circle | Default circular defocus with a 9-tap iris kernel. |
| hex_iris | Six-sided hexagonal iris with rounded corners and rotation. |
| star_iris | Star-pinched five-sided iris with bright highlight bokeh shapes. |
| ring_bokeh | Ring-like defocus (negative Bokeh) with highlight boost and gamma 1.8. |
| gamma_highlights | Circular defocus with gamma 2.2 and highlight boost. |
| color_fringe | Warm/cool color rings around objects plus radial chroma distortion. |
| mono_fast | Monochrome octagonal defocus. |
| shape_preview | Show Shape preview for tuning Shape, Roundness and Rotate. |

## Fuel and clean-room notes (SDK 1.8.0)
- Single shader, no passes; 9 fixed taps (center + 8 boundary taps), nearest sampling, fixed 45-degree direction constants with no trig for Circle.
- Optional paths only execute when enabled: Lens Noise > 0 (noise2 per boundary tap), Gauss Blur > 0 (4 extra axial taps), Use Gamma != 1 (pow calls), Chroma Distort != 0 (radial coordinate warp), mask connected (mask reads); Show Shape and zero-width early paths skip the iris loop.
- Approximations versus the undocumented Sapphire implementation: 8-direction boundary sampling instead of circular/polygonal integration; polygon radius at 8 fixed directions; Gauss Blur as a blended 5-tap cross average; Soft Borders forces transparent out-of-frame taps; Blur Mask parity-only; Defocus Mono reuses the same 9-tap kernel without read savings.
