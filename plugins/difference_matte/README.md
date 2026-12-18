# Difference Matte

NinoCut MainFX effect `com.themikudev.mainfx.difference_matte` (After Effects 27.0.1 Keying, catalog `fx-native-difference-matte`).

Difference Matte creates transparency by comparing the source layer with a second **difference** image (for example a background-only frame) and keying out pixels that match in position and color. **Matching Tolerance** sets how closely colors must match before being keyed out; **Matching Softness** softens the edge outside the tolerance; **Blur Before Difference** slightly blurs both layers for the comparison only, without blurring the final output; **View** selects Final Output or Matte Only.

## Inputs
| Name | Role | Required | Description |
| --- | --- | --- | --- |
| difference | image | true | Background-only difference image compared 1:1 with the source. Pass with `--effect-input difference=plate.png`. |

## After Effects reference
After Effects 27.0.1 -> Keying -> Difference Matte (catalog `fx-native-difference-matte`). Adobe documents View (Final Output, Matte Only), Difference Layer (a layer in the composition, typically an imported background-only still), If Layer Sizes Differ (Center: centers a smaller difference layer and fills the rest with black; Stretch To Fit: stretches/shrinks it to the source size), Matching Tolerance (higher = more transparency), Matching Softness (softens edges / makes matched pixels more transparent without increasing the number of matching pixels), and Blur Before Difference (blurs both layers before comparison only, not the final output). Adobe does not publish numeric defaults, ranges or exact matching formulas. Best results require a stationary camera and unmoving background. The effect is documented as 8/16-bpc with multi-frame rendering, no 32-bit or GPU flag.

## NinoCut implementation and formulas
- **Difference Layer**: provided as the required image input `difference` (role image, required true). NinoCut does not have AE layers, so `--effect-input difference=<PNG>` supplies the comparison image; every render needs it.
- **If Layer Sizes Differ (limitation)**: the control is declared with AE's options `Center` (default) and `Stretch To Fit`, but NinoCut DSL v3 does not expose the pixel dimensions of extra image inputs. The difference input is therefore always sampled 1:1 at source pixel coordinates `(x, y)` with clamp wrapping (edge pixels repeat, outside coordinates do not turn black), and both options currently render identically. Use a difference image pre-sized to the source.
- **Blur Before Difference**: `sigma = blur_before_difference / 2` (range 0..20, default 0). Both source and difference are blurred by two rgba32f separable passes (horizontal then vertical) using a fuel-bounded **5-tap Gaussian** at offsets `-2*sigma, -sigma, 0, +sigma, +2*sigma` with normalized weights `[0.1353, 0.6065, 1.0, 0.6065, 0.1353]` and bilinear sampling; out-of-range taps are skipped with their weight left in the denominator. This blurs premultiplied RGBA for the comparison only; the final output RGB and alpha come from the unblurred source (only alpha is keyed).
- **Comparison**: straight source RGB = blurred source RGB / blurred source alpha (0 when alpha is 0), likewise for the difference image, clamped 0..1. Distance `d = sqrt((sr-dr)^2 + (sg-dg)^2 + (sb-db)^2) / sqrt(3)` in 0..1. Let `T = matching_tolerance / 100` and `S = matching_softness / 100`: `T <= 0` keys only exact matches (d <= 0.0001); `T >= 1` keys everything; `S <= 0` is a hard threshold (keep matte 0 when d <= T, else 1); otherwise keep matte = 0 for `d <= T` and `clamp((d - T) / (S * (1 - T)), 0, 1)` above T (linear soft-edge ramp).
- **View**: Final Output preserves straight source RGB and sets output alpha = `source_alpha * keep_matte`, re-premultiplying RGB; Matte Only outputs opaque grayscale `(keep_matte, keep_matte, keep_matte, 1)` (white = opaque, black = transparent).
- **NinoCut defaults** (Adobe does not document them): View Final Output, If Layer Sizes Differ Center, Matching Tolerance 10, Matching Softness 10, Blur Before Difference 0. Output is RGBA8, same dimensions, 5 rgba32f passes plus shader (max 8). Fuel: the four blur passes use 5 taps per channel per axis only when blur > 0; comparison pass uses constant samples.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| view | enum | "Final Output" | Final Output, Matte Only | Final Output renders the keyed result; Matte Only shows the matte as opaque black-and-white (white = opaque, black = transparent). |
| if_layer_sizes_differ | enum | "Center" | Center, Stretch To Fit | AE compatibility control (Center / Stretch To Fit). Limitation: NinoCut DSL v3 does not expose extra-input dimensions, so the difference input is always sampled 1:1 at source pixel coordinates (clamped); both options currently behave identically. |
| matching_tolerance | float | 10 | 0..100 (percent) | Normalized RGB distance (0..100%) below which source and difference pixels match and are keyed out. 0 keys only exact matches; 100 keys everything. |
| matching_softness | float | 10 | 0..100 (percent) | Softens the edge outside Matching Tolerance with a linear ramp of width softness/100 * (1 - tolerance). |
| blur_before_difference | float | 0 | 0..20 (pixels (Gaussian sigma = value/2)) | Blurs both source and difference layers before comparison only, using fuel-bounded 5-tap separable Gaussian passes; the final output image is not blurred. |

## Presets

| Preset | Description |
| --- | --- |
| subtle_diff | Tight tolerance for a clean plates match (tolerance 8, softness 4). |
| noisy_plate | Blur both layers before comparison to suppress sensor noise (tolerance 15, softness 10, blur 4). |
| strong_key | Wider tolerance with light pre-blur (tolerance 25, softness 15, blur 2). |
| matte_only | Inspect the difference matte as opaque black-and-white. |
| stretch_fit | Selects the Stretch To Fit size option (see limitation: sampled 1:1 in NinoCut). |

## Build

```pwsh
& 'D:/fx/ninocut-sdk-v1.5.1/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/difference_matte' --check --json
& 'D:/fx/ninocut-sdk-v1.5.1/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/difference_matte' --json
```

License MIT. Original NinoCut DSL v3 implementation.
