# BCC Color Correction

NinoCut MainFX clean-room effect `com.themikudev.mainfx.bcc_color_correction`, a reimplementation of the classic **BCC Color Correction** filter in Boris FX Continuum 2027, category **BCC Color and Tone**.

This is an independent clean-room remake based only on public research documentation (`research/parts/third_continuum.md` and `research/docs/bcc/bcc-color-correction.md`). It copies no vendor source, binaries, presets or assets and is not affiliated with or endorsed by Boris FX. Product names describe compatibility intent only.

## Documented behavior
The public documentation lists Brightness, Contrast, Color Space (Legacy, HSI, HSL, HSV, HSP, HSLuma), Hue, Hue Fine Control, Saturation, Output Black, Output White and Mix with Original. Hue rotates colors around the color wheel described in HSL terms; Saturation removes color at negative values and adds color at positive values. Increasing Output Black brightens black pixels and pushes RGB toward white; decreasing Output White (8-bit default 255) darkens white pixels and pushes RGB toward black. Mix with Original blends source and filtered images. Numeric ranges, defaults and formulas are not published by the vendor.

## Clean-room formula
1. **Unpremultiply** RGBA8 input: straight RGB = premult RGB / alpha (0 when alpha is 0), clamped 0..1. Alpha is untouched.
2. **Color-space analysis.** Compute HSL hue `H` (0..360) plus saturation `S` and brightness-like coordinate `V` in the selected model:
   - **Legacy / HSL:** `V = (max+min)/2`, `S = delta / (1 - |2V-1|)`.
   - **HSV:** `V = max`, `S = delta / max`.
   - **HSI:** `V = (R+G+B)/3`, `S = 1 - min/V`.
   - **HSP:** `V = sqrt(0.299R^2 + 0.587G^2 + 0.114B^2)`, `S = delta / max`.
   - **HSLuma:** `V = 0.2126R + 0.7152G + 0.0722B`, `S = delta / max`.
3. **Hue and saturation.** New hue = `mod(H + hue + hue_fine, 360)`; new saturation = `clamp(S * (1 + saturation/100), 0, 1)`. Reconstruct pure-hue RGB from the rotated hue and convert back from the selected model while keeping `V`. Hue is therefore always an HSL-style rotation, while the saturation scaling responds to the selected color space.
4. **Brightness and contrast.** Add `brightness/100` to each channel, then apply gain `1 + contrast/100` around 0.5.
5. **Output levels.** Clamp 0..1, then `out = output_black + c * (output_white - output_black)`.
6. **Mix and re-premultiply.** `final = mix(clamp(out), source, mix_with_original/100)`, then `rgb = final * alpha`.

The defaults (brightness 0, contrast 0, hue 0, hue_fine 0, saturation 0, output_black 0, output_white 1, mix 0) are an exact identity in every color space. A neutral early-out leaves the input untouched when all controls are neutral or Mix is 100.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| brightness | float | 0 | -100..100 % | Additive brightness offset (value / 100). |
| contrast | float | 0 | -100..100 % | Gain 1 + value/100 around mid-gray 0.5. |
| color_space | enum | HSL | Legacy, HSI, HSL, HSV, HSP, HSLuma | Color model for saturation; Legacy maps to HSL. |
| hue | float | 0 | -180..180 degrees | HSL hue rotation. |
| hue_fine | int | 0 | -180..180 degrees | Integer fine trim added to Hue. |
| saturation | float | 0 | -100..100 % | Scales saturation (1 + value/100); -100 is grayscale. |
| output_black | float | 0 | 0..1 | Level mapped to black (normalized equivalent of 0..255). |
| output_white | float | 1 | 0..1 | Level mapped to white (normalized equivalent of 0..255). |
| mix_with_original | float | 0 | 0..100 % | 0 = filtered result, 100 = original source. |

All controls are animatable except the `color_space` enum.

## Presets
`neutral`, `warm_sunset`, `cool_cinema`, `vivid_pop`, `muted_film`, `hsi_boost`, `hsp_warm_glow`, `clean_broadcast`, `bright_air`, `half_mix_vivid`. Preset values are NinoCut clean-room choices, not vendor factory presets.

## Alpha and color handling
RGB is processed unpremultiplied in display-referred 0..1 and re-premultiplied by the unchanged alpha. Fully transparent pixels remain transparent. Output is clamped RGBA8 at source dimensions.

## Fuel, limits and approximations
- Single-pass direct per-pixel shader: zero texture taps, zero loops, zero buffers, zero extra inputs. Fuel cost is a small constant per pixel and independent of image size; deterministic and non-temporal.
- Vendor formulas, slider ranges, defaults and preset values are undocumented; the HSI/HSV/HSP/HSLuma reconstruction, output-level normalization and all numeric choices are clean-room approximations and not pixel-identical to Continuum.
- Classic BCC masks (Mocha, Pixel Chooser), Compare Mode and Beat Reactor are host-level features and are not implemented. `Legacy` is treated as HSL.

## Build
`Build.exe --dir plugins\bcc_color_correction --check --json`, then `Build.exe --dir plugins\bcc_color_correction --out <path>\plugin.wasm --no-package --json`.

License MIT. Original NinoCut DSL v3 shader; clean-room from public documentation only.
