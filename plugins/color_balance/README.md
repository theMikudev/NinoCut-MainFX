# Color Balance

NinoCut MainFX effect `com.themikudev.mainfx.color_balance` (After Effects 27.0.1 **Color Balance**, Color Correction).

## Behavior
Color Balance shifts the amount of red, green and blue in the shadows, midtones and highlights of an image, with an optional Preserve Luminosity control. This is the RGB tonal-range Color Balance effect (not Color Balance (HLS), which exists separately as `color_balance_hls`).

For each pixel, straight (unpremultiplied, clamped 0..1) RGB is processed:

1. Tonal weights from HSL lightness `L = 0.5 * (max(r,g,b) + min(r,g,b))`:
   - `w_shadow = 1 - smoothstep(0, 0.5, L)`
   - `w_highlight = smoothstep(0.5, 1.0, L)`
   - `w_mid = 1 - w_shadow - w_highlight`
   The three weights form a smooth partition of unity: w_s = 1 at black, w_m = 1 at 0.5 gray, w_h = 1 at white, with 50/50 blends at L = 0.25 and 0.75.
2. Per-channel additive shift (sliders in -100..100):
   - `dR = (shadow_red * w_shadow + midtone_red * w_mid + highlight_red * w_highlight) / 100` (same for G and B)
   - `r1 = clamp(r + dR, 0, 1)` etc.
3. Preserve Luminosity (default on): compute `L_out = 0.5 * (max(r1,g1,b1) + min(r1,g1,b1))` and scale all three channels by `k = L_in / L_out` (0 if L_out is 0), then clamp to 0..1. This restores the original HSL lightness while keeping the new hue/chroma proportions. Pure black stays black.
4. Alpha is preserved; RGB is re-premultiplied by the unchanged alpha.

With Preserve Luminosity off the clamped shifted channels are output directly.

## NinoCut choices (Adobe does not document these)
- Adobe documents only the existence of shadow/midtone/highlight red/green/blue adjustments and the optional Preserve Luminosity control, without control names, defaults, ranges, formula, or whether Preserve Luminosity is on by default. NinoCut uses the After Effects-style control labels (Shadow/Midtones/Highlight Red/Green/Blue Balance), range -100..100, default 0 for all sliders, and `preserve_luminosity` default **true** (matching the classic Photoshop default).
- The smoothstep tonal masks and additive shift formula above are NinoCut's own closed-form model, not a pixel-exact clone of AE internals.
- Preserve Luminosity preserves HSL lightness by multiplicative rescaling, not CIE Y or Rec.709 luma, and it is applied after clamping the shifted channels; therefore a pure black pixel stays black even with positive shadow shifts.
- Working space is straight RGB clamped 0..1; output is RGBA8 premultiplied (final clamp by the host). 8-bpc source only.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| shadow_red | float | 0 | -100..100 | Red shift applied to shadow tones. |
| shadow_green | float | 0 | -100..100 | Green shift applied to shadow tones. |
| shadow_blue | float | 0 | -100..100 | Blue shift applied to shadow tones. |
| midtone_red | float | 0 | -100..100 | Red shift applied to midtone tones. |
| midtone_green | float | 0 | -100..100 | Green shift applied to midtone tones. |
| midtone_blue | float | 0 | -100..100 | Blue shift applied to midtone tones. |
| highlight_red | float | 0 | -100..100 | Red shift applied to highlight tones. |
| highlight_green | float | 0 | -100..100 | Green shift applied to highlight tones. |
| highlight_blue | float | 0 | -100..100 | Blue shift applied to highlight tones. |
| preserve_luminosity | bool | true | bool | When enabled, rescales the balanced RGB so the HSL lightness of each pixel matches the input lightness. |

## Presets
| Preset | Description |
| --- | --- |
| `warm_midtones` | Red up / blue down in midtones. |
| `cool_shadows` | Cool blue-cyan shadows. |
| `warm_highlights` | Golden highlights. |
| `teal_orange` | Teal shadows, orange highlights. |
| `cross_process` | Cool shadows with warm highlights. |

## Notes and limitations
- Per pixel, closed-form, no loops or buffers; negligible fuel use.
- All nine balance sliders are animatable floats; `preserve_luminosity` is a static bool (not keyframable).
- Alpha is never modified.
