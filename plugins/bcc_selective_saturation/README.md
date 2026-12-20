# BCC+ Selective Saturation

NinoCut MainFX clean-room effect `com.themikudev.mainfx.bcc_selective_saturation`, a reimplementation of **BCC+ Selective Saturation** in Boris FX Continuum 2027, category **BCC Color and Tone**.

Independent clean-room remake based only on public research documentation (`research/parts/third_continuum.md` and the public Boris FX BCC+ Selective Saturation page `research/docs/bcc/bcc-selective-saturation.md`). No vendor source, binaries or assets were used; not affiliated with or endorsed by Boris FX.

## Documented behavior
BCC+ Selective Saturation lets the user independently adjust the saturation of the **shadows**, **midtones** and **highlights**. Each group exposes **Saturation** (positive saturates, negative desaturates), **Position** (selects the tonal values to adjust) and **Range** (higher values consider more values in that band). **Mix with Original** blends source and filtered images, **View** offers Output plus Shadows/Midtones/Highlights diagnostics, and GPU Rendering lists Default, 16 Bit Float, 32 Bit Float and Disabled.

## Clean-room model and approximations
Vendor defaults, numeric ranges and formulas are not published. This plugin uses a deterministic closed-form model:

1. Unpremultiply and clamp source RGB to straight display-referred values in 0..1. Compute Rec.709 luminance `Y = 0.2126 R + 0.7152 G + 0.0722 B`.
2. Each band has centre `P = position/100` and half-width `H = max(range/100 * 0.5, 0.0001)`. Its smooth triangular weight is `w = 1 - smoothstep(0, H, |Y - P|)`: 1 at the centre, falling smoothly to 0 at +/-H. Defaults P = 0, 0.5, 1.0 with Range 50 give complementary bands spanning 0..0.25, 0.25..0.75 and 0.75..1.0.
3. Saturation sliders map to `s = saturation/100` in -1..1. The per-pixel chroma multiplier is `gain = clamp(1 + ws*ss + wm*sm + wh*sh, 0, 4)`. Where bands overlap their adjustments add; with default bands the weights sum to 1, so gain is the weighted average saturation adjustment.
4. Scale chroma around luminance: `f_c = clamp(Y + (c - Y) * gain, 0, 1)` for R, G, B. A gain of 0 yields luminance grey; 2 doubles chroma.
5. Mix with Original: `k = mix_with_original/100`, `out = mix(f, source, k)`. Re-premultiply by the untouched source alpha.

Diagnostic views **Shadows**, **Midtones** and **Highlights** output the band weight `w` as greyscale premultiplied by source alpha. `gpu_rendering` is kept for control parity only; all four options use the same f32 path.

## Parameters
| Name | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- |
| view | enum | Output | Output, Shadows, Midtones, Highlights | Effect Controls |
| shadows_saturation / midtones_saturation / highlights_saturation | float | 0 | -100..100 (%) | Shadows / Midtones / Highlights Group |
| shadows_position | float | 0 | 0..100 (%) | Shadows Group |
| midtones_position | float | 50 | 0..100 (%) | Midtones Group |
| highlights_position | float | 100 | 0..100 (%) | Highlights Group |
| shadows_range / midtones_range / highlights_range | float | 50 | 0..100 (%) | Shadows / Midtones / Highlights Group |
| mix_with_original | float | 0 | 0..100 (%) | Effect Controls |
| gpu_rendering | enum | Default | Default, 16 Bit Float, 32 Bit Float, Disabled | Effect Controls |

## Presets
| Preset | Description |
| --- | --- |
| `neutral` | All saturations 0; exact pass-through. |
| `vivid_midtones` | +35% midtone saturation with a wider 60 midtone range. |
| `rich_shadows` | +32% shadow saturation and +12% midtone saturation. |
| `soft_highlights` | -38% highlight saturation, -5% midtones. |
| `muted_shadows_pop_mids` | -35% shadows, +30% midtones, -15% highlights. |
| `bleached_highlights` | -70% highlights near the top of the range with -10% midtones. |
| `cinematic_split` | -25% shadows, +18% midtones, -10% highlights. |
| `pastel` | Muted chroma across all three bands. |
| `shadows_view` | Diagnostic Shadows view of the shadow-band mask. |

Preset names and values are NinoCut clean-room choices; vendor factory presets are not reproduced.

## Alpha, color and fuel
- RGB is unpremultiplied, processed in display-referred straight space and clamped 0..1; alpha is never altered. Fully transparent pixels remain transparent.
- Single pass, zero texture taps, zero loops, zero buffers, no extra inputs. A handful of arithmetic and smoothstep operations per pixel make fuel cost negligible and constant per pixel. Defaults and presets stay far below the 200M base fuel budget.
- No Mocha/Pixel Chooser masks, Compare Mode split-screen UI, host GPU modes, or alpha-channel saturation are implemented (the documented groups only list shadows/midtones/highlights saturation).
