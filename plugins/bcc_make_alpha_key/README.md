# BCC Make Alpha Key

NinoCut MainFX effect `com.themikudev.mainfx.bcc_make_alpha_key` (catalog `fx-bcc-bcc-make-alpha-key`). Clean-room remake of the documented **Boris FX Continuum 2027 -> BCC Key and Blend -> BCC Make Alpha Key** filter, implemented only from public research notes (`research/docs/bcc/bcc-make-alpha-key.md`, `research/parts/third_continuum.md`). No vendor source code, binaries, or presets were used.

## Function (documented)

BCC Make Alpha Key creates a new alpha channel from one of the image's existing channels and then applies levels and gamma correction to that new alpha. Documented controls: Alpha Source Layer, Alpha From Channel (Luminance, Red, Green, Blue, Alpha, Full On, Full Off, Luma/Red/Green/Blue Inverse, Luma/Red/Green/Blue Folded), Output (Composite, Composite Inv Alpha, Show Matte, Show Invert Matte, Mask Transparent Pixels), Input Black/White, Gamma, Output Black/White, Post Blur, Alpha Offset (-255..255) and Choke.

## Clean-room model (explicit NinoCut definition)

The vendor page documents controls qualitatively and publishes no formulas, default values, slider ranges (other than Alpha Offset's -255..255 transition description), or kernel details. This plugin uses the deterministic model below.

### Pipeline

1. **Layer choice.** `alpha_source_layer = None` reads the source layer. `Alpha Source Layer` reads the optional `alpha_source` image input at native coordinates (nearest 1:1); if that input was not supplied, the plugin falls back to the source layer. RGB channels are straight color recovered by dividing premultiplied RGB by the layer alpha (0 when alpha = 0); the Alpha channel uses that layer's alpha.
2. **Alpha From Channel** `x`:
   - Luminance `L = 0.2126 R + 0.7152 G + 0.0722 B` (Rec.709); Red/Green/Blue/Alpha = straight R, G, B, A.
   - Full On = 1, Full Off = 0.
   - Inverse variants = `1 - value` for L, R, G, B.
   - Folded variants = `fold(value) = 1 - |2*value - 1|` (triangle: 0 at 0 and 1, peaking at 1 for 0.5). This is a clean-room definition of the undocumented "Folded" modes.
3. **Input levels + gamma.** `IB = input_black`, `IW = input_white` (clamped 0..1). If `IW > IB`: `t = clamp((x - IB)/(IW - IB), 0, 1)`; else hard threshold `t = (x >= IW) ? 1 : 0`. Gamma `G = clamp(gamma, 1, 400)` percent: `t = pow(t, 100/G)` (above 100 lightens, below darkens).
4. **Output levels.** `m = OB + (OW - OB) * t` with `OB = output_black`, `OW = output_white` in 0..1.
5. **Alpha Offset.** `m = clamp(m + clamp(alpha_offset, -255, 255) / 255, 0, 1)`. Per the docs, -255 keys the whole image out and +255 makes it fully opaque.
6. **Choke.** Bounded separable cross morphology on the matte, radius `r = |choke|` px clamped to -100..100. When `r < 0.5` it is an exact pass-through. Step `st = max(1, r/5)`, tap count `nt = ceil(r/st)` (at most 11 taps per axis). Positive choke expands opaque areas (dilate = max over neighboring matte); negative choke contracts them (erode = min). Horizontal then vertical. Unlike Simple Choker (where positive chokes shrink), the Make Alpha Key docs specify positive expands and negative contracts; the shader follows that.
7. **Post Blur.** Separable 5-tap variance-matched Gaussian on the matte with sigma `clamp(post_blur, 0, 50)` px. Taps `k = -2..2`, offsets `k * 1.040138 * sigma`, weights `0.0544887, 0.2442013, 0.4026199, 0.2442013, 0.0544887` (sum 1, variance = sigma²). When `post_blur <= 0.001` the passes are an exact pass-through and skip the loop contributions.
8. **Output views.**
   - **Composite** (default): new alpha = matte; straight source RGB re-premultiplied: `outRGB = S * matte`, `outA = matte` (the new matte replaces source alpha).
   - **Composite Inv Alpha**: `outA = 1 - matte`, `outRGB = S * outA`.
   - **Show Matte**: `r = g = b = matte`, `a = 1`.
   - **Show Invert Matte**: `r = g = b = 1 - matte`, `a = 1`.
   - **Mask Transparent Pixels**: opaque display of the straight source with a red mask weighted by transparency: `outRGB = mix(S, (1,0,0), 1 - matte)`, `a = 1`. Fully transparent pixels become pure red; fully opaque pixels show source unchanged; partial matte blends toward red.
   - All channels clamp 0..1; output RGBA8, same dimensions.

### Clean-room choices and omissions

- Numeric defaults and ranges are NinoCut choices: input_black 0, input_white 1, gamma 100% (1..400), output_black 0, output_white 1, alpha_offset 0 (-255..255), choke 0 (-100..100 px), post_blur 0 (0..50 px), channel Luminance, output Composite, source layer None.
- Alpha Source Layer is represented as an enum (`None` / `Alpha Source Layer`) plus an optional `alpha_source` image input. Selecting `Alpha Source Layer` without supplying the input falls back to the source.
- Folded = `1 - |2x-1|`; inverses are `1-x`; Luminance is Rec.709.
- Mocha/Pixel Chooser, Compare Mode and other host-level Continuum features are not implemented. Choke is a compact cross morphology rather than a full circular distance transform; Post Blur is a fixed 5-tap Gaussian (no Blur Quality control is documented for this filter). Not pixel-identical to Boris FX Continuum.

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| alpha_source | image | no | Alternate layer supplying RGB/Alpha when `alpha_source_layer = Alpha Source Layer`. RGBA8 premultiplied, sampled nearest 1:1 at (x, y), straight RGB recovered by its alpha. Falls back to the source layer if omitted. |

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| alpha_source_layer | enum | "None" | None, Alpha Source Layer | Layer supplying the channels for the new matte. |
| alpha_from_channel | enum | "Luminance" | Luminance, Red, Green, Blue, Alpha, Full On, Full Off, Luma Inverse, Red Inverse, Green Inverse, Blue Inverse, Luma Folded, Red Folded, Green Folded, Blue Folded | Signal used to build the matte. |
| output | enum | "Composite" | Composite, Composite Inv Alpha, Show Matte, Show Invert Matte, Mask Transparent Pixels | Output rendering mode. |
| input_black | float | 0 | 0..1 | Input black point. |
| input_white | float | 1 | 0..1 | Input white point. |
| gamma | float | 100 | 1..400% | Gamma; `pow(t, 100/gamma)`. |
| output_black | float | 0 | 0..1 | Minimum matte opacity. |
| output_white | float | 1 | 0..1 | Maximum matte opacity. |
| post_blur | float | 0 | 0..50 px | 5-tap separable Gaussian matte soften. |
| alpha_offset | float | 0 | -255..255 (1/255 units) | Additive matte shift; -255 keys out, +255 opaque. |
| choke | float | 0 | -100..100 px | Positive expands, negative contracts the opaque matte via bounded cross morphology. |

## Presets

| Preset | Description |
| --- | --- |
| `luma_key` | Luminance key with 5-95% input levels, composite output. |
| `luma_inverse_key` | Inverted luminance key for dark-on-light subjects. |
| `red_screen_key` | Red-channel matte, 0.2-0.9 input levels. |
| `blue_key` | Blue-channel matte, 0.1-0.9 input levels. |
| `luma_folded` | Midtone band key using Luma Folded, gamma 90. |
| `soft_luma` | Luminance key 0.2-0.8 with 3 px Post Blur. |
| `show_matte` | Opaque grayscale luminance matte. |
| `show_invert_matte` | Opaque grayscale inverted luminance matte. |
| `mask_transparent` | Source with red mask over transparent pixels. |
| `expand_soft_red` | Red-channel key expanded 3 px and softened 2 px. |
| `alpha_offset_fade` | Source alpha matte lifted +64/255 with -2 px contraction. |

## Performance and fuel

Five linear passes (`mak_base`, `mak_choke_h`, `mak_choke_v`, `mak_blur_h`, `mak_blur_v`) plus the final shader. Choke performs at most 11 bilinear alpha taps per axis pass (22/pixel) and early-outs to zero extra taps when `|choke| < 0.5`; Post Blur performs at most 5 bilinear taps per axis pass (10/pixel) and early-outs when `post_blur <= 0.001`; with defaults both are pass-throughs. Base extraction is closed-form and samples one RGBA pixel (plus one optional alpha_source RGBA pixel). Worst case is about 32 alpha-only taps/pixel, well within the host fuel formula `min(2,000,000,000, 200,000,000 + 1024 * width * height)`. Output is RGBA8 at source dimensions, deterministic and non-temporal.

## Build

`Build.exe --dir plugins\bcc_make_alpha_key --check --json` then `Build.exe --dir plugins\bcc_make_alpha_key --out <wave6>\bcc_make_alpha_key\plugin.wasm --no-package --json`.

License MIT. Original NinoCut DSL v3 shader; clean-room from public documentation. Results are an approximation and not pixel-identical to Boris FX Continuum.
