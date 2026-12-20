# ZebrafyColor

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_zebrafycolor` - a clean-room, single-shader remake of the documented Boris FX Sapphire 2027 (Other Stylize) effect **ZebrafyColor** (`S_ZebrafyColor`), implemented only from public documentation summaries and parameter descriptions. No vendor source code, binaries or presets were used.

## Behavior

Modulates the source brightness with a sinusoid on each color channel, creating color-striped zebra contours. Each channel's sine is driven by the (optionally Source Blur-softened) source luminance and by its own relative frequency and phase offset; the mismatched RGB frequencies (defaults 1, 1.1, 1.2) create shifting color bands rather than the black-and-white bands of Zebrafy. Brightness, Color, Offset and Saturation trim the result, Scale By Source/Amp weights it by source brightness, and Mix With Source blends the original back in. An optional Mask matte limits the effect to white mask areas.

### Clean-room math (exact for this plugin)

1. **Working color / Opacity** - Normal unpremultiplies the input, processes straight RGB and re-premultiplies, keeping alpha. All Opaque treats stored RGB as opaque, ignores alpha and outputs alpha 1. As Premult processes stored premultiplied RGB directly and keeps alpha.
2. **Source Blur** - 4-tap bilinear box on premultiplied RGBA at `(x±r, y±r)`, weight 0.25, `r = source_blur` pixels; skipped when `r <= 0.0001`. Normal re-unpremultiplies the blurred result.
3. **Source brightness** - `L = clamp(0.2126 R + 0.7152 G + 0.0722 B, 0, 1)` on the working color.
4. **Per-channel sinusoids** - base phase `φ = frequency·L + phase_start + phase_speed·time` (time in seconds). For channel c in {R,G,B}: `φ_c = φ·freq_c + phase_c` and `s_c = 0.5 + 0.5·sin(2π·φ_c)`. Frequencies are floored at 0; default 1 / 1.1 / 1.2.
5. **Scale By Source** - `factor = mix(1, clamp(L·scale_by_src_amp, 0, 1), scale_by_source)`.
6. **Trim** - `C_c = s_c · factor · brightness · Color_c + offset`. Offset is a flat gray add.
7. **Saturation** - around Rec.709 luma `Y = 0.2126 R + 0.7152 G + 0.0722 B`: `C ← Y + (C - Y)·Saturation` (0 = monochrome, 1 = unchanged).
8. **Mix With Source** - `out = mix(result, sourceWorkingRGB, mix_with_source)`; 0 = effect, 1 = original source.
9. **Mask** - when the optional `mask` input is supplied, it is sampled bilinearly or via the 4-tap box when `blur_mask > 0`, converted by Mask Use (Rec.709 luma of straight RGB or alpha), inverted if Invert Mask is on, then `out = mix(sourceWorkingRGB, out, mask)`. Without a mask, the effect applies fully.
10. **Output** - clamp 0..1, apply opacity premultiplication, output RGBA8.

### Worked example (Normal, opaque, defaults)

Grayscale source L = 0.5, frequency 3, freq RGB 1/1.1/1.2, phases 0: base φ = 1.5 cycles. Red phase = 1.5 → sin(3π) = 0 → s_R = 0.5. Green phase = 1.65 → s_G = 0.5 + 0.5·sin(3.3π) ≈ 0.5 + 0.5·0.809 = 0.9045. Blue phase = 1.8 → s_B = 0.5 + 0.5·sin(3.6π) ≈ 0.5 - 0.5·0.951 = 0.0245. Result is a vivid green-tinted stripe. Source Blur 0 and no scaling/mixing.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| source_blur | float | 0.088 | 0..100 | Smooths the source before its luminance drives the sinusoids (4-tap bilinear box at offsets (+-r, +-r); 0 disables). Documented default 0.088, range 0 or greater. |
| frequency | float | 3 | 0.01..64 | Base stripe frequency in sinusoid cycles per unit source luminance. Each +1 adds one more color cycle over the 0..1 luminance range; 0.01 or greater (slider cap 64). Default 3. |
| freq_red | float | 1 | 0..8 | Relative frequency multiplier for the red channel's sinusoid. 0 holds red at its phase constant; 1 gives one red cycle per base cycle. Default 1. |
| freq_green | float | 1.1 | 0..8 | Relative frequency multiplier for the green channel's sinusoid. Default 1.1; the mismatch against red/blue creates color striping. |
| freq_blue | float | 1.2 | 0..8 | Relative frequency multiplier for the blue channel's sinusoid. Default 1.2. |
| phase_start | float | 0 | -1000..1000 | Phase shift of the base stripe pattern in cycles (1.0 = one full 2*pi period). Default 0; clean-room bounds -1000..1000. |
| phase_red | float | 0 | -1000..1000 | Per-channel phase offset added to the red sinusoid, in cycles. Default 0. |
| phase_green | float | 0 | -1000..1000 | Per-channel phase offset added to the green sinusoid, in cycles. Default 0. |
| phase_blue | float | 0 | -1000..1000 | Per-channel phase offset added to the blue sinusoid, in cycles. Default 0. |
| phase_speed | float | 0 | -1000..1000 | Automatic phase animation in cycles per second (base phase += phase_speed * time). 0 keeps stripes static. Default 0; clean-room bounds -1000..1000. |
| brightness | float | 1 | 0..100 | Scales the brightness of the colored sinusoidal result before Offset. Default 1; range 0 or greater (slider cap 100). |
| color | color | "#ffffff" | "#ffffff" | Scales the color of the result channel-wise (e.g. yellow #ffff00 sets blue to 0). Default rgb [1 1 1] = white. |
| offset | float | 0 | -8..2 | Adds this gray value to the result (subtracts if negative): 0 no effect, 0.5 middle gray, 1 white. Default 0, range -8..2. |
| saturation | float | 1 | 0..10 | Scales the strength of the colors around Rec.709 luma after Offset. 0 = monochrome, 1 = unchanged, >1 more intense. Default 1, range 0..10. |
| scale_by_source | float | 0 | 0..1 | Blends in scaling of the output by the source brightness: 0 = no source scaling, 1 = output multiplied by clamp(source_luma * scale_by_src_amp, 0..1). Default 0, range 0..1. |
| scale_by_src_amp | float | 1 | 0..16 | Amplifies source luminance inside Scale By Source so mid-grays can retain full brightness (at 2.0 a 0.5 gray reaches full scale). No effect unless scale_by_source > 0. Default 1; range 0 or greater (slider cap 16). |
| mix_with_source | float | 0 | 0..1 | Interpolates between the colored effect result (0) and the original source (1). Default 0, range 0..1. |
| opacity | enum | "Normal" | All Opaque, Normal, As Premult | Opacity handling. Normal: unpremultiply premultiplied input to straight RGB, process, re-premultiply; alpha copied. All Opaque: ignore input alpha, treat stored RGB as opaque, output alpha 1. As Premult: process stored premultiplied RGB directly, output stays premultiplied; alpha copied. |
| mask_use | enum | "Luma" | Luma, Alpha | How the optional mask input becomes monochrome: Luma = Rec.709 luminance of its RGB channels; Alpha = its alpha channel only. Ignored when no mask is supplied. Default Luma. |
| blur_mask | float | 0.05 | 0..100 | Softens the sampled mask before use with the same 4-tap bilinear box kernel as Source Blur. Only affects renders that supply a mask input. Default 0.05, range 0 or greater (slider cap 100). |
| invert_mask | bool | false | false | Inverts the monochrome mask so the effect applies to black mask areas instead of white. Ignored when no mask is supplied. |

## Presets

- `classic_color_zebra`: Documented defaults: Frequency 3, RGB relative frequencies 1 / 1.1 / 1.2, white color, no scaling or mixing.
- `rainbow_ripple`: Wider frequency spread between channels for vivid rainbow-striped contours.
- `pastel_soft`: Soft, smoothed, low-contrast pastel stripes blended over the source.
- `neon_flow`: Animated cyan/magenta neon stripes flowing at 0.6 cycles per second.
- `solar_gold`: Warm gold and amber solarized bands with lifted offset.
- `subtle_overlay`: Fine softened color weave mixed lightly over footage.
- `mono_from_color`: Saturation 0 converts the per-channel stripes to a monochrome zebra pattern.
- `masked_color`: Color zebra result revealed by a blurred mask (supply mask via --effect-input mask=mask.png).

## Inputs

- `source` (implicit): RGBA8 premultiplied frame.
- `mask` (optional, `role: matte`): white = effect result, black = original source. Shape with `mask_use`, `blur_mask`, `invert_mask`. No mask supplied means full effect.

## Clean-room approximations and bounds

- Public documentation describes the effect summary, controls, defaults and ranges but not the internal phase formula. The formula above (per-channel phase = base phase × Freq channel + Phase channel, Sine 0..1, channel-wise brightness trim) is a clean-room choice; the default frequencies 1 / 1.1 / 1.2 are documented.
- Clean-room slider caps where docs say "any"/"0 or greater": source_blur/blur_mask 100 px, frequency 64, per-channel frequency 0..8, phases/phase_speed ±1000 cycles, brightness 100, scale_by_src_amp 16. Saturation is documented 0..10.
- `Source Blur` and `Blur Mask` use compact 4-tap boxes rather than Gaussians.
- Load Preset, Save Preset, Mocha tracking and After Effects motion blur are host features and are not implemented. Presets shipped here are clean-room NinoCut presets, not Boris FX presets.

## Fuel

Single shader pass. Base cost is 4 channel reads; Source Blur adds 16 reads only when > 0, and an optional mask adds 4 or 20 reads only when supplied. No loops. Well below the SDK 1.8.0 per-call budget `min(2,000,000,000, 200,000,000 + width·height·1024)`; safe for 64x64 and HD frames. Output RGBA8, same dimensions.
