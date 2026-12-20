# BCC Cartooner

NinoCut MainFX effect `com.themikudev.mainfx.bcc_cartooner` — a clean-room, single-pass remake of the documented Boris FX Continuum 2027 effect **BCC Cartooner** (BCC Art Looks), implemented only from public research notes and published control descriptions. No Boris FX source code, binaries or presets were used.

## Behavior

The documented purpose of BCC Cartooner is to draw an outline around edges in a selected color or alpha channel and to convert a video source into an outline animation, by computing an edge map from a selected channel compared with a threshold, thickening/blurring that map and compositing stroked edges over the (ambient-lit) source.

### Clean-room model

1. **Input**: premultiplied RGBA; straight RGB is recovered for the fill; output is premultiplied RGBA8.
2. **Edges From**: channel value `c` is Alpha, Luma (`0.2126R + 0.7152G + 0.0722B`), Red, Green or Blue. Neighbour taps read the premultiplied source channels directly (identical to straight on opaque footage) for fuel economy; the center pixel uses the same convention.
3. **Pre Blur**: instead of a separate blur pass, widens the forward-difference baseline `step = 1 + pre_blur/100 * 3` pixels (1..4 px), softening noise sensitivity with **zero extra taps**.
4. **Forward-difference gradient**: two nearest neighbours at `(x + shift + step, y + shift)` and `(x + shift, y + shift + step)`; `mag = hypot(cx - c0, cy - c0)`.
   - **Stroke Distance** `shift = stroke_distance` translates the whole gradient window diagonally by `(shift, shift)` pixels (positive = right/down, negative = left/up). This is a clean-room translation approximation of the documented expand/contract behaviour, not a true signed morphological offset. When `shift = 0` the center uses the current pixel (no extra taps); non-zero shift adds center taps.
5. **Threshold** `t = threshold/100 * 0.5`: edge response `e = smoothstep(t, t + 0.18, mag)` (0.18 = fixed clean-room ramp width).
6. **Width / Stroke Width**: Constant mode uses `stroke_width`; the PC-disabled preview mode uses `0.5 * (min_stroke_width + max_stroke_width)`. Outline strength is `stroke = clamp(e * (1 + 0.45 * width), 0, 1) * intensity/100` — a response-gain approximation of thicker outlines, not a morphological dilation.
7. **Ambient Light**: fill gain `0.5 + ambient_light/100` (default 50 = neutral 1.0) applied to straight source RGB. **Ambient Follow** on multiplies the fill gain by `1 - 0.4 * stroke`, dimming fill under inked regions.
8. **Color**: outline color (straight RGB).
9. **Alpha modes** (premultiplied outputs; `fill` = ambient-adjusted straight source, `col` = Color, `s` = stroke, `sa` = source alpha):
   - **Source Alpha**: `rgb = mix(fill, col, s) * sa`, `a = sa`;
   - **Edges Only**: `rgb = col * s`, `a = s` (no fill);
   - **Screen Alpha**: `rgb = fill*sa*(1-s) + col*s`, `a = 1 - (1-sa)*(1-s)`;
   - **Multiply Alpha**: `a = sa * s`, `rgb = mix(fill, col, s) * a`;
   - **Composite Under**: `rgb = col*s*(1-sa) + fill*sa`, `a = sa + s*(1-sa)` (outline shows through transparent areas);
   - **Mask**: `rgb = s`, `a = s` (white edge matte);
   - **Stencil**: `rgb = fill*sa*(1-s)`, `a = sa*(1-s)` (source cut out by strokes).
10. **Mix with Original**: `out = mix(result, source, mix_with_original/100)` on premultiplied RGB and alpha.

All formulas, the 0.18 ramp, gain-based thickness, diagonal window translation and alpha-mode interpretations are clean-room approximations. **Intentionally omitted documented controls**: Post Blur / Post Blur Quality (no extra sampling pass within the fuel budget), Apply Mode / Apply Mix (only Normal compositing), Reduce Flicker (temporal taps), Edge Source as a second layer/comp, PixelChooser/Mocha, Compare Mode, Beat Reactor and GPU Rendering.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| edges_from | enum | "Luma" | Luma, Alpha, Red, Green, Blue | Channel used to compute edges. |
| threshold | float | 20 | 0..100 % | Gradient threshold (0..0.5) and edge sensitivity. |
| pre_blur | float | 0 | 0..100 % | Widens gradient baseline 1..4 px (no extra taps). |
| width_mode | enum | "Constant" | Constant, Min / Average / Max - PC Disabled | Stroke width source. |
| stroke_width | float | 2 | 0..20 px | Constant-mode thickness weight (gain 1 + 0.45*w). |
| min_stroke_width / max_stroke_width | float | 1 / 4 | 0..20 px | Preview range; the second mode uses their average. |
| stroke_distance | float | 0 | -20..20 px | Diagonal translation of the gradient window. |
| intensity | float | 100 | 0..100 % | Stroke opacity. |
| color | color | "#000000" | - | Outline color. |
| ambient_light | float | 50 | 0..100 % | Fill gain 0.5 + ambient_light/100 (50 = neutral). |
| ambient_follow | bool | false | - | Dims fill by up to 40% where strokes are strong. |
| alpha_mode | enum | "Source Alpha" | Source Alpha, Edges Only, Screen Alpha, Multiply Alpha, Composite Under, Mask, Stencil | Alpha compositing model. |
| mix_with_original | float | 0 | 0..100 % | 0 = filtered result, 100 = source. |

## Presets

| Preset | Description | Key settings |
| --- | --- | --- |
| ink_outline | Classic black ink outlines. | Luma, threshold 20, width 2, black |
| bold_ink | Thick black outlines. | threshold 12, width 5, pre_blur 20 |
| edges_only_white | White outline animation only. | Edges Only, white, width 1 |
| sepia_sketch | Warm brown sketch. | #3a2a1a, threshold 28, ambient 60, follow on |
| gold_screen_alpha | Gold outlines screened into alpha. | Screen Alpha, #ffcc00, width 2 |
| anime_line | Dark indigo line art. | #1a1433, threshold 25, width 3, ambient 55 |
| stencil_cutout | Fill cut out by strokes. | Stencil, threshold 22, width 3 |
| alpha_edges | Edges from source alpha. | Alpha, threshold 10, white, width 2 |

## Fuel budget and verified limits

The SDK 1.8.0 per-call fuel budget is `min(2,000,000,000, 200,000,000 + width*height*1024)`. The shader is single-pass, closed-form, with no loops, no buffers and no extra inputs. Tap count per pixel by `edges_from`: **Red/Green/Blue** 2 scalar nearest fetches; **Alpha** 2 scalar fetches; **Luma** 6 scalar fetches (3 channels x 2 neighbours with `stroke_distance = 0`). A non-zero **Stroke Distance** adds 2 scalar fetches (single channel/Alpha) or 6 scalar fetches (Luma) for the shifted center tap, so the default and all shipped presets (stroke_distance 0) stay at 2-6 scalar fetches per pixel. Only the active channel branch executes (if/else-if chain). Build validation with SDK 1.8.0 `Build.exe --check` / build passes; render validation is performed by the suite harness.
