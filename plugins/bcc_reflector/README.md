# BCC+ Reflector

NinoCut MainFX clean-room effect `com.themikudev.mainfx.bcc_reflector` (catalog slug `bcc_reflector`, type effect). Clean-room remake of BCC+ Reflector (Boris FX Continuum 2027, BCC Lights category, catalog slug `bcc_reflector`).

## Clean-room note

Public Boris FX documentation (BCC+ Reflector page and Continuum 2027 effects list, as recorded in `third_continuum.md`) was consulted only for the documented controls (View, Brightness, Color, Position, Range, GPU Rendering) and their intent: silver and gold reflectors introduce white or gold light into shadow areas without causing squinting. Internal math, defaults and ranges are undocumented; every formula, bound, default and preset here is a clean-room choice.

## Behavior and formulas

- **Unpremultiply** source pixels to straight RGB (Rec.709 luma `L = 0.2126 R + 0.7152 G + 0.0722 B`). Transparent pixels return the source unchanged.
- **Shadow window**: `pos = Position/100`, `half = Range/200`, `lo = max(pos - half, 0)`, `hi = min(pos + half, 1)`. Weight `w = 1 - smoothstep(lo, hi, L)` (full reflector light at or below `lo`, fading to zero at `hi`). With `Range = 0` the window degenerates to a hard step `L <= lo`.
- **Optional matte input**: bilinear matte alpha (scaled to the input's own dimensions when different) multiplies `w`; black matte areas stay untouched.
- **View = Matte**: outputs the resulting shadow weight `w` as premultiplied gray (white = shadow selected for reflection).
- **Reflector lift (View = Output)**: `amt = Brightness * w`; each straight channel becomes `clamp(src_c + amt * Color_c, 0, 1)`. The lift is additive, so deep shadows receive the strongest colored fill while highlights outside the window are untouched.
- **Early-outs**: `Brightness = 0`, `w = 0`, or transparent pixels return the source unchanged.
- **GPU Rendering**: documented compatibility enum only; all options use the same deterministic f32 RGBA8 shader path.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| view | enum | `"Output"` | Output, Matte | Effect Controls | Output = final reflected image; Matte = diagnostic grayscale shadow-selection window (white = shadows receiving reflector light). |
| brightness | float | `1` | 0..4 (x) | Effect Controls | Intensity of the reflector (additive lift inside the shadow window). 0 is a neutral early-out returning the source unchanged. |
| color | color | `#ffd27a` | color | Effect Controls | Color of the reflector. Clean-room default is a warm gold (#ffd27a); use #ffffff for a silver reflector. Documented defaults: white for Silver Reflector, gold for Gold Reflector. |
| position | float | `25` | 0..100 (%) | Effect Controls | Center of the shadow luminance window (0 = pure black, 100 = white) whose values are adjusted by Brightness. |
| range | float | `50` | 0..100 (%) | Effect Controls | Width of the luminance window around Position: the lift is full at Position - Range/2 and fades to zero at Position + Range/2. |
| gpu_rendering | enum | `"Default"` | Default, 16 Bit Float, 32 Bit Float, Disabled | Compatibility | Documented BCC+ compatibility control. NinoCut WASM renders one deterministic f32 RGBA8 path for every option. |

## Presets

| Preset | Description | Parameters |
| --- | --- | --- |
| silver_fill | Neutral white silver reflector lifting ordinary shadows. | `{"view":"Output","brightness":1,"color":"#ffffff","position":25,"range":50}` |
| gold_fill | Warm gold reflector fill for outdoor shadow areas. | `{"brightness":1.2,"color":"#ffd27a","position":22,"range":55}` |
| deep_shadows_only | Strong reflector restricted to the darkest values. | `{"brightness":1.8,"color":"#fff4e0","position":8,"range":18}` |
| broad_soft_bounce | Wide, gentle bounce that also reaches lower midtones. | `{"brightness":0.6,"color":"#ffe6c0","position":35,"range":70}` |
| strong_sunset_gold | Saturated gold reflector for a warm sunset kick. | `{"brightness":2.2,"color":"#ffb04d","position":30,"range":50}` |
| matte_preview | Shows the shadow-selection matte. | `{"view":"Matte","position":25,"range":50}` |

## Inputs and output

Implicit `source` plus optional `matte` (`role: matte`, `required: false`, bilinear alpha, clamp-wrapped, scaled to its own input dimensions). `rgba8`, `dimensions: same`, premultiplied RGBA. Source alpha is preserved unchanged in Output and Matte views.

## Caps, approximations, and fuel

- **Reflector model**: the vendor algorithm is undocumented. This clean-room remake treats a reflector as a luminance-windowed additive colored lift; it is not a physical or scene-referred lighting simulation and does not add relief/bump shading.
- **Position/Range interpretation**: documented only as "selects the shadow values" and "controls the range of shadow values"; the centered `Position ± Range/2` window with `1 - smoothstep` falloff is a clean-room choice.
- **Color default**: documentation only states the default is gold for Gold Reflector and white for Silver Reflector; this plugin defaults to warm gold `#ffd27a` and provides silver/gold presets.
- **Optional matte**: a practical clean-room extension beyond the six documented controls (matte masking in BCC is normally done through host/Mocha/Pixel Chooser controls).
- **GPU Rendering**: compatibility enum only; every option uses the same deterministic f32 RGBA8 path.
- **Fuel**: single pass, zero source taps and at most one bilinear matte alpha tap per pixel; constant time, no loops or extra passes, well inside the SDK 1.8.0 per-pixel budget.
