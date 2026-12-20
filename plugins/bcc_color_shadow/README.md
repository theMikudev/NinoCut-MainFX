# BCC Color Shadow

NinoCut MainFX effect `com.themikudev.mainfx.bcc_color_shadow` - a clean-room, single-pass remake of the documented Boris FX Continuum 2027 effect **BCC+ Color Shadow** (BCC Art Looks), implemented only from public research notes and published control descriptions. No Boris FX source code, binaries or presets were used.

## Behavior

The documented purpose of BCC Color Shadow is to create a high-contrast image with a custom gradient laid over it.

### Clean-room model

1. **Input**: premultiplied RGBA is un-premultiplied to straight RGB; output is re-premultiplied by source alpha, which is preserved.
2. **Gradient quad**: normalized frame coordinates `(x+0.5)/width, (y+0.5)/height`. When the four corners Upper-Left, Upper-Right, Lower-Right, Lower-Left differ from the default unit square, the pixel is mapped into the quad by inverse bilinear mapping (3 Newton iterations from (0.5, 0.5); default corners early-out to identity).
3. **Size / Angle**: quad coordinates are rotated around (0.5, 0.5) by Angle and divided by Size.
4. **Type** maps (u, v) to t in 0..1: Top-to-bottom = v, Bottom-to-top = 1-v, Left-to-right = u, Right-to-left = 1-u, Horizontal Strip = |2v-1| (ping-pong along Y), Vertical Strip = |2u-1| (ping-pong along X). Gradient color = mix(Color 1, Color 2, clamp(t, 0, 1)).
5. **High-contrast silhouette**: Rec.709 luma of straight source RGB; `cut = 1 - threshold/100`; `m = smoothstep(cut - 0.06, cut + 0.06, luma)`. Threshold 0 keeps no detail (pure gradient), threshold 100 keeps all detail (m = 1).
6. **Compositing**: Invert off = gradient in the background, Background Color in the foreground: `out = mix(gradient, background_color, m)`. Invert on = Background Color background, gradient in the foreground: `out = mix(background_color, gradient, m)`.
7. **View**: `Grad` outputs the gradient alone (ignoring silhouette and Background Color).
8. **Mix with Original** `k = mix_with_original/100`: premultiplied output = `mix(result * alpha, source_premul, k)`, alpha = source alpha.

All numeric curves (detail softness 0.06, strip ping-pong interpretation, defaults for gradient colors, threshold direction, Newton quad solver) are clean-room approximations. GPU Rendering, Mocha/PixelChooser and Compare Mode are shared Continuum controls and are not implemented.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| view | enum | "Output" | Output, Grad | Composite output or gradient-only preview. |
| threshold | float | 50 | 0..100 % | Amount of image detail kept (cut = 1 - threshold/100). |
| invert | bool | false | - | Swap gradient and Background Color between background and foreground. |
| background_color | color | "#0b0b12" | - | Non-gradient silhouette color. |
| color_1 / color_2 | color | "#ff4f3a" / "#2a1c7a" | - | Gradient endpoints at t = 0 / t = 1. |
| type | enum | "Top-to-bottom" | Top-to-bottom, Bottom-to-top, Left-to-right, Right-to-left, Horizontal Strip, Vertical Strip | Gradient direction. |
| size | float | 1 | 0.1..4 | Zoom around frame centre. |
| angle | float | 0 | -180..180 deg | Rotation around frame centre. |
| upper_left / upper_right / lower_right / lower_left | vec2 | (0,0) / (1,0) / (1,1) / (0,1) | - | Gradient quad corners in normalized frame coordinates. |
| mix_with_original | float | 0 | 0..100 % | 0 = result, 100 = source. |

## Presets

| Preset | Description | Key settings |
| --- | --- | --- |
| sunset_shadow | Default coral-to-indigo top-to-bottom gradient behind dark silhouette detail. | threshold 50 |
| inverted_neon | Neon teal-to-violet gradient in the foreground over near-black. | invert true, threshold 45, bg #05050a, #00f5d4 -> #9b5de5 |
| left_right_duotone | Warm yellow to hot pink horizontal duotone. | Left-to-right, #ffd166 -> #ef476f, threshold 60 |
| horizontal_band | Mirrored horizontal strip gradient with slight rotation. | Horizontal Strip, size 0.8, angle 15, #f8f9fa -> #ff006e |
| angled_quad | Rotated, zoomed gradient through skewed quad corners. | Bottom-to-top, angle 30, size 1.4, skewed corners, threshold 65 |
| gradient_preview | Gradient only, no image detail. | view Grad, Left-to-right, #ffbe0b -> #3a86ff |
| ink_poster | High-detail magenta strip poster. | invert true, threshold 82, Vertical Strip, size 1.2 |

## Fuel budget and verified limits

The SDK 1.8.0 per-call budget is `min(2,000,000,000, 200,000,000 + width*height*1024)`. The shader is closed-form per pixel with zero texture taps, zero loops (except 3 fixed Newton iterations only when quad corners are non-default), no buffers and no extra inputs. Build validation with SDK 1.8.0 `Build.exe --check` and build pass; render validation is performed by the suite harness.
