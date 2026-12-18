# Broadcast Colors

NinoCut MainFX effect `com.themikudev.mainfx.broadcast_colors` (After Effects 27.0.1 **Broadcast Colors**, Color Correction).

## Behavior
Broadcast Colors alters pixel color values so that signal amplitudes stay within the range allowed for broadcast television. Pixels whose signal magnitude exceeds the specified maximum in IRE units are altered (or keyed out). The Key Out Unsafe and Key Out Safe settings let you see which portions of the image are affected at the current settings. Adobe notes that color-managed output profiles (e.g. SDTV Rec. 601 NTSC) and plug-ins such as Color Finesse are more reliable ways to guarantee broadcast-safe output; this plugin implements a per-pixel legal-range model.

### Signal model (NinoCut choice — Adobe does not publish the formula)
For each pixel, straight RGB (unpremultiplied, clamped 0..1) is converted to composite-style Y'UV using Rec.601 luma:

- `Y' = 0.299 R + 0.587 G + 0.114 B`
- `U = 0.492 (B - Y')`, `V = 0.877 (R - Y')`
- Chroma amplitude C = sqrt(U^2 + V^2) (the worst-case composite subcarrier peak at any phase).
- IRE mapping: peak_IRE = setup + span * (Y' + C), with setup = 7.5 IRE and span = 92.5 for **NTSC**, and setup = 0 IRE and span = 100 for **PAL**. White is 100 IRE in both standards; black is the setup level.
- A pixel is **unsafe** when peak_IRE > Maximum Signal Amplitude (IRE).

Reference peak values at 110 IRE: pure white 100 IRE (safe), pure yellow ≈ 130.8 IRE (NTSC) / 133.3 (PAL) (unsafe), pure cyan ≈ 129.6 / 131.8 (unsafe), pure green ≈ 116.4 / 117.7 (unsafe), pure red ≈ 93.1 (safe), pure blue ≈ 56.1 (safe).

### How To Make Color Safe
- **Reduce Luminance** (default): moves unsafe pixels toward black, preserving channel ratios. With k = clamp((maxIRE - setup) / (peak_IRE - setup), 0, 1), output RGB = k * (R, G, B). Safe pixels are untouched.
- **Reduce Saturation**: moves the pixel's color toward a gray of similar brightness while keeping (Y') constant. Let limit = (maxIRE - setup) / span and s = clamp((limit - Y') / C, 0, 1); output = Y' + s * (R - Y', G - Y', B - Y'). If Y' >= limit (only possible when Maximum Signal Amplitude is below 100 IRE or very close to setup), saturation alone cannot fix the pixel, so it falls back to luminance scaling k = limit / Y'. For the same IRE level, reducing saturation alters the image more noticeably than reducing luminance.
- **Key Out Unsafe**: RGB is not altered. Pixels with peak_IRE > maxIRE are keyed out to premultiplied transparent (0, 0, 0, 0); safe pixels (including their original alpha) pass through unchanged.
- **Key Out Safe**: RGB is not altered. Pixels with peak_IRE <= maxIRE are keyed out to (0, 0, 0, 0); unsafe pixels pass through unchanged.

In the two reduce modes alpha is unchanged and RGB is re-premultiplied by it.

## NinoCut choices and differences from After Effects
- **Defaults:** `broadcast_locale` = **NTSC**, `how_to_make_color_safe` = **Reduce Luminance** (documented AE default), `maximum_signal_amplitude` = **110** IRE (documented AE default). Adobe does not document the default locale; NTSC is NinoCut's choice. Range 90..120 IRE is a NinoCut choice.
- **Signal formula:** Adobe documents only that pixels above the maximum IRE magnitude are altered and how the methods behave conceptually. NinoCut uses the closed-form Rec.601 Y'UV peak model above; NTSC/PAL differ only by black setup (7.5 vs 0 IRE). Only the upper peak amplitude is checked (the single Maximum Signal Amplitude control); negative excursions below black setup are not enforced, and real-world composite subcarrier/burst details, setup removal, and chroma bandwidth are not simulated.
- **Key Out semantics:** Key Out Unsafe/Safe are implemented as alpha mattes (unsafe or safe pixels become fully transparent); this is NinoCut's interpretation of AE's "show which portions of the image the effect affects".
- **Bit depth:** After Effects lists Broadcast Colors as 8-bpc only; NinoCut operates on RGBA8 sources (straight RGB math, premultiplied RGBA8 output).

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| broadcast_locale | enum | "NTSC" | NTSC, PAL | Broadcast standard used to evaluate signal amplitude: NTSC (7.5 IRE black setup, North America/Japan) or PAL (0 IRE black setup, most of Western Europe/South America). |
| how_to_make_color_safe | enum | "Reduce Luminance" | Reduce Luminance, Reduce Saturation, Key Out Unsafe, Key Out Safe | Reduce Luminance moves unsafe pixels toward black; Reduce Saturation moves color toward a gray of similar brightness; Key Out Unsafe makes unsafe pixels transparent; Key Out Safe makes safe pixels transparent. |
| maximum_signal_amplitude | float | 110 | 90..120 (IRE) | Maximum allowed composite signal amplitude in IRE. Pixels whose peak amplitude exceeds this value are altered (or keyed out in the Key Out modes). |

## Presets
| Preset | Description |
| --- | --- |
| `ntsc_reduce_luminance` | NTSC, Reduce Luminance, 110 IRE (default). |
| `pal_reduce_luminance` | PAL, Reduce Luminance, 110 IRE. |
| `ntsc_reduce_saturation` | NTSC, Reduce Saturation, 110 IRE. |
| `pal_reduce_saturation` | PAL, Reduce Saturation, 110 IRE. |
| `ntsc_strict_100_ire` | NTSC, Reduce Luminance, strict 100 IRE limit. |
| `key_out_unsafe` | NTSC, Key Out Unsafe, 110 IRE. |
| `key_out_safe` | NTSC, Key Out Safe, 110 IRE. |

## Notes and limitations
- Closed-form per pixel with one `hypot`; no loops or buffers, negligible fuel cost.
- `maximum_signal_amplitude` is an animatable float (90..120 IRE); the two enums are static.
- Key Out modes zero premultiplied RGBA for keyed-out pixels, so compositing them over another layer leaves no residual color.
- Not a replacement for color-managed Rec.601/Rec.709 output profiles for strict broadcast delivery.
