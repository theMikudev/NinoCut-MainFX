# Median

NinoCut MainFX effect `com.themikudev.mainfx.median` (After Effects 27.0.1 Noise & Grain, catalog `fx-native-median`).

## After Effects reference
Median replaces each pixel with a neighboring pixel that has the median color value within a specified Radius. Low Radius values help reduce some types of noise; higher Radius values give the image a painterly appearance. A separate Median (Legacy) effect is documented for edge-preserving noise reduction.

Adobe documents only the **Radius** control (neighborhood radius in which the median color value is taken). Defaults, range, units, alpha handling and color space are not documented. The category page states 8-bpc and 16-bpc color, while the official effect list also flags 32-bit color and multi-frame rendering.

## NinoCut implementation and formulas
- **Per-channel median of straight RGB**: each output color channel (R, G, B) is the median of that channel over the neighborhood; alpha is preserved from the source pixel (not filtered). NinoCut uses per-channel medians because Adobe does not document whether its median is per-channel or vector-based.
- **Straight color**: every tap is nearest-sampled from the premultiplied RGBA source and divided by its sampled alpha to get straight RGB (0 when alpha <= 0.00001); the median straight RGB is re-premultiplied by the preserved source alpha for the RGBA8 output.
- **Radius and sampling cap** (NinoCut choices; Adobe does not document its range): integer `radius` 0..6, default 2.
  - `radius = 0`: exact identity.
  - `radius = 1`: exact 3x3 neighborhood, 9 nearest taps at offsets -1, 0, +1 (median = 5th sorted value).
  - `radius = 2`: exact 5x5 neighborhood, 25 nearest taps over -2..+2 (median = 13th sorted value).
  - `radius = 3..6`: a 5x5 grid of 25 nearest-sampled taps at offsets `{-r, -r/2, 0, +r/2, +r}` on both axes (coordinates rounded to the nearest pixel by nearest sampling). Larger radii therefore sample the neighborhood instead of visiting every pixel, bounding the work at **at most 25 taps per pixel**.
  - Out-of-frame taps are clamped to the edge pixels (wrap 0).
- **Exact median selection**: the sampled values are sorted per channel with a generated Batcher odd-even merge sorting network (16 wires / 63 comparators for the 9-tap branch, 32 wires / 191 comparators for the 25-tap branch with unused wires padded with +infinity); the middle element is selected. No approximation is used in the median itself beyond the 5x5 sampling grid for radius > 2.
- **Fuel bound**: single pass, no extra inputs, no buffers. Worst case is 25 taps x 4 channel loads (alpha + RGB) plus 3 sorting networks per pixel, constant for all radii 2..6. NinoCut caps radius at 6 so every preset stays inside the SDK 200M fuel budget at 64x64 and typical frame sizes.
- **Alpha**: preserved exactly (source alpha, premultiplied RGB output). Median (Legacy) is the variant that adds alpha filtering.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| radius | int | 2 | 0..6 (pixels) | Neighborhood radius. NinoCut cap 0..6. 0 = identity, 1 = exact 3x3 (9 taps), 2 = exact 5x5 (25 taps), 3..6 = 5x5 grid at offsets {-r,-r/2,0,r/2,r} (at most 25 taps per pixel). |

## Presets
| Preset | Description |
| --- | --- |
| radius_1 | Exact 3x3 median (9 taps): light noise reduction. |
| radius_2 | Exact 5x5 median (25 taps): default, stronger noise reduction. |
| radius_3 | Sampled 5x5 grid over radius 3: smoothing with painterly onset. |
| radius_4 | Sampled 5x5 grid over radius 4: stronger painterly look. |
| radius_6 | Sampled 5x5 grid over radius 6 (cap): maximum painterly simplification. |

## Notes and limits
- Adobe does not document defaults or range; NinoCut uses radius cap 0..6 and default 2.
- For radius > 2 the neighborhood is a 5x5 sampled grid (25 taps), not every pixel in the disk/square, to respect the NinoCut fuel budget.
- No extra inputs. Output is `rgba8`, same dimensions.

## Build

~~~pwsh
& 'D:/fx/ninocut-sdk-v1.5.1/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/median' --check --json
& 'D:/fx/ninocut-sdk-v1.5.1/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/median' --json
~~~

License MIT. Original NinoCut DSL v3 implementation.
