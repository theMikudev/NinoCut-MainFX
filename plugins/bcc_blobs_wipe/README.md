# BCC Blobs Wipe

NinoCut MainFX effect `com.themikudev.mainfx.bcc_blobs_wipe` - a clean-room, single-pass remake of the documented Boris FX Continuum 2027 effect **BCC Blobs Wipe** (BCC Transitions). It was implemented only from public research notes and published control descriptions. No Boris FX source code, binaries or presets were used. Boris FX and Continuum are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.

## Behavior

BCC Blobs Wipe is documented as moving between two layers by animating an evolving random blobby pattern of transparency; transparent regions grow to reveal the underlying layer. Documented controls include Flow Rate, Flow Direction, Morph Rate, Gradient On/Amount/Angle, noise texture controls, borders, mix and ease.

### Clean-room model

1. **Inputs / output**: source is the outgoing clip (initial premultiplied RGBA); required input `to` is the revealed incoming clip. Output is premultiplied RGBA8 at source dimensions.
2. **Early-outs**: completion 0 returns source unchanged; completion 100 returns `to` unchanged. Border and mix are bypassed at both endpoints.
3. **Blob field**: normalized aspect-correct coordinates `(x/width*4, y/width*4)` are rotated and drifted by the time-driven Morph Rate and Flow Rate/Flow Direction, then sampled with four-octave `fbm2` using Noise Seed plus morph phase. Coordinates are rotated around the pattern center to avoid drift out of frame; Flow Direction picks Right/Left/Up/Down drift.
4. **Fine grain**: when Noise Intensity > 0, a second `noise2` call at ~7.3x frequency adds `(grain - 0.5) * 0.5 * intensity` to the field, clamped to 0..1. Noise Morph Rate evolves its seed over time.
5. **Reveal threshold**: `thr = 1 - completion`. Pixels with `field >= thr` reveal `to`. Noise Softness sets half-width `sw = softness/100 * 0.25`; the mask is `smoothstep(thr - sw, thr + sw, field)`, or a hard step at 0. As completion rises, blobby transparent holes nucleate and merge.
6. **Gradient On**: a linear gradient along Gradient Angle shifts the threshold by `-amount * (g01 - 0.5)` (amount 0..1, g01 0..1 across the projected frame), so the reveal advances earlier on the high end of the ramp and later on the low end.
7. **Contour border**: when Borders On, thickness > 0 and opacity > 0, the border follows the field contour around `thr`. Its half-width is the reveal softness plus a field-space thickness `thickness/100 * 0.25`; Border Softness feathers that band. The color is composited source-over in premultiplied space.
8. **Mix with Original**: lowers the effective reveal and border weights by `(1 - mix/100)` without extra source fetches. It is not applied at exact completion 0/100.

### Clean-room approximations and omitted controls

- The official control list gives names and purposes, not formulas, ranges, defaults or the noise generator. The 4-octave fbm2 field, threshold sweep, gradient bias, fine-grain addition and contour band are original clean-room approximations; numerical defaults are chosen by MainFX.
- Border Thickness/Softness and thick/soft edge widths are expressed in normalized noise-field units rather than screen pixels; no field-gradient resampling is performed, keeping fuel low.
- The research notes do not enumerate Flow Direction menu entries; Right/Left/Up/Down are provided. Fine noise uses a deterministic evolving value noise. Composition controls such as Zoom, View Matte, Replace/Screen/Diff Alpha, border layers, influence layers, blend modes and animation ease curves are not implemented; shared Continuum host framework controls are omitted.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| `completion` | float | 0 | 0..100 percent | Transition progress from 0 (source only) to 100 (to only); animate to grow the blobby transparent regions. |
| `seed` | int | 1 | 0..9999 seed | Seed for the fractal noise and fine-grain textures. |
| `flow_rate` | float | 1 | 0..10 x | Speed at which the fractal pattern drifts in Flow Direction over time. |
| `flow_direction` | enum | "Right" | Right / Left / Up / Down | Direction in which the noise pattern flows over time. |
| `morph_rate` | float | 1 | 0..10 x | Speed at which the fractal field rotates and surges inward over time. |
| `noise_intensity` | float | 35 | 0..100 percent | Strength of the added fine-grain noise texture; 0 disables the extra grain call. |
| `noise_softness` | float | 25 | 0..100 percent | Width of the smooth reveal edge around the moving noise threshold. |
| `noise_morph_rate` | float | 1 | 0..10 x | Rate at which the fine-grain noise texture evolves over time. |
| `gradient_on` | bool | false | true / false | Modulates the blob wipe with a linear gradient so some frame regions advance earlier than others. |
| `gradient_amount` | float | 50 | 0..100 percent | Strength of the linear-gradient bias when Gradient On is active. |
| `gradient_angle` | float | 0 | -360..360 degrees | Direction of the linear gradient ramp in degrees; 0 runs left to right. |
| `border_on` | bool | false | true / false | Draws a solid contour border around the wipe front during the active transition. |
| `border_thickness` | float | 10 | 0..100 percent | Border band thickness in normalized pattern-field units (percent of the noise field). |
| `border_softness` | float | 50 | 0..100 percent | Softness of both edges of the contour border, relative to its thickness. |
| `border_color` | color | "#ffffff" | color | Solid color of the contour border. |
| `border_opacity` | float | 100 | 0..100 percent | Opacity of the contour border in percent. |
| `mix_with_original` | float | 0 | 0..100 percent | 0 applies the full wipe; 100 keeps the original source throughout the active transition. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| `to` | image | yes | Incoming shot B / revealed image, supplied with `--effect-input to=<image>`. |

## Presets

| Preset | Description | Key settings |
| --- | --- | --- |
| `organic_half` | Default-style halfway organic blob wipe. | completion=50, flow_rate=1, morph_rate=1, noise_intensity=35, noise_softness=25 |
| `soft_gradient` | Broad left-to-right gradient bias with a very soft reveal edge. | completion=55, noise_intensity=20, noise_softness=55, gradient_on=true, gradient_amount=70, gradient_angle=0 |
| `fine_bubbles` | Fine-grained, faster-morphing bubbles with a tighter edge. | completion=40, noise_intensity=75, noise_softness=8, morph_rate=2, flow_rate=1.5 |
| `bordered_blobs` | Gold contour border around a halfway organic reveal. | completion=45, noise_intensity=25, noise_softness=15, border_on=true, border_thickness=12, border_softness=60, border_color="#ffe066", border_opacity=90 |
| `slow_flow_up` | Slowly upward-drifting soft blobs at 60% completion. | completion=60, flow_direction="Up", flow_rate=2.5, morph_rate=0.6, noise_softness=35 |
| `full` | 100%: output is the to image only. | completion=100 |

## Fuel budget and verification

The SDK 1.8.0 per-call budget is `min(2,000,000,000, 200,000,000 + width*height*1024)`. Completion-0 early-out uses no noise calls and no `to` fetches. The active transition calls `fbm2` (4 octaves) once per pixel, adds one `noise2` call only when Noise Intensity > 0, and uses four nearest `to` taps only where the mask is nonzero. There are no loops, passes or extra buffer inputs. Fuel is deterministic and constant per pixel.

License MIT. Built and validated with SDK 1.8.0 `Build.exe --check` and `--out ... --no-package`; render validation is performed by the suite harness.
