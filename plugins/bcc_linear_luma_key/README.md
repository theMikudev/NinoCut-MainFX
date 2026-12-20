# BCC+ Linear Luma Key

NinoCut MainFX effect `com.themikudev.mainfx.bcc_linear_luma_key` (clean-room remake of **Boris FX Continuum 2027 -> BCC Key and Blend -> BCC+ Linear Luma Key**). Implemented only from the public research notes in `research/parts/third_continuum.md` (function and 46-control table). No vendor source, binaries, presets or internal formulas were used.

## Function (documented)

BCC+ Linear Luma Key derives a key from one source channel. It is called a luma key because the key is normally built from luminance, although any single RGB channel can be used when it has greater foreground/background contrast. Documented controls: View (Output, Matte, Matte Invert, Mask Transparent Pixels), Channel (Luma, Red, Green, Blue), Output (Composite, Composite-Inv Alpha, Show Matte, Show Invert Matte, Gel, Gel-invert-alpha), Gel Color, Key Type (Key Out Brighter, Key Out Darker, Key Out Similar, Key Out Dissimilar), Threshold, Similarity, Softness, Post Blur, Gamma, Alpha Offset, Choke, Region of Interest (Inside Rectangle, Outside Rectangle, Inside Oval, Outside Oval, All), Top-Left/Bot-Right xy, Outside Region (Crop, Use Existing Alpha), GPU Rendering. No formulas, defaults or ranges are documented.

## Clean-room model

### Channel selection
- Implicit `source` only (RGBA8 premultiplied); straight RGB is recovered by dividing by alpha (0 when alpha = 0).
- `channel`: Luma = `0.2126*R + 0.7152*G + 0.0722*B` (Rec.709 of straight RGB), or Red / Green / Blue straight channel value `v`.

### Key matte (pass `lk_matte`)
`T = threshold/100`, `S = similarity/100`, `soft = softness/100`; `m` is the kept opacity (1 = opaque, 0 = keyed out):
- **Key Out Brighter** (keys `v > T`): `soft <= 1e-5`: `m = v <= T ? 1 : 0`; else `m = clamp((T + soft - v)/soft, 0, 1)`.
- **Key Out Darker** (keys `v < T`): `soft <= 1e-5`: `m = v >= T ? 1 : 0`; else `m = clamp((v - (T - soft))/soft, 0, 1)`.
- **Key Out Similar** (keys `|v - T| <= S`): `d = |v - T|`; `soft <= 1e-5`: `m = d > S ? 1 : 0`; else `m = clamp((d - S)/soft, 0, 1)`.
- **Key Out Dissimilar** (keys `|v - T| > S`): `d = |v - T|`; `soft <= 1e-5`: `m = d <= S ? 1 : 0`; else `m = 1 - clamp((d - S)/soft, 0, 1)`.

### Region of Interest
- Normalized pixel centre `u = (x+0.5)/width`, `v = (y+0.5)/height`. Bounds from `region_top_left`, `region_bottom_right` (clamped 0..1, min/max ordered).
- Rectangle: inside when `x0 <= u <= x1 && y0 <= v <= y1`. Oval: inside when `((u-cx)/((x1-x0)/2))^2 + ((v-cy)/((y1-y0)/2))^2 <= 1` (radii clamped >= 1e-4).
- `region` = All bypasses ROI; Inside Rectangle/Oval use inside; Outside Rectangle/Oval use outside.
- Outside the ROI: **Crop** sets `m = 0`; **Use Existing Alpha** sets `m = source alpha`.

### Post processing (shader)
1. Base matte `m` from pass `lk_matte` (nearest tap).
2. **Post Blur** (`post_blur > 0`): 5-tap cross on the base pass matte, radius `max(1, post_blur)`, weights centre 0.4 and four axial taps 0.15; skipped when 0.
3. **Choke** (`ch = choke/100`): `ch > 0` = `mix(m, min(m, min of 4 neighbors), ch)` (tighten); `ch < 0` = `mix(m, max(m, max of 4 neighbors), -ch)` (pull outward). Neighbors are sampled at ±1 px from the pre-blur base pass matte (clean-room approximation when Post Blur and Choke are combined).
4. **Gamma**: `m = pow(clamp(m,0,1), 1 / max(0.05, 1 + gamma/100))` — increasing gamma spreads the alpha so the matte is more opaque.
5. **Alpha Offset**: `m = clamp(m + alpha_offset/100, 0, 1)`.

### Views and Output modes
- View takes precedence: **Matte** = opaque grayscale `m`; **Matte Invert** = opaque grayscale `1-m`; **Mask Transparent Pixels** = source composited over 50% gray with keyed pixels overlaid magenta `(1,0,1)` by `(1-m)`; **Output** uses `output_mode`:
  - **Composite**: `rgb = source_pm * m`, `a = source_alpha * m`.
  - **Composite-Inv Alpha**: `rgb = source_pm * (1-m)`, `a = source_alpha * (1-m)`.
  - **Show Matte** / **Show Invert Matte**: opaque grayscale `m` / `1-m`.
  - **Gel**: gel color (straight RGB of `gel_color`) with alpha `1-m` composited over the source: `rgb = gel*(1-m) + source_pm*m`, `a = (1-m) + source_alpha*m`.
  - **Gel-invert-alpha**: gel color with alpha `m` composited over the source: `rgb = gel*m + source_pm*(1-m)`, `a = m + source_alpha*(1-m)`.
- All outputs clamped and premultiplied RGBA8.

## Clean-room notes and omitted vendor controls
All defaults and ranges (Luma, Output, Key Type Key Out Darker, Threshold 25%, Similarity 20%, Softness 10%, Post Blur 0, Gamma 0, Alpha Offset 0, Choke 0, ROI All, Top-Left [0,0], Bot-Right [1,1], Outside Crop, Gel Color #00ff00) are NinoCut choices because vendor docs state none. GPU Rendering selector, PixelChooser/Mocha masks, Compare Mode and host-specific controls are omitted.

## Presets, fuel
Presets: `key_dark`, `key_bright`, `key_similar`, `key_dissimilar`, `red_channel_key`, `blue_channel_key`, `gel_green`, `gel_invert_red`, `matte_view`, `invert_alpha`, `soft_blur_choke`, `oval_region`, `outside_existing_alpha`, `mask_transparent_view`.

Fuel: 1 pass + shader, zero loops. Pass: 1 pixel evaluation. Shader: 1 pass tap for base matte; +4 taps only when Post Blur > 0; +4 taps only when Choke != 0; view/matte/gel modes do zero extra input taps. Output RGBA8, same dimensions; no extra inputs.
