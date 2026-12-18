# BCC+ Tint

NinoCut MainFX clean-room effect `com.themikudev.mainfx.bcc_tint` (catalog `fx-bcc-bcc-grads-and-tints-bcc-tint`), a 1:1 specification remake of **Boris FX Continuum 2027 - BCC+ Tint** (category *BCC Grads and Tints*). Implemented from public vendor documentation only (borisfx.com/documentation/continuum/bcc-tint/, bcc-black-and-white/, bcc-color-gradient/, bcc-effects-list/, bcc-common-controls/); no vendor source was used. The vendor documents the controls and modes but not numeric defaults, ranges or formulas, so those are clean-room choices listed below.

## Behavior

BCC+ Tint applies a chosen color to the whole image through five colorization modes, optionally after a Black and White conversion, optionally limited by a corner-pinnable Grad, then blended with the original.

Pipeline per pixel on straight (unpremultiplied) RGB, alpha unchanged:

1. **Unpremultiply**: `S = rgb / a` (clamped 0..1; 0 when a = 0).
2. **Black and White Group** (used when Enable = on):
   - Photographic filter weights (clean-room approximations, all sum to 1):
     Normal (0.2126, 0.7152, 0.0722), Red (0.60, 0.30, 0.10), Green (0.20, 0.65, 0.15), Blue (0.10, 0.25, 0.65), Yellow (0.40, 0.50, 0.10), Orange (0.50, 0.40, 0.10). `L = dot(S, weights)`.
   - Brightness b: `L = L + (b/100) * 0.5` (positive brightens, negative darkens).
   - Contrast c: `L = (L - 0.5) * max(1 + c/100, 0) + 0.5` (positive increases contrast around mid-gray).
   - Gamma g: `L = clamp(L, 0, 1)^(2^(-g/100))` (positive lightens midtones, endpoints fixed; exponent 0.5..2).
   - When enabled, working RGB `W = (L, L, L)`; otherwise `W = S`.
3. **Tint Group** with tint color `T` (straight RGB), tint luminance `Lt = luma(T)`, source luminance `Lw = luma(W)`, opacity `k = opacity/100`:
   - **Normal** (tints while retaining highlights): `M = mix(W, T, 1 - Lw)`; white stays untouched, tint influence fades linearly to zero at Lw = 1.
   - **Tint** (replaces hue and saturation): `M = clamp(T * Lw / max(Lt, 0.0001), 0, 1)`; keeps source luminance structure, takes tint hue and saturation.
   - **Hue** (replaces hue only): converts W to HSL, replaces H with the tint hue, keeps source saturation and lightness, converts back. Achromatic pixels (or an achromatic tint) have no hue and are left unchanged.
   - **Lighten**: if `Lw < Lt`, the pixel is replaced by T; otherwise unchanged.
   - **Darken**: if `Lw > Lt`, the pixel is replaced by T; otherwise unchanged.
   - Opacity: `P = mix(W, M, k)`.
4. **Grad Group**:
   - **ND Brightness** nd: tinted gain `gain = clamp(1 + nd/100, 0, 2)`; negative values darken the tinted (colored) portion (to black at -100), positive values brighten (up to 2x). Applied to P: `F = clamp(P * gain, 0, 1)`.
   - **Corner Pin**: normalized corners UL, UR, LR, LL (default identity (0,0),(1,0),(1,1),(0,1)) map frame coordinates p = (x/(w-1), y/(h-1)) to quad coordinates (u,v) in [0,1]^2 by inverting the bilinear quad map with 4 Newton iterations (clamped to the quad edges; degenerate quads leave u,v at 0.5).
   - **Type**: defines a unit axis in quad space: Top-to-bottom (0,1), Bottom-to-top (0,-1), Left-to-right (1,0), Right-to-left (-1,0), Horizontal Strip (0,1), Vertical Strip (1,0). **Angle** rotates the axis; projection is normalized by |ax|+|ay| so it spans the whole quad.
   - Gradient coordinate d (0 = tinted side, 1 = original side): directional types `d = clamp(0.5 + proj, 0, 1)`; strip types `d = clamp(|2*proj|, 0, 1)` (tinted band in the middle, original at the edges).
   - **Size** s = grad_size/100: `g = 1` for d <= s and `g = clamp((1 - d)/(1 - s), 0, 1)` otherwise, i.e. the tint fills the first s of the grad and transitions to the original image over the remainder. **Default Size 100 gives g = 1 everywhere, so the default tint covers the whole image** (the Grad is optional); Size 0 gives a full tint-to-original ramp across the quad.
   - Grad mix: `G = mix(S, F, g)` (original source outside the grad).
