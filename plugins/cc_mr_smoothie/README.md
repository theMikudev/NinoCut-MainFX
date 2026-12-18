# CC Mr. Smoothie

NinoCut MainFX effect `com.themikudev.mainfx.cc_mr_smoothie` (After Effects 27.0.1 Stylize, Cycore CC Mr. Smoothie, catalog `fx-native-cc-mr-smoothie`).

CC Mr. Smoothie transforms the source layer into flowing color patterns: a gradient sampled between two reference points (Sample A and Sample B) on the source layer is mapped onto the pattern described by a selected channel of the flow-layer input (`--effect-input layer=<image>`). Property picks the flow channel, Smoothness blurs it, Phase rotates the gradient and Color Loop selects AB, BA, ABA or BAB. Output is `rgba8`, same dimensions, premultiplied RGBA.

## Input

- `layer` (role `map`, required): the Flow Layer, supplied with `--effect-input layer=<image>`. It is sampled bilinearly in its own pixel coordinate space at the layer pixel position (clamped to its edges), so author it at the layer dimensions. Adobe documents the default Flow Layer as "the current layer": NinoCut cannot reference the source layer in a pop-up, so pass the source image itself as `layer` to reproduce that setup.

## Formula (explicit NinoCut definition)

Adobe documents Flow Layer, Property (default Luminance), Smoothness, Sample A/B, Phase (degrees) and Color Loop (AB, BA, ABA, BAB) qualitatively, but not numeric defaults or the mapping algorithm. NinoCut uses this three-pass model (pixel centers at integer coordinates, y down):

**Pass 1 (`flow_h`, rgba32f) - flow channel extraction and horizontal blur:**

- Property channel of the `layer` input at clamped `(px, py)`: Red/Green/Blue/Alpha = that stored channel; Luminance = `0.2126 R + 0.7152 G + 0.0722 B`; Lightness = `(max(R,G,B) + min(R,G,B)) / 2`; Hue = HSV hue / 360 (0 when achromatic); Saturation = HSV saturation (0 when max = 0), all on the stored RGB channels.
- Horizontal 5-tap Gaussian with `S = clamp(Smoothness, 0, 100)` pixels: offsets `u * S` for `u in {-1, -0.5, 0, 0.5, 1}` with weights `exp(-2 u^2)` (sum 2.4837), normalized, sampled bilinearly with clamped coordinates.

**Pass 2 (`flow_v`, rgba32f) - vertical blur:** the same 5-tap normalized kernel applied vertically to `flow_h`, giving the smoothed flow value `f in [0, 1]`.

**Pass 3 (final shader) - gradient sampling and loop lookup:**

- **Sample points:** `A = clamp(Sample A, 0, 1)`, `B = clamp(Sample B, 0, 1)` in normalized layer coordinates; pixel positions are `A.x * (W - 1)`, `A.y * (H - 1)` (same for B), so 0..1 spans the full layer extent and [0.5, 0.5] is the center. The source is sampled bilinearly (clamped edges) at both points; the straight endpoint colors `CA`, `CB` are the sampled premultiplied RGB divided by the sampled alpha (0 when sampled alpha <= 0.001).
- **Phase:** `s = mod(f + clamp(Phase, -360, 360) / 360, 1)` (floor modulo, always in [0, 1)). Increasing Phase rotates the gradient forward; the start and end of the loop take values offset from the originally sampled endpoints. Phase 0 leaves the lookup unshifted.
- **Color Loop** (mix weight `t` from A to B):
  - **AB:** `t = s` (A at 0, B just below 1, wraps back to A: sawtooth).
  - **BA:** `t = 1 - s` (B to A sawtooth).
  - **ABA:** `t = 1 - |2s - 1|` (A at 0, B at 0.5, A at 1: smooth ping-pong).
  - **BAB:** `t = |2s - 1|` (B at 0, A at 0.5, B at 1).
- **Color:** `rgb = mix(CA, CB, t)`. The current source RGB is not otherwise used; the gradient fully replaces the layer color inside the layer alpha.
- **Composite:** `outA = sourceA` at the current pixel; `outRGB = clamp(rgb, 0, 1) * outA` (premultiplied), so layer transparency and shape are preserved.

## Defaults and NinoCut choices

