# CC Cross Blur

NinoCut MainFX effect `com.themikudev.mainfx.cc_cross_blur`, ported from After Effects 27.0.1 -> Blur & Sharpen -> CC Cross Blur (CycoreFX HD, catalog `fx-native-cc-cross-blur`).

## Behavior
CC Cross Blur applies independent horizontal and vertical blurs and then composites the blurred result with the source layer through **Transfer Mode**.

1. **Horizontal pass** (`blur_h`, rgba32f): if `radius_x > 0`, sigma `sx = radius_x * 0.5`; a 5-tap Gaussian kernel with weights `w(k) = exp(-0.5 * k^2)` for `k = -2..2` (normalized sum ≈ 2.5066) samples premultiplied RGBA at `x + k * sx, y` with bilinear filtering. For `radius_x = 0` the pass copies the source. Setting only Radius X therefore produces horizontal-only blur.
2. **Vertical pass** (`blur_v`, rgba32f): the same 5-tap kernel with sigma `sy = radius_y * 0.5` applied vertically to the horizontal pass result; `radius_y = 0` copies the horizontal result.
3. **Transfer composite** (final shader) combines the blurred premultiplied result `B` with the premultiplied source `S`:
   - **Blend**: output is the blurred result `B` (normal replacement; identity when both radii are 0).
   - **Add**: straight blend `min(1, Cs + Cb)`
   - **Screen**: `Cs + Cb - Cs * Cb`
   - **Multiply**: `Cs * Cb`
   - **Lighten**: `max(Cs, Cb)`
   - **Darken**: `min(Cs, Cb)`

   where `Cs = S_rgb / S_a` and `Cb = B_rgb / B_a` are clamped straight colors. The blended straight color is multiplied by the blurred alpha `B_a`, so output alpha equals the blurred alpha and the result stays premultiplied.

### Repeat Edge Pixels
- **On (default)**: taps outside the frame clamp to the nearest edge pixel (Repeat Edge Pixels checked).
- **Off**: out-of-range taps contribute zero premultiplied RGBA, while their Gaussian weights remain in the normalizer `sum w(k)`, so alpha and color fade/darken toward borders. NinoCut output dimensions are fixed, so the layer canvas cannot physically expand as in After Effects; the documented "blur outside the border" appears as fading at the frame edge.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| radius_x | float | 10 | 0..100 (pixels) | Amount of horizontal blurring (Gaussian sigma = radius_x / 2, sampled with a 5-tap kernel). 0 disables the horizontal pass. |
| radius_y | float | 10 | 0..100 (pixels) | Amount of vertical blurring (Gaussian sigma = radius_y / 2, sampled with a 5-tap kernel). 0 disables the vertical pass. |
| transfer_mode | enum | "Blend" | Blend, Add, Screen, Multiply, Lighten, Darken | How the blurred result is composited with the source layer: Blend replaces the layer with the blurred result; Add, Screen, Multiply, Lighten and Darken blend straight source and blurred colors per channel. |
| repeat_edge_pixels | bool | true | bool | On: out-of-range blur taps clamp to edge pixels. Off: outside taps contribute zero premultiplied RGBA (the normalizer still includes their weights), so borders fade outward. |

## Notes, defaults and limits
- Adobe/Cycore documents the controls but not numeric defaults, ranges, kernel or alpha behavior. NinoCut defaults are Radius X = 10, Radius Y = 10, Transfer Mode = Blend, Repeat Edge Pixels = on; radius range 0..100 px per axis.
- Blur sigma is `radius / 2` and uses a 5-tap separable Gaussian approximation (bilinear taps at `k * sigma`), matching the suite's Gaussian Blur fuel-bounded approximation. Large radii are smooth but approximate a Gaussian with five bilinear taps.
- RGBA channels are blurred together in premultiplied form, preserving alpha-weighted color in transparent regions.
- For non-Blend modes, blending straight colors and multiplying by blurred alpha is a documented NinoCut alpha-handling choice because AE does not document alpha behavior for this effect.
- Two rgba32f passes + one shader stay within the 8-pass limit and 200M fuel budget per frame at test resolution; cost scales linearly with pixel count and is independent of radius (always 5 taps per axis per channel).

## Presets
| Preset | Description |
| --- | --- |
| soft_blur | Radius 8/8, Blend, repeat edges on. |
| horizontal_motion | Radius X 32, Radius Y 0, Blend. |
| vertical_soften | Radius X 0, Radius Y 24, Blend. |
| dream_screen | Radius 20/20, Screen. |
| soft_multiply | Radius 12/12, Multiply. |
| add_bloom | Radius 16/16, Add. |
| edge_fade_darken | Radius 14/14, Darken, Repeat Edge Pixels off. |

## Build
`Build.exe --dir plugins\cc_cross_blur --check --json` ; `Build.exe --dir plugins\cc_cross_blur --json`.

License MIT. Original NinoCut DSL v3 implementation.