5. **Mix with Original** m = mix_with_original/100: `Out = mix(G, S, m)` (0 = full effect, 100 = original).
6. **View = Grad**: displays the gradient instead of the result: straight RGB = clamp(T * gain, 0, 1) * g, premultiplied by the source alpha; alpha stays the source alpha.
7. Alpha is preserved and output is re-premultiplied: `rgb_out = clamp(Out, 0, 1) * a`, `a_out = a`.

## Parameters

| Group | Doc control | NinoCut param | Default | Range |
| --- | --- | --- | --- | --- |
| Effect | View | view | Output | Output, Grad |
| Black and White | Enable | bw_enable | false | bool |
| Black and White | Filter | bw_filter | Normal | Normal, Red, Green, Blue, Yellow, Orange |
| Black and White | Brightness | bw_brightness | 0 | -100..100 |
| Black and White | Contrast | bw_contrast | 0 | -100..100 |
| Black and White | Gamma | bw_gamma | 0 | -100..100 |
| Tint | Color | tint_color | #cc8844 | color |
| Tint | Opacity | opacity | 100 | 0..100 |
| Tint | Mode | mode | Normal | Normal, Tint, Hue, Lighten, Darken |
| Grad | ND Brightness | grad_nd_brightness | 0 | -100..100 |
| Grad | Type | grad_type | Top-to-bottom | Top-to-bottom, Bottom-to-top, Left-to-right, Right-to-left, Horizontal Strip, Vertical Strip |
| Grad | Size | grad_size | 100 | 0..100 |
| Grad | Angle | grad_angle | 0 | -180..180 |
| Grad | Upper-Left | grad_upper_left | [0,0] | vec2 |
| Grad | Upper-Right | grad_upper_right | [1,0] | vec2 |
| Grad | Lower-Right | grad_lower_right | [1,1] | vec2 |
| Grad | Lower-Left | grad_lower_left | [0,1] | vec2 |
| Effect | Mix with Original | mix_with_original | 0 | 0..100 |
| Effect | GPU Rendering | gpu_rendering | Default | Default, 16 Bit Float, 32 Bit Float, Disabled |

