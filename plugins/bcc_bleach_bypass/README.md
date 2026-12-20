# BCC+ Bleach Bypass

NinoCut MainFX effect `com.themikudev.mainfx.bcc_bleach_bypass` — a clean-room, single-pass remake of the documented Boris FX Continuum 2027 effect **BCC+ Bleach Bypass** (catalog `fx-bcc-bcc-film-style-bcc-bleach-bypass`, category BCC Film Style), implemented only from public research notes and published control descriptions. No Boris FX source code, binaries, LUTs or presets were used.

## Behavior

BCC+ Bleach Bypass simulates the film-laboratory process that skips the bleach stage, leaving silver in the image alongside the color dyes: a black-and-white image is effectively superimposed on the color image, producing higher contrast, reduced saturation and a characteristic pastel look.

### Clean-room formulas (single pass, closed form)

1. **Unpremultiply** the premultiplied RGBA input: straight RGB = `clamp(premultipliedRGB / alpha, 0, 1)` (zero when alpha = 0). Alpha is preserved.
2. **Amount** (0..100%, default 100): if `amount <= 0.0001`, the source is returned untouched (neutral early-out).
3. **Luminance**: `luma = clamp(0.2126*R + 0.7152*G + 0.0722*B, 0, 1)` (Rec.709).
4. **Saturation** (-100..+100%, default 0): `base = clamp(mix(luma, src, 1 + saturation/100), 0, 1)` per channel. -100 gives neutral grayscale, 0 keeps the original chroma, +100 doubles chroma.
5. **Silver overlay** (Overlay blend with the grayscale luma layer): `overlay(base, luma) = base < 0.5 ? 2*base*luma : 1 - 2*(1-base)*(1-luma)`. `bleach = mix(base, overlay(base, luma), amount/100)`.
6. **Contrast** (-100..+100%, default 0): contrast gain around mid-gray: `g = contrast >= 0 ? 1 + contrast/100 : 1 / (1 - 0.8*contrast/100)`; `c = clamp((bleach - 0.5)*g + 0.5, 0, 1)`.
7. **Temperature** (-100..+100%, default 0): positive values are cooler/bluer, negative values warmer/redder (as documented): `R *= 1 - 0.18*t`, `G *= 1 - 0.04*t`, `B *= 1 + 0.18*t`, with `t = temperature/100`, clamped 0..1.
8. **Mix with Original** (0..100%, default 0): `out = mix(effect, src, mix/100)`.
9. **Premultiply** straight RGB by the original alpha, clamp 0..1 and quantize to RGBA8.

`gpu_rendering` is accepted for control parity only; all four options run the same deterministic RGBA8 WASM path. Mocha masks, Pixel Chooser, Compare Mode and Beat Reactor are host-level Continuum features and are not implemented.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| amount | float | 100 | 0..100 (percent) | Strength of the Bleach Bypass look; 0 is a neutral early-out. |
| saturation | float | 0 | -100..100 (percent) | Saturation of the color base before the silver overlay. |
| contrast | float | 0 | -100..100 (percent) | Contrast around mid-gray after the bleach blend. |
| temperature | float | 0 | -100..100 (percent) | Positive = cooler/bluer, negative = warmer/redder. |
| mix_with_original | float | 0 | 0..100 (percent) | 0 = effect, 100 = original source. |
| gpu_rendering | enum | "Default" | Default, 16 Bit Float, 32 Bit Float, Disabled | Documented BCC rendering preference; no output difference in NinoCut WASM. |

## Defaults and fidelity notes

The official Continuum documentation lists the controls and the direction of Temperature, but does not publish numeric defaults, ranges or internal formulas. Defaults/ranges above are clean-room choices; Amount 0 disables the effect and Saturation 0 preserves the source chroma before the overlay. The silver overlay formula is a clean-room approximation of the documented bleach-bypass look, not a copy of Boris FX internals.

## Presets

| Preset | Description | Key Values |
| --- | --- | --- |
| classic_bleach | Full-strength bleach bypass with slightly reduced saturation. | amount 100, saturation -20, contrast 25, temperature 0 |
| pastel_bypass | Softer pastel look with a warm lift. | amount 75, saturation -35, contrast 15, temperature -15 |
| gritty_war | High-contrast desaturated war-film grade with cool cast. | amount 100, saturation -45, contrast 55, temperature 20 |
| cinema_mild | Subtle cinematic treatment. | amount 60, saturation -15, contrast 20, temperature 8 |
| warm_silver | Warm-toned strong silver look. | amount 90, saturation -30, contrast 30, temperature -30 |
| half_mix | Full bleach blended 50% with the original. | amount 100, saturation -25, contrast 30, mix_with_original 50 |

## Performance

Single pass, six source channels sampled once per pixel (only four `sample_*` calls), no loops, no passes, constant-time closed-form math. At Amount 0 the shader returns the sampled source without further work. Output is always source-sized RGBA8.
