# BCC+ Polarizer

NinoCut MainFX clean-room effect `com.themikudev.mainfx.bcc_polarizer`, a reimplementation of **BCC+ Polarizer** in Boris FX Continuum 2027, category **BCC Color and Tone**.

Independent clean-room remake based only on public research documentation (`research/parts/third_continuum.md` and the public Boris FX BCC+ Polarizer page `research/docs/bcc/bcc-polarizer.md`). No vendor source, binaries or assets were used; not affiliated with or endorsed by Boris FX.

## Documented behavior
BCC+ Polarizer simulates polarizing filters on footage, chiefly to darken and deepen blue skies. A matte based on a blue **Hue** with **Range** and **Blur** isolates the sky. **Sky Group** controls grade only that sky: Hue, Saturation, Brightness, Contrast, Gamma, Temperature, Red, Green and Blue. **Temperature Group** applies a warming/cooling filter to the image with Color, Opacity, Preserve Highlights and Exposure Compensation. **Grad Group** optionally limits the effect with Enable, ND Brightness, Type (Top-to-bottom, Bottom-to-top, Left-to-right, Right-to-left, Horizontal Strip, Vertical Strip), Size, Angle and corner pin points Upper-Left / Upper-Right / Lower-Right / Lower-Left. **View** offers Output, Matte, Grad and Sky; **Mix with Original** and **GPU Rendering** complete the control set.

## Clean-room model and approximations
Vendor defaults, ranges, matte formula and internal operators are undocumented. This plugin uses deterministic closed-form math:

1. **Sky matte** (pre-pass): unpremultiply source RGB, convert to HSL hue `h` and saturation `S`. Target hue `h_t` comes from `matte_hue`. Circular hue distance `d = min(|h - h_t|, 1 - |h - h_t|)` in 0..0.5. Range maps to `radius = max(matte_range/100 * 0.25, 0.0001)` (0..90 degrees half-width) with soft falloff `m_h = 1 - smoothstep(0.4*radius, radius, d)`. A saturation gate `smoothstep(0.04, 0.30, S)` keeps greys and near-neutral highlights out of the sky matte. Final `matte = m_h * gate`. Range 0 selects only the exact hue; Range 100 covers the whole hue circle.
2. **Matte Blur**: when `matte_blur > 0`, a normalized 5-point cross kernel is applied to the matte pass: centre weight 0.4, four neighbours at (+/-blur, 0) and (0, +/-blur) with weight 0.15 each. This is a low-tap clean-room approximation of a quality Gaussian blur, not a multi-pass Gaussian.
3. **Grad limiter**: when `grad_enable` is off, `grad = 1` and ND Brightness has no effect. When on, the frame is mapped through the corner-pin quad with a fixed 3-iteration inverse bilinear solve; the rotated direction vector and Type give a normalized coordinate (0..1 from the colored edge, or symmetric strip distance from centre). With `size = grad_size/100`, `grad = 1 - smoothstep(0, size, coord)` (0 if size is 0). `sky_weight = matte * grad`. This matches the suite's ND-gradient geometry model.
4. **Sky Group** (only inside `sky_weight`): start from source straight RGB. Hue rotates around luma with a closed-form 3x3 matrix (angle `sky_hue` degrees). Saturation scales chroma around Rec.709 luma by `1 + sky_saturation/100`. Brightness adds `sky_brightness/100`. Contrast scales around 0.5 by `1 + sky_contrast/100`. Gamma raises clamped RGB to `2^(-sky_gamma/100)` (positive lightens). Temperature multiplies R by `1 - 0.25t`, G by `1 + 0.04t`, B by `1 + 0.25t` (positive cools/bluer, negative warms/redder). RGB offsets add `channel/400`. Result is clamped and blended into the image by `sky_weight`.
5. **Temperature Group** (whole image): `warm_color` is luma-normalized by its Rec.709 luma (floored at 0.05) and multiplied into RGB with exposure multiplier `2^exposure_compensation`. If `preserve_highlights` is on, the tinted result is blended back toward the pre-filter image with `smoothstep(0.65, 1.0, luma)`. Finally mixed by `warm_opacity/100` (0 = off). The normalization means neutral grey takes on the filter color at the same luma.
6. **ND Brightness**: when Grad is enabled and `nd_brightness > 0`, the image is multiplied by `2^(-nd_brightness * grad)` (neutral-density stops, same convention as BCC+ ND Gradient).
7. **Diagnostics**: **Matte** shows the blurred sky hue matte `m`; **Grad** shows `grad` (white when Grad is off); **Sky** shows effective `m * grad`. All are greyscale premultiplied by source alpha.
8. **Mix with Original**: `out = mix(filtered, source, mix_with_original/100)` in straight RGB, then re-premultiply by untouched alpha. Mix does not alter diagnostic views.