Generated parameter table:

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| view | enum | "Output" | Output, Grad | Output shows the filtered image; Grad shows the tint-color gradient weighted by the grad mask. |
| bw_enable | bool | false | bool | Converts the image to black and white before tinting. |
| bw_filter | enum | "Normal" | Normal, Red, Green, Blue, Yellow, Orange | Simulated photographic black-and-white filter (clean-room channel-mix weights). |
| bw_brightness | float | 0 | -100..100 (percent) | Brightens (positive) or darkens (negative) the monochrome conversion. |
| bw_contrast | float | 0 | -100..100 (percent) | Increases (positive) or decreases (negative) contrast around 0.5. |
| bw_gamma | float | 0 | -100..100 (percent) | Lightens (positive) or darkens (negative) midtones while keeping black and white fixed. |
| tint_color | color | "#cc8844" | color | Color used to colorize the image (clean-room default warm amber). |
| opacity | float | 100 | 0..100 (percent) | Opacity (intensity) of the tint color. |
| mode | enum | "Normal" | Normal, Tint, Hue, Lighten, Darken | How the tint color is applied to the image. |
| grad_nd_brightness | float | 0 | -100..100 (percent) | Negative values darken the tinted (colored) portion of the grad; positive values brighten. |
| grad_type | enum | "Top-to-bottom" | Top-to-bottom, Bottom-to-top, Left-to-right, Right-to-left, Horizontal Strip, Vertical Strip | Direction of the grad transition from tinted image to original. |
| grad_size | float | 100 | 0..100 (percent) | Size of the tinted region: 100 = tint fills the pinned quad, 0 = full tint-to-original ramp. |
| grad_angle | float | 0 | -180..180 (degrees) | Rotates the gradient axis around the pinned quad center. |
| grad_upper_left | vec2 | [0,0] | normalized vec2 (0..1 = layer) | Normalized Upper-Left corner-pin point. |
| grad_upper_right | vec2 | [1,0] | normalized vec2 (0..1 = layer) | Normalized Upper-Right corner-pin point. |
| grad_lower_right | vec2 | [1,1] | normalized vec2 (0..1 = layer) | Normalized Lower-Right corner-pin point. |
| grad_lower_left | vec2 | [0,1] | normalized vec2 (0..1 = layer) | Normalized Lower-Left corner-pin point. |
| mix_with_original | float | 0 | 0..100 (percent) | 0 = full filtered result, 100 = original source. |
| gpu_rendering | enum | "Default" | Default, 16 Bit Float, 32 Bit Float, Disabled | Documented host GPU mode; accepted for compatibility, no visual effect in NinoCut (always f32 shader). |

## Clean-room defaults and approximations

- Numeric defaults and ranges are not published on the vendor page: enable off, filter Normal, brightness/contrast/gamma 0, tint color #cc8844, opacity 100, mode Normal, ND brightness 0, type Top-to-bottom, size 100, angle 0, identity corner pin, mix with original 0, view Output.
- Black-and-white filter channel weights are clean-room photographic approximations; vendor publishes only the option names.
- Lighten/Darken compare pixel luminance with tint luminance and replace the whole pixel by the tint color, matching the documented wording; they are not per-channel blend modes.
- ND Brightness positive values brighten as a symmetric clean-room extension; the vendor text only mentions darkening.
- GPU Rendering is accepted for control compatibility but has no visual effect: NinoCut compiles to a single f32 shader and RGBA8 output regardless of the choice.
- Mocha masks / Pixel Chooser, Compare Mode split views, FX Editor presets and host GPU half/full-float rendering are host-side Continuum features and are not implemented. No extra image, matte or map inputs are required.
- Fuel: single closed-form pass, ~350 scalar operations and a 4-iteration Newton loop per pixel (no image taps); well below the 200M/frame budget at any resolution up to 64x64 and beyond.
- Output is RGBA8, same dimensions, premultiplied alpha.

## Presets

| Preset | Description |
| --- | --- |
| sepia | Monochrome conversion (contrast 12, gamma 8) tinted #b5793f in Tint mode at 100%. |
| cool_wash | #2f6fd0 Normal tint at 65% opacity retaining highlights. |
| hue_swap | Magenta #ff3d8b Hue mode replacing only source hue. |
| red_filter_warm | Red photographic B&W filter, gamma 15, #ff8a3d Normal tint at 75%. |
| grad_fade_down | #1a7fb5 Normal tint with Top-to-bottom grad Size 50 and ND Brightness -15. |
| sky_lighten | #7fd8ff Lighten mode at 85% opacity (replaces pixels darker than the tint). |
| nightfall | Monochrome + #16265c Darken mode limited by a Vertical Strip grad at Size 35. |

## Build

```pwsh
& 'D:\fx\nincut-sdk-v1.5.1\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_tint' --check --json
& 'D:\fx\nincut-sdk-v1.5.1\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_tint' --json
```

License MIT. Original NinoCut DSL v3 implementation.
