# BCC+ Black and White

NinoCut MainFX effect `com.themikudev.mainfx.bcc_black_and_white` — a clean-room, single-pass remake of the documented Boris FX Continuum 2027 effect **BCC+ Black and White** (catalog `fx-bcc-bcc-color-and-tone-bcc-black-and-white`, category BCC Color and Tone), implemented only from public research notes and control descriptions. No Boris FX source code, binaries, or presets were used.

## Behavior
Converts straight (unpremultiplied) RGB to monochrome and simulates traditional black-and-white photographic filters, followed by brightness, contrast, gamma and Mix with Original. One pixel is processed at a time (no neighborhood taps).

### Research basis and clean-room choices
The public documentation documents the controls Filter (Normal, Red, Green, Blue, Yellow, Orange), Brightness, Contrast, Gamma, Mix with Original and GPU Rendering, but not the internal formulas, defaults, ranges or ordering. The following clean-room math and defaults were chosen and are exact for this plugin:
1. **Filter gains** — each filter is modeled as channel transmittance gains `(fr, fg, fb)` applied to straight RGB:
   - Normal (1, 1, 1), Red (1.00, 0.35, 0.20), Green (0.35, 1.00, 0.25), Blue (0.20, 0.30, 1.00), Yellow (1.00, 1.00, 0.25), Orange (1.00, 0.60, 0.15).
2. **Monochrome** — Rec.709-weighted sum of the filtered channels, normalized by the filter's own weight sum so a neutral gray stays at the same level:
   `mono = (0.2126*sr*fr + 0.7152*sg*fg + 0.0722*sb*fb) / (0.2126*fr + 0.7152*fg + 0.0722*fb)`.
3. **Brightness** — additive offset `bright = brightness / 200` (range -100..100 gives -0.5..+0.5).
4. **Contrast** — scale around 0.5 mid-gray with `cgain = 1 + contrast / 100` (range -100..100 gives 0..2; -100 produces flat 0.5 gray before gamma).
5. **Gamma** — applied after clamping to 0..1, exponent `2^(-gamma/100)` (range -100..100 gives exponent 2.0..0.5); black and white points are preserved.
6. **Mix with Original** — `mix(graded, source_straight, mix_with_original / 100)`; default 0 is the full filtered result and 100 is the untouched original color.
7. **Order** — filter conversion → brightness → contrast → gamma → mix with original → premultiply by alpha.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| filter | enum | "Normal" | Normal, Red, Green, Blue, Yellow, Orange | Type of black and white photographic filter applied to the image. |
| brightness | float | 0 | -100..100 | Overall brightness offset; positive values brighten, negative values darken (±0.5 normalized offset at ±100). |
| contrast | float | 0 | -100..100 | Overall contrast around 0.5 mid-gray; -100 flattens to gray, +100 doubles contrast. |
| gamma | float | 0 | -100..100 | Midtone adjustment preserving black and white points; positive lightens, negative darkens (exponent 2^(-gamma/100)). |
| mix_with_original | float | 0 | 0..100 (percent) | Blends the original color source with the filtered monochrome result; 0 = full effect, 100 = original source. |
| gpu_rendering | enum | "Default" | Default, 16 Bit Float, 32 Bit Float, Disabled | Compatibility control matching the documented BCC control. No effect on NinoCut WASM rendering, which is deterministic RGBA8. |

All defaults above are clean-room choices because the official documentation lists no defaults or ranges. `gpu_rendering` is accepted for control parity only: NinoCut executes all effects as deterministic RGBA8 WASM, so every option renders identically. Mocha/Pixel Chooser masking, Matte Assist/Refine ML, Compare Mode and Beat Reactor are host-level Continuum features and are not implemented (no image inputs; use the host's masking/compositing tools instead).

## Alpha
Input is premultiplied RGBA8. Straight RGB is recovered as `rgb / alpha` (0 when alpha is 0), processed, clamped to 0..1, and re-premultiplied by the original alpha. Alpha is never modified; transparent pixels stay transparent black.

## Performance and limits
Single shader pass, closed-form with zero texture taps and zero loops, so fuel use is negligible at any resolution (well under the 200M/frame budget, including 64x64). Output is 8-bit RGBA (rgba8), same dimensions. The effect is deterministic and not temporal. Because the formulas are clean-room approximations, results will not be pixel-identical to Boris FX Continuum; tone response and filter densities are approximations of traditional photographic filters.

## Presets
- `neutral_bw` — Normal filter, no tone changes.
- `red_filter` — Red filter, contrast +15.
- `green_filter` — Green filter, contrast -5, gamma +5.
- `blue_filter` — Blue filter, brightness +3, contrast +18.
- `yellow_filter` — Yellow filter, brightness +4, contrast +10.
- `orange_filter` — Orange filter, contrast +12, gamma -5.
- `dark_high_contrast` — Normal filter, brightness -8, contrast +35, gamma -20.
- `half_mix` — Normal filter, contrast +20, Mix with Original 50.

## Build
`Build.exe --dir plugins\bcc_black_and_white --check --json` then `Build.exe --dir plugins\bcc_black_and_white --json`.

License MIT. Original NinoCut DSL v3 shader; clean-room from public documentation.