## Parameters
| Name | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- |
| view | enum | Output | Output, Matte, Grad, Sky | Effect Controls |
| sky_hue | float | 0 | -180..180 deg | Sky Group |
| sky_saturation | float | 25 | -100..100 % | Sky Group |
| sky_brightness | float | -8 | -100..100 % | Sky Group |
| sky_contrast | float | 10 | -100..100 % | Sky Group |
| sky_gamma | float | 0 | -100..100 % | Sky Group |
| sky_temperature | float | 0 | -100..100 % | Sky Group |
| sky_red / sky_green / sky_blue | float | 0 | -100..100 % | Sky Group |
| warm_color | color | #ffd8a8 | color | Temperature Group |
| warm_opacity | float | 0 | 0..100 % | Temperature Group |
| preserve_highlights | bool | true | true / false | Temperature Group |
| exposure_compensation | float | 0 | -4..4 stops | Temperature Group |
| matte_hue | color | #3a7bd5 | color | Matte Group |
| matte_range | float | 35 | 0..100 % | Matte Group |
| matte_blur | float | 0 | 0..100 pixels | Matte Group |
| grad_enable | bool | false | true / false | Grad Group |
| nd_brightness | float | 0 | 0..4 stops | Grad Group |
| grad_type | enum | Top-to-bottom | Top-to-bottom, Bottom-to-top, Left-to-right, Right-to-left, Horizontal Strip, Vertical Strip | Grad Group |
| grad_size | float | 50 | 0..100 % | Grad Group |
| grad_angle | float | 0 | -180..180 deg | Grad Group |
| upper_left / upper_right / lower_right / lower_left | vec2 | [0,0] / [1,0] / [1,1] / [0,1] | normalized corners | Corner Pin |
| mix_with_original | float | 0 | 0..100 % | Effect Controls |
| gpu_rendering | enum | Default | Default, 16 Bit Float, 32 Bit Float, Disabled | Effect Controls |

## Presets
| Preset | Description |
| --- | --- |
| `deep_blue_sky` | Saturation +40, brightness -12, contrast +14, default matte, no grad. |
| `polarizer_landscape` | Top-to-bottom grad Size 55 with 0.35 stops ND and moderate sky deepen. |
| `warm_afternoon` | Warm amber filter at 35% with highlight protection and +0.15 EV. |
| `crisp_cool` | Cool blue-white filter at 25%, +0.1 EV, cooler less-saturated sky. |
| `teal_sky` | -8 degree sky hue turn with RGB trims for a teal-leaning sky. |
| `soft_sky` | Range 50 and 2 px matte blur with a subtle sky grade. |
| `matte_view` | Diagnostic Matte view with 2 px blur. |
| `grad_view` | Diagnostic Grad view, top-to-bottom size 60, 0.5 stops ND. |
| `sky_view` | Diagnostic Sky view with matte blur 1 and a 55% top-to-bottom grad. |

Preset names and values are clean-room NinoCut choices, not vendor factory presets.

## Alpha, color and fuel
- RGB is unpremultiplied, processed straight, clamped 0..1 and re-premultiplied by unchanged alpha. Fully transparent pixels remain transparent.
- One matte prep pass with zero image taps plus one final shader pass. The final shader takes 5 optional matte-pass taps when `matte_blur > 0`, otherwise 0 taps; the grad corner pin uses 3 fixed Newton iterations only when Grad is enabled. No external inputs, buffers or image sampling loops. Fuel use is low and constant per pixel.
- Approximated/omitted: Mocha/Pixel Chooser masks, Compare Mode split-screen UI, host GPU modes, true multi-pass Gaussian blur, and separate spatial sky segmentation beyond the hue/saturation matte. `gpu_rendering` is compatibility-only and does not change output.
