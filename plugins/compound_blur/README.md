# Compound Blur

NinoCut MainFX effect `com.themikudev.mainfx.compound_blur` (After Effects 27.0.1, Blur & Sharpen, catalog `fx-native-compound-blur`). Output is `rgba8`, same dimensions, premultiplied RGBA.

Compound Blur blurs pixels according to the luminance of a control layer (blur layer / blurring map) supplied through the required input `map`: `--effect-input map=<image>`. By default bright map values produce more blur and dark values produce less; Invert Blur reverses this. Maximum Blur caps the local blur radius. Renders without the map input are rejected by the host.

## Required input

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| map | map | yes | Control layer / blur map (--effect-input map=<image>). Rec.709 luminance of stored RGB drives the local blur amount; sampled bilinearly at layer pixel coordinates with clamped edges. Use an opaque map matching the layer dimensions. |

## Formula (explicit NinoCut definition)

For each pixel `(x, y)`:

1. Sample the control map bilinearly (clamped) and compute Rec.709 luminance of its stored (premultiplied) RGB: `L = clamp(0.2126*R + 0.7152*G + 0.0722*B, 0, 1)`. Map alpha is ignored.
2. If **Invert Blur** is on, use `L' = 1 - L`; otherwise `L' = L`.
3. Local blur radius in pixels: `R = clamp(L', 0, 1) * clamp(Maximum Blur, 0, 50)` (0 at map value 0, full Maximum Blur at map value 1; reversed when inverted). Sigma is `sigma = R / 2`.
4. Two rgba32f passes apply a separable Gaussian approximation, each with exactly 9 taps: weights `w_k = exp(-0.5 * k^2)` for `k = -4..4`, normalized by the constant weight sum. The horizontal pass averages source taps at `(x + k*sigma, y)`; the vertical pass averages horizontal-pass taps at `(x, y + k*sigma)`. The local sigma is recomputed from the map at the same pixel in both passes. All taps use bilinear premultiplied sampling with clamped edges.
5. The shader clamps the result to 0..1 and writes premultiplied RGBA. Maximum Blur 0 (or a black map without Invert Blur) returns the source unchanged. Alpha is blurred with RGB.

## Stretch Map To Fit (parity control and NinoCut limitation)

After Effects stretches the control layer to the effect layer size when **Stretch Map To Fit** is selected and centers it at native size when deselected. The NinoCut DSL samples extra image inputs in their own pixel space and exposes no builtin for extra-input dimensions, so NinoCut cannot detect a size difference or center a differently sized map. Both settings therefore sample the map 1:1 at layer pixel coordinates with clamped edges; `stretch_map_to_fit` is a parity control with no pixel difference between on and off. Pre-size the control map to the layer dimensions.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| invert_blur | bool | false | bool | Reverse the luminance-to-blur mapping (light = less blur, dark = more blur). |
| maximum_blur | float | 10 | 0..50 (pixels) | Maximum local blur radius in pixels; blur sigma = local radius / 2. |
| stretch_map_to_fit | bool | true | bool | AE parity checkbox; NinoCut samples the map 1:1 for both settings (see limitation above). |

## Defaults, ranges and NinoCut choices

After Effects documents the roles of the control layer, Invert Blur, Maximum Blur and Stretch Map To Fit, but not numeric defaults, values or the internal blur algorithm. NinoCut uses: Maximum Blur default 10 px, range 0..50 px (cap); Invert Blur off by default; Stretch Map To Fit on by default. The blur is defined as a separable two-pass 9+9-tap Gaussian with sigma = local radius / 2 and normalized weights, not a specific AE kernel.

## Limits

- Maximum Blur is capped at 50 px. Each pass uses 9 taps, so per pixel there are 18 bilinear source taps plus 2 map lookups (constant cost regardless of blur radius).
- One extra rgba32f intermediate pass (blur_h) plus blur_v and the final shader = 3 of the allowed 8 passes.
- Very large Maximum Blur values (up to 50) blur across the whole small layer; clamped edges repeat border pixels.
- Because the local radius comes from the map at the output pixel, strong map gradients produce a spatially varying (not strictly energy-preserving) blur mix from the two separable passes.

## Presets

- **default**: Maximum Blur 10 px, Invert off, Stretch Map To Fit on.
- **heavy_smudge**: Maximum Blur 30 px, bright map areas blur heavily.
- **inverted_soft**: Maximum Blur 12 px with Invert Blur on (dark areas blur).
- **cap_50**: Maximum Blur 50 px, Invert off.
- **inverted_cap**: Maximum Blur 50 px with Invert Blur on, Stretch Map To Fit off.