Adobe documents Luminance as the default Property and lists Phase, Color Loop and Sample A/B qualitatively without numeric defaults. NinoCut defaults: Property Luminance, Smoothness 10 px, Sample A [0.25, 0.5], Sample B [0.75, 0.5], Phase 0 degrees, Color Loop ABA (smooth ping-pong). Ranges: Smoothness 0..100 px, Sample A/B normalized (0..1 = layer extent; values outside are clamped), Phase -360..360 degrees.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| property | enum | "Luminance" | Red, Green, Blue, Alpha, Luminance, Lightness, Hue, Saturation | Channel of the Flow input that drives the gradient pattern. Red/Green/Blue/Alpha read that stored channel; Luminance = 0.2126 R + 0.7152 G + 0.0722 B; Lightness = (max(R,G,B) + min(R,G,B)) / 2; Hue = HSV hue / 360; Saturation = HSV saturation. |
| softness | float | 10 | 0..100 (pixels) | Softness or blurring of the Flow layer in pixels (separable 5-tap Gaussian spanning +/- Smoothness). Higher values remove small details and make the color patterns smoother; 0 keeps sharp flow bands. |
| sample_a | vec2 | [0.25,0.5] | normalized vec2 (0..1 = layer) | Position of reference point A on the source layer in normalized coordinates (0..1 = layer extents, [0.5, 0.5] = center). The source color at A becomes gradient endpoint A. |
| sample_b | vec2 | [0.75,0.5] | normalized vec2 (0..1 = layer) | Position of reference point B on the source layer in normalized coordinates (0..1 = layer extents). The source color at B becomes gradient endpoint B; the gradient runs between the two sampled colors according to Color Loop and Phase. |
| phase | float | 0 | -360..360 (degrees) | Gradient phase in degrees; rotates the gradient lookup by Phase / 360 of a full loop (s = fract(flow + Phase/360)), so starting and ending colors are offset from the sampled A/B endpoints. |
| color_loop | enum | "ABA" | AB, BA, ABA, BAB | Direction of the gradient across the flow value: AB (A to B sawtooth), BA (B to A sawtooth), ABA (A to B back to A triangle) or BAB (B to A back to B triangle). |

## Presets

- **default**: Luminance flow with 10 px smoothness, horizontal samples A [0.25, 0.5] / B [0.75, 0.5], Phase 0 and ABA loop.
- **linear_ab**: One-way AB sawtooth gradient across the flow with 12 px smoothness.
- **reverse_ba**: Reversed BA gradient direction.
- **bouncy_bab**: BAB triangle loop starting and ending on color B with 8 px smoothness.
- **phase_90**: ABA gradient rotated by +90 degrees.
- **smooth_flow**: Very smooth 28 px flow with +45 degree phase.
- **sharp_bands**: Unblurred 0 px smoothness with AB loop for hard color bands.
- **hue_flow**: Uses the Hue channel of the Flow input with 6 px smoothness and 30 degree phase.
- **saturation_flow**: Uses the Saturation channel of the Flow input with BA loop and 14 px smoothness.
- **red_channel**: Uses the Red channel of the Flow input with sharp 4 px smoothness, AB loop and 180 degree phase.

## Limits and edge cases

- **Flow layer alignment:** the `layer` input is sampled in layer pixel coordinates; NinoCut cannot read input dimensions, so supply a flow image matching the layer size.
- **Fixed 5-tap blur:** Smoothness sets the tap spacing (radius = Smoothness px); large values are sparsely sampled and may faintly band very fine flow detail.
- **Sawtooth loops:** AB and BA wrap discontinuously at `s = 1 -> 0` (B to A or A to B); use ABA/BAB for seamless loops.
- **Hue/Saturation properties:** both are computed per tap on the stored RGB of the flow layer; achromatic pixels give Hue 0. A Hue flow map wraps 1 -> 0 at red, which can create a seam with Luminance-like loops.
- **Alpha:** output alpha is the current pixel's source alpha, not the sampled A/B alphas; gradient colors are unpremultiplied at the sample points before mixing.
- **Fuel:** 2 blur passes (5 taps each, 1 bilinear input sample per tap for single channels, 3 for Luminance/Lightness/Hue/Saturation) and the final shader (1 pass tap + bilinear source samples at A and B). Fixed bounded cost, no image-sized loops.
