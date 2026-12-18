# BCC Color Balance

NinoCut MainFX clean-room effect `com.themikudev.mainfx.bcc_color_balance` (catalog `fx-bcc-bcc-color-and-tone-bcc-color-balance`), a reimplementation of the **BCC Color Balance** filter in Boris FX Continuum 2027, category **BCC Color and Tone**.

This is an independent clean-room remake based only on public research documentation (`research/parts/third_continuum.md` and the official Boris FX BCC Color Balance page in `research/docs/bcc/bcc-color-balance.md`). It copies no vendor source, binaries, or assets and is not affiliated with or endorsed by Boris FX. Product names are used only to describe compatibility intent.

## Documented behavior
The public documentation describes a photographic RGB color-balance filter with independent **Red Balance**, **Green Balance**, and **Blue Balance** adjustments and a **Type** menu with three modes:

- **Photo Positive** — simulates color correction on a positive-imaging device such as a video camera. Brighter pixels are affected more than darker pixels, and pixels whose channel is completely off (0) are not affected at all. Intended for correcting the lighter parts of an image.
- **Photo Negative** — simulates color correction on a negative-imaging device such as an enlarger. Darker pixels are affected more than brighter pixels, and pixels whose channel is completely on (255) are not affected at all. Intended for correcting the darker parts of an image.
- **Linear** — applies the correction equally to all pixels.

**Mix with Original** blends the filtered result with the unfiltered source: 0 = full filtered result, 100 = original image.

## Clean-room formula
Boris FX documentation does not publish numeric defaults, slider ranges, or internal formulas. This plugin uses the following closed-form model, chosen to satisfy every documented property:

1. Unpremultiply and clamp input RGB to straight display-referred values `c` in 0..1 (R, G, B independently).
2. Convert each balance slider from -100..100 into a symmetric relative gain:
   `g_c = 2 ^ (balance_c / 100)` (range 0.5 at -100, 1 at 0, 2 at +100).
3. Choose a per-channel tonal weight `w_c`:
   - **Linear:** `w_c = 1`
   - **Photo Positive:** `w_c = c`
   - **Photo Negative:** `w_c = 1 - c`
4. Effective multiplier and filtered channel:
   `m_c = 1 + (g_c - 1) * w_c`, `f_c = clamp(c * m_c, 0, 1)`.
5. Mix with original:
   `k = mix_with_original / 100`, `o_c = f_c * (1 - k) + c * k`.
6. Re-premultiply by unchanged alpha: output `rgb = o * a`, `a = a`.

Properties of this model:

- At the default balances (0, 0, 0), `g_c = 1` and every Type is an exact identity.
- **Linear:** every non-clipped pixel gets the same relative gain `g_c`.
- **Photo Positive:** a zero channel is exactly unchanged (weight 0), and the correction grows with the channel's brightness; at 1 it equals the Linear gain.
- **Photo Negative:** a full 1.0 channel is exactly unchanged (weight 0), and the relative correction is strongest in dark values. Because the adjustment is multiplicative, an exactly zero channel also stays zero; this is a clean-room limitation of a pure gain model, not a claim about vendor internals.
- Positive balances boost the selected channel; negative balances reduce it. Results are clamped to 0..1 in RGBA8 output.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| type | enum | "Photo Positive" | Photo Positive, Photo Negative, Linear | Balance mode: Photo Positive weights brighter values more (0 is unaffected), Photo Negative weights darker values more (255 is unaffected), Linear applies the same relative gain to every pixel. |
| red_balance | float | 0 | -100..100 (percent) | Relative intensity adjustment for the red channel. Positive boosts red, negative reduces it; 0 is neutral. |
| green_balance | float | 0 | -100..100 (percent) | Relative intensity adjustment for the green channel. Positive boosts green, negative reduces it; 0 is neutral. |
| blue_balance | float | 0 | -100..100 (percent) | Relative intensity adjustment for the blue channel. Positive boosts blue, negative reduces it; 0 is neutral. |
| mix_with_original | float | 0 | 0..100 (percent) | Blends the filtered image back toward the original source. 0 = full filtered result, 100 = original source. |

All three balance sliders and Mix with Original are animatable floats. `type` is a static enum.

## Presets
| Preset | Description |
| --- | --- |
| `warm_positive` | Warm brighter tones in Photo Positive mode: red +24, green +6, blue -22. |
| `cool_shadows` | Cool darker tones in Photo Negative mode: red -18, green +3, blue +26. |
| `linear_warm` | Even linear warm cast: red +16, green +3, blue -14. |
| `portrait_balance` | Gentle Photo Positive warmth: red +8, green +4, blue -7. |
| `tungsten_fix` | Linear correction for a cool cast: red +28, green +6, blue -30. |
| `half_mix_positive` | Strong Photo Positive red/blue split mixed 50% with original. |

Preset values are NinoCut choices; the consulted vendor documentation does not list factory preset parameter values.

## Alpha and color handling
- RGB is processed as straight (unpremultiplied) display-referred values, clamped 0..1. Alpha is never changed.
- Output RGB is re-premultiplied by alpha before writing RGBA8, matching NinoCut's premultiplied input/output contract.
- Fully transparent pixels stay transparent.

## Limits, defaults, and approximations
- Clean-room defaults: `type` = **Photo Positive** (first documented mode), all balances = 0, `mix_with_original` = 0. Balances use -100..100 percent (gain 0.5x..2x); Mix with Original uses 0..100 percent (0 = filtered, 100 = original).
- Per-pixel closed-form shader: zero texture taps, zero loops, zero buffers, zero extra inputs. Fuel cost is negligible and independent of image size; all preset and default renders pass at 64x64 within the 200M fuel budget.
- No Mocha/Pixel Chooser masks, Mocha tracker, host GPU rendering modes, or Compare Mode split-screen UI are implemented; the effect is a deterministic per-pixel RGBA8 WASM shader.
- Formula, defaults, slider ranges, and preset values are NinoCut clean-room choices because vendor internals and numeric UI values are undocumented in the consulted public sources.
