# BCC Unsharp Mask

Clean-room NinoCut remake of the documented **BCC Unsharp Mask** effect (Boris FX Continuum 2027, category BCC Blur). It follows the classic film-style unsharp method described in the public documentation: blur the source, subtract the blurred copy from the source, and use the difference to raise edge-detail contrast. The official page documents the control names and intent but not the internal kernel, ranges or defaults; everything numeric below is a clean-room choice of this plugin and is marked as such.

## Behavior

- A compact **3x3 binomial blur** of the premultiplied RGBA source is computed in one `rgba32f` pass (9 bilinear taps per pixel; weights from the 1D kernel `[1 2 1]/4` in each axis: center 0.25, edges 0.125, corners 0.0625). Tap step = `radius * sqrt(2)`, so the blur has Gaussian-equivalent sigma = **Radius** (variance `step^2 / 2` per axis).
- `diff = source - blurred` is evaluated per channel. A channel is sharpened only when it is enabled by **Output Channels** and `|diff| > threshold / 255`; then `out = clamp(source + (amount / 100) * diff, 0, 1)`. Disabled channels and sub-threshold channels keep the source value unchanged.
- **Reduce Flicker** optionally softens the sharpened result vertically by mixing each pixel with the rows above and below (clamped at the frame edges):
  - `1-2-1`: `(above + 2*center + below) / 4`
  - `2-3-2`: `(2*above + 3*center + 2*below) / 7`
  - `1-1-1`: `(above + center + below) / 3`
  - `Off`: no deflicker (default)
- **Mix with Original**: `out = mix(filtered, source, mix_with_original / 100)`; 0 = fully sharpened, 100 = original source.
- Alpha is unchanged unless **Output Channels** includes Alpha. Final RGB is clamped to `[0, output_alpha]` so the premultiplied RGBA output stays valid when alpha is sharpened.

## Output Channels

Allowed values (enum): `RGBA`, `RGB`, `Alpha`, `Red`, `Green`, `Blue`, `Red Green`, `Red Blue`, `Green Blue`, `Red Green Blue`, `Red Alpha`, `Green Alpha`, `Blue Alpha`, `Red Green Alpha`, `Red Blue Alpha`, `Green Blue Alpha`. Each value selects exactly the channels that are sharpened; the others pass through unchanged. Default: `RGBA`.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| radius | float | 2 | 0..50 (px) | Radius of the intermediate blur subtracted in the sharpening step. Tap step = Radius * sqrt(2), so the blur sigma equals Radius. 0 disables the blur (diff becomes 0, image unchanged). Clean-room default 2. |
| amount | float | 100 | 0..500 (%) | Sharpening strength applied to the difference: out = source + (Amount/100) * diff. 100 = unit gain. Clean-room default 100. |
| threshold | float | 0 | 0..255 | Minimum absolute per-channel difference (on the 0..255 scale) needed before a channel changes; smaller changes are skipped. Clean-room default 0. |
| output_channels | enum | "RGBA" | 16 channel subsets (see above) | Selects which of R, G, B, A are sharpened. |
| reduce_flicker | enum | "Off" | 1-2-1, 2-3-2, 1-1-1, Off | Vertical 3-row deflicker blend applied after sharpening. |
| mix_with_original | float | 0 | 0..100 (%) | 0 = fully sharpened, 100 = original source. Animatable. |

## Alpha, color and host notes

- Inputs and outputs are **premultiplied RGBA8**. The blur and sharpening operate on the premultiplied channels; bilinear taps use clamp wrapping (edge pixels repeat).
- If Alpha is sharpened, RGB is clamped to the new alpha in the final shader.
- No extra inputs are required.
- The plugin declares `"output": {"formats": ["rgba8"], "dimensions": "same"}`.

## Caps, approximations and fuel

- **Kernel approximation**: the vendor's internal blur is undocumented; this plugin uses a single 3x3 binomial blur instead of a wide multi-pass Gaussian. Effective Gaussian sigma = Radius (capped at 50 px), with bilinear taps, so large radii are smooth but limited to three taps per axis. Extreme Amount/Radius settings produce expected unsharp halos, clipped to [0, 1].
- `radius` is clamped to 0..50, `amount` to 0..500, `threshold` to 0..255, `mix_with_original` to 0..100.
- **Threshold** is compared against `|source - blurred|` per channel on the 0..255 scale (the plugin's clean-room interpretation of "value would change by less than threshold").
- **Fuel**: pass `sharpen` uses 9 bilinear taps x 4 channels (36 channel fetches) per pixel; when `radius < 0.001` or `amount < 0.0001` it early-outs to 4 nearest fetches. The final shader adds 4 pass reads, plus 8 pass reads when Reduce Flicker is not Off, plus 4 source reads for Mix with Original only when mixing is evaluated. At 960x540 and 1920x1080 this stays comfortably within the host per-pixel fuel budget.

## Defaults (clean-room choices)

radius = 2 px, amount = 100, threshold = 0, output_channels = RGBA, reduce_flicker = Off, mix_with_original = 0. The consulted official documentation does not state numeric defaults or ranges.

## Presets

- `subtle`: Radius 1.5, Amount 60, Threshold 3.
- `crisp`: Radius 1, Amount 150, Threshold 0, Output Channels RGB.
- `wide_halo`: Radius 6, Amount 90, Threshold 2.
- `alpha_only`: Output Channels Alpha, Radius 2, Amount 100, Threshold 0.
- `rgb_deflicker`: Output Channels RGB, Reduce Flicker 1-2-1, Radius 2, Amount 100.
- `soft_mix`: Radius 3, Amount 200, Threshold 1, Mix with Original 50, Reduce Flicker Off.
- `alpha_soft_111`: Output Channels Alpha, Reduce Flicker 1-1-1, Radius 1.5, Amount 120.
