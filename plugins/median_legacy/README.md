# Median (Legacy)

NinoCut MainFX effect `com.themikudev.mainfx.median_legacy` (After Effects 27.0.1 Noise & Grain, catalog `fx-native-median-legacy`).

## After Effects reference
Median (Legacy) reduces noise or grain by blurring an image while preserving edges, and is described as especially effective for removing salt-and-pepper noise. It is the legacy counterpart to Median and adds an option to operate on the alpha channel. Adobe lists it under Noise & Grain and flags it for 8/16-bpc and multi-frame rendering (not GPU or 32-bit).

Adobe documents: **Radius** (higher values sample a larger area for the median, giving stronger smoothing and more noise reduction) and **Operate on Alpha Channel** (on/off; applies the filter to transparency instead of, or in addition to, RGB). Defaults, ranges, units and formulas are not documented.

## NinoCut implementation and formulas
- **Shared fuel-bounded median sampler** with `com.themikudev.mainfx.median`: per-channel median of straight RGB over at most 25 nearest-sampled taps per pixel, computed exactly with generated Batcher odd-even merge sorting networks (16 wires / 63 comparators for 9 taps, 32 wires / 191 comparators with +infinity padding for 25 taps).
- **Radius and sampling cap** (NinoCut choices): integer `radius` 0..6, default 1. `radius 0` = identity; `radius 1` = exact 3x3 (9 taps); `radius 2` = exact 5x5 (25 taps); `radius 3..6` = 5x5 grid at offsets `{-r, -r/2, 0, +r/2, +r}` on both axes with nearest sampling. Out-of-frame taps clamp to edge pixels.
- **Operate on Alpha Channel off (default)**: straight RGB is median-filtered per channel and alpha is preserved from the source pixel; result is re-premultiplied (identical to Median's RGB/alpha behavior).
- **Operate on Alpha Channel on**: both straight RGB and alpha are median-filtered over the same taps; the output alpha is the alpha median and RGB is the straight RGB median re-premultiplied by that filtered alpha. Every tap's straight RGB is computed as premultiplied tap / tap alpha (0 at alpha 0), so fully transparent neighbors contribute black rather than premultiplied-zero ambiguity.
- **Legacy differences documented here**: compared with Median, this plugin adds the documented `operate_on_alpha_channel` toggle (premultiplied-correct alpha filtering) and uses NinoCut default radius 1 instead of 2. Adobe does not enumerate further Legacy parameter differences in the consulted sources, so the remaining controls are shared.
- **Fuel bound**: single pass, no extra inputs, no buffers; at most 25 taps x 4 channel loads per pixel and 3-4 sorting networks, constant for radii 2..6 so every preset fits the SDK 200M fuel budget at 64x64.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| radius | int | 1 | 0..6 (pixels) | Neighborhood radius. NinoCut cap 0..6. 0 = identity, 1 = exact 3x3 (9 taps), 2 = exact 5x5 (25 taps), 3..6 = 5x5 grid at offsets {-r,-r/2,0,r/2,r} (at most 25 taps per pixel). |
| operate_on_alpha_channel | bool | false | bool | When on, alpha is also filtered with the same neighborhood median and the straight RGB median is premultiplied by the filtered alpha; when off alpha is preserved. |

## Presets
| Preset | Description |
| --- | --- |
| legacy_1 | Default legacy median: radius 1 exact 3x3, RGB only (alpha preserved). |
| legacy_2 | Radius 2 exact 5x5, RGB only. |
| legacy_4 | Radius 4 sampled 5x5 grid, RGB only. |
| legacy_6 | Radius 6 cap sampled 5x5 grid, RGB only. |
| alpha_1 | Radius 1 exact 3x3 with Operate on Alpha Channel on. |
| alpha_3 | Radius 3 sampled 5x5 grid with Operate on Alpha Channel on. |

## Notes and limits
- Adobe does not document Radius defaults/ranges or internal median formulas; NinoCut caps radius at 6 and defaults to radius 1.
- For radius > 2 the neighborhood is a 5x5 sampled grid (at most 25 taps), not every pixel in the radius.
- No extra inputs. Output is `rgba8`, same dimensions. Alpha is preserved unless Operate on Alpha Channel is enabled.

## Build

~~~pwsh
& 'D:/fx/ninocut-sdk-v1.5.1/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/median_legacy' --check --json
& 'D:/fx/ninocut-sdk-v1.5.1/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/median_legacy' --json
~~~

License MIT. Original NinoCut DSL v3 implementation.
