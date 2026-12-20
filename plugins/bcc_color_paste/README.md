# BCC+ Color Paste

NinoCut MainFX clean-room effect `com.themikudev.mainfx.bcc_color_paste` (BCC Key and Blend remake, catalog slug `bcc_color_paste`, type effect).

## Clean-room note and fuel

BCC+ Color Paste (Continuum 2027, BCC Key and Blend category) is documented in one controls group with 7 listed entries: Opacity ("the opacity of the foreground element"), Color ("Sets the color of the foreground image") and GPU Rendering (Default, 16 Bit Float, 32 Bit Float, Disabled). The documented function is: "The BCC+ Color Paste filter is part of BCC Key and Blend. It uses the foreground image's luminance values and applies them as color over the background." Internal math, luminance coefficients, defaults and ranges are unpublished. Every formula, default, bound and preset here is a clean-room choice; no vendor code, presets or data were used.

Fuel: one shader, ≤ 2 source taps (RGBA source read once) and 4 nearest background taps per pixel, no passes or loops. Early-out: `opacity = 0` clears pasted coverage before background compositing.

## Behavior and formulas

1. **Foreground layer**: the implicit `source` is the foreground. Unpremultiply straight RGB `(fr, fg, fb) = rgb / max(a, 0)` (0 when `a = 0`) and `fa = source alpha`.
2. **Foreground luminance**: selected by `luminance_mode`: Rec.709 Luma `0.2126*fr + 0.7152*fg + 0.0722*fb` (default), Average RGB `(fr + fg + fb)/3`, or Max RGB `max(fr, fg, fb)`.
3. **Coverage**: `coverage = clamp(luminance * fa_or_one * opacity/100, 0, 1)`, where `fa_or_one = fa` when `respect_alpha` is on (default) and 1 when off.
4. **Colored foreground**: the pasted foreground is `color.rgb * coverage` (premultiplied; alpha = coverage). Color sets the hue/tint of the foreground and luminance controls how much of it is pasted — bright foreground areas paste strongly, dark areas weakly.
5. **Background composite**: if the optional `background` input is supplied it is read nearest (premultiplied RGBA8) and the pasted foreground is composited `over` it: `out = fg + bg*(1 - coverage)`, `out_alpha = coverage + bg_alpha*(1 - coverage)`. Without `background` the pasted foreground is output over transparency.
6. **Mix with Original**: the final premultiplied result (including alpha) is mixed toward the original premultiplied source by `mix_with_original/100`.
7. **Opacity = 0 early-out**: pasted coverage and alpha are zeroed, so the background input alone is shown (or transparent without a background), then Mix with Original applies.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| opacity | float | 100 | 0..100 (%) | Effect Controls | Opacity of the pasted foreground element; multiplies luminance * foreground-alpha coverage. |
| color | color | "#ffffff" | color | Effect Controls | Color of the pasted foreground image (foreground RGB becomes color * luminance * coverage). |
| luminance_mode | enum | "Rec.709 Luma" | Rec.709 Luma, Average RGB, Max RGB | Effect Controls | Foreground luminance formula (Rec.709 weights, channel average, or channel maximum). NinoCut extension. |
| respect_alpha | bool | true | bool | Effect Controls | On = multiply coverage by source alpha; off = ignore alpha and paste across the full frame. NinoCut extension. |
| mix_with_original | float | 0 | 0..100 (%) | Composite | Blends the result back toward the original premultiplied source (100 = original untouched). |
| gpu_rendering | enum | "Default" | Default, 16 Bit Float, 32 Bit Float, Disabled | Compatibility | Documented compatibility control; all options use the same deterministic f32 RGBA8 path. |

## Presets

| Preset | Description |
| --- | --- |
| neutral_luma_paste | Full opacity, #ffffff, Rec.709 Luma: foreground as grayscale luminance over the background. |
| warm_paste | Full opacity warm orange #ff8a3d paste. |
| cool_steel_paste | Full opacity steel blue #4f8cff paste. |
| gold_screen | Full opacity golden #ffc857 with Max RGB luminance. |
| half_opacity_average | 50% opacity #d8e6ff with Average RGB luminance. |
| soft_mix_original | 75% opacity #b8e0ff with Max RGB, mixed 20% back with the original source. |

## Inputs and output

Implicit `source` (foreground layer) plus optional `background` (`role: background`, `required: false`, nearest sampled). Without `background` the pasted foreground is output over transparency. Output is `rgba8`, `dimensions: same`, premultiplied RGBA.

## Caps, approximations, and fuel

- **Clean-room paste model**: the vendor does not document how luminance and Color are combined or in which color space luminance is computed. This plugin computes luminance on gamma-encoded straight RGB, replaces foreground color by `color * luminance`, and uses that luminance as premultiplied coverage composited `over` the background. Bright foreground areas paste strongly, black areas not at all; the result is a tinted luminance silhouette of the foreground over the background, not a guaranteed match to the vendor look.
- **Color space**: Rec.709 coefficients are applied to the stored RGBA8 (sRGB-encoded) values; no linearization or HDR rendering is performed. GPU Rendering is compatibility-only (single deterministic RGBA8 path).
- **Extensions**: `luminance_mode` (Rec.709 / Average / Max), `respect_alpha` (documented "Preserve Alpha"-style behavior choice), `mix_with_original` (category shared control) and the optional `background` input are NinoCut practical adaptations; the vendor docs list only Opacity, Color and GPU Rendering. Defaults, bounds and presets are clean-room.
- **Edges**: background sampling is nearest and clamped; when no background input is present, output alpha equals pasted coverage (times source alpha unless Respect Alpha is off).
- **Fuel**: single shader, ≤ 2 source taps (1 pixel) + 4 background taps, no passes or loops; negligible cost.
