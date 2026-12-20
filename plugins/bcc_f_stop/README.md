# BCC+ F-Stop

NinoCut MainFX clean-room effect `com.themikudev.mainfx.bcc_f_stop`, a reimplementation of **BCC+ F-Stop** in Boris FX Continuum 2027, category **BCC Color and Tone**.

Independent clean-room remake based only on public research documentation (`research/parts/third_continuum.md` and the public Boris FX BCC+ F-Stop page `research/docs/bcc/bcc-plus-f-stop.md`). No vendor source, binaries or assets were used; not affiliated with or endorsed by Boris FX.

## Documented behavior
BCC+ F-Stop adjusts channel exposure values in increments equivalent to photographic lens f-stops. The **Master Group** controls red, green and blue exposure with a **Gang** toggle. **Channel Groups** add exposure for one selected **Position** (Shadows, Midtones or Highlights) with **Range**, red/green/blue exposure sliders and its own **Gang** toggle. **Input is Linear** tells the effect the source is true linear light rather than gamma-corrected. **View** offers Output plus Shadows/Midtones/Highlights diagnostics, **Mix with Original** blends source and result, and **GPU Rendering** lists Default / 16 Bit Float / 32 Bit Float / Disabled.

## Clean-room model and approximations
Numeric defaults, slider ranges and formulas are undocumented and are NinoCut clean-room choices:

1. Unpremultiply/clamp source RGB to display-referred straight values. Exposures are clamped to -8..+8 stops. If `master_gang` is on, the three master sliders are replaced by their arithmetic mean; the same applies to the three channel sliders when `channel_gang` is on.
2. Tonal band weight uses displayed Rec.709 luma `Y = 0.2126 R + 0.7152 G + 0.0722 B`. The band centre is 0.0 for Shadows, 0.5 for Midtones and 1.0 for Highlights. Half-width is `H = max(channel_range/100 * 0.5, 0.0001)`. Weight `w = 1 - smoothstep(0, H, |Y - centre|)`: 1 at the centre, smoothly 0 at +/-H. Default Range 50 gives H = 0.25; higher Range considers more tonal values.
3. Total per-channel stops: `g_c = master_c + w * channel_c`. Per-channel linear-light gain is `2^g_c` (one stop doubles, minus one halves).
4. Color space: when `input_is_linear` is off (default), gamma-corrected RGB is decoded with `pow(c, 2.2)` before exposure is applied, then re-encoded with `pow(c, 1/2.2)`. When on, RGB is multiplied directly. A pure gamma 2.2 curve is used rather than the piecewise sRGB transfer function; this is a clean-room approximation.
5. Filtered RGB is clamped 0..1, mixed with original straight RGB by `mix_with_original/100` (0 = filtered, 100 = original), and re-premultiplied by the untouched alpha.

Diagnostic views **Shadows**, **Midtones**, **Highlights** show the selected band's smooth weight as greyscale (premultiplied by source alpha). `gpu_rendering` is compatibility-only: all options use the same deterministic f32 RGBA8 path.

## Parameters
| Name | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- |
| view | enum | Output | Output, Shadows, Midtones, Highlights | Effect Controls |
| input_is_linear | bool | false | true / false | Effect Controls |
| master_red_exposure / master_green_exposure / master_blue_exposure | float | 0 | -8..8 stops | Master Group |
| master_gang | bool | false | true / false | Master Group |
| channel_position | enum | Midtones | Shadows, Midtones, Highlights | Channel Groups |
| channel_range | float | 50 | 0..100 (%) | Channel Groups |
| channel_red_exposure / channel_green_exposure / channel_blue_exposure | float | 0 | -8..8 stops | Channel Groups |
| channel_gang | bool | false | true / false | Channel Groups |
| mix_with_original | float | 0 | 0..100 (%) | Effect Controls |
| gpu_rendering | enum | Default | Default, 16 Bit Float, 32 Bit Float, Disabled | Effect Controls |

## Presets
| Preset | Description |
| --- | --- |
| `neutral` | All exposures 0; exact pass-through. |
| `plus_one_stop` | Ganged master +1 stop (2x linear light). |
| `minus_one_stop` | Ganged master -1 stop (0.5x linear light). |
| `warm_bias` | Master red +0.5, green +0.12, blue -0.5 stops. |
| `cool_bias` | Master red -0.4, blue +0.5 stops. |
| `shadow_lift` | Shadows band, Range 55, red +1.2, green +0.9, blue +0.5 stops. |
| `highlight_rolloff` | Highlights band, Range 50, ganged -0.8 stop. |
| `midtone_red_pop` | Midtones band, Range 55, red +0.7, green +0.1, blue -0.15 stops. |
| `linear_bloom` | Linear-input mode, ganged master +0.6 and ganged midtone +0.3 stop. |
| `shadows_view` | Diagnostic Shadows view of the shadow-band mask. |

Preset names/values are clean-room NinoCut choices, not vendor factory presets.

## Alpha, color and fuel
- RGB is straight display-referred in 0..1 and re-premultiplied by unchanged alpha. Transparent pixels remain transparent.
- Single pass, zero texture taps, zero loops, zero buffers, no extra inputs. Cost is a few arithmetic operations plus up to six pow() calls per pixel, independent of image size and negligible against the fuel budget.
- No Mocha/Pixel Chooser masks, Compare Mode split-screen UI, host GPU modes, or multiple simultaneous tonal bands are implemented: as documented, one Channel Groups Position selects one band at a time.
