# BCC+ Split Tone

NinoCut MainFX effect `com.themikudev.mainfx.bcc_split_tone` — clean-room v3 implementation of **BCC+ Split Tone** (Boris FX Continuum 2027, category *BCC Grads and Tints*).

Separately tints shadows, midtones and highlights. Each tonal group has its own opacity, colour, brightness position and range, plus diagnostic views and shared highlight preservation, exposure compensation and mix controls. Built only from public documentation; no vendor code was used.

## Documentation mapping

| Documented control / group | Implementation |
| --- | --- |
| View (Output / Shadows / Midtones / Highlights) | `view`: Output renders the split-toned image; the other modes show the selected tonal band matte scaled by its opacity. |
| Shadows / Midtones / Highlights → Opacity | `shadows_opacity`, `midtones_opacity`, `highlights_opacity` 0..100%. |
| Shadows / Midtones / Highlights → Color | `shadows_color`, `midtones_color`, `highlights_color`; straight RGB colours, luminance-normalised onto the source luma. |
| Shadows / Midtones / Highlights → Position | `*_position` 0..100% = centre of each tonal band in source brightness (0 = black, 50 = midtones, 100 = white). |
| Shadows / Midtones / Highlights → Range | `*_range` 0..100% = half-width of each band around Position (100 maps to 0.5 luma); higher values include more of the image. |
| Preserve Highlights | `preserve_highlights` 0..100%; reduces tint weight on bright pixels. |
| Exposure Compensation | `exposure_compensation` -4..4 stops; gain 2^stops applied to the tinted result before mixing. |
| Mix with Original | `mix_with_original` 0..100%; 0 = filtered, 100 = original. |
| GPU Rendering | `gpu_rendering` compatibility enum; NinoCut always computes in f32, so it has no visual effect. |

Boris FX documents the control names and modes but not numeric defaults, ranges or internal formulas. Defaults, bounds, presets and formulas below are clean-room choices. Mocha/Pixel Chooser masks, Compare Mode, FX Editor preset management and host GPU/colour-management controls are omitted.

## Formulas (clean-room)

1. **Source brightness.** Straight source RGB -> Rec.709 luma `Y = 0.2126*R + 0.7152*G + 0.0722*B` clamped 0..1.
2. **Tonal bands.** For each group with `p = position/100` and `h = max(range/100 * 0.5, 0.0001)`: `band = 1 - smoothstep(0, h, |Y - p|)`. Thus Position selects the tonal values and Range expands the selected interval smoothly; `range = 0` gives a vanishingly narrow selection at Position.
3. **Tint strength.** `k_i = band_i * opacity_i`, `ksum = k_s + k_m + k_h`.
4. **Luminance-normalised tint colours.** For each tint colour `C` with luma `L_C`: `T_i = clamp(C_i * Y / max(L_C, 0.05), 0, 1)`. This keeps source brightness while adopting the band's hue, and naturally leaves pure black black.
5. **Combined target.** `target = (k_s*T_s + k_m*T_m + k_h*T_h) / max(ksum, 0.000001)`.
6. **Exposure compensation.** `filtered = clamp(target * 2^exposure_compensation, 0, 1)`.
7. **Highlight protection and output.** `hp = 1 - preserve_highlights/100 * smoothstep(0.5, 1.0, Y)`; `w = clamp(ksum, 0, 1) * hp * (1 - mix_with_original/100)`; `out = mix(src, filtered, w)` per channel on straight RGB, then re-premultiplied by source alpha.
8. **Diagnostic views.** Shadows/Midtones/Highlights output `clamp(band_i * opacity_i, 0, 1)` in grey, multiplied by source alpha; Mix with Original is not applied to diagnostic views.

## Alpha and colour handling

Input/output are premultiplied RGBA8. RGB is unpremultiplied when alpha > 1e-6, clamped to 0..1, processed on straight RGB and re-premultiplied by unchanged alpha. Fully transparent pixels output RGB 0. Colour parameters are clamped 0..1; any alpha component is ignored.

## Caps, approximations and performance

- Single `shader` pass, zero texture taps, constant per-pixel work. Output has a neutral early-out when all three opacities are zero or Mix with Original is 100%.
- **Position and Range** semantics are clean-room interpretations of "selects the values to be adjusted" and "higher values include more of the image": Position is the band centre in luma and Range sets a smooth half-width. The true vendor selection shape is unpublished.
- Tint application uses luma-preserving colour substitution; the vendor's exact blending maths and default colours are unpublished.
- Preserve Highlights uses a smoothstep protection band over Rec.709 luma 0.5..1.0; Exposure Compensation is a linear-stop gain `2^stops`.
- No Mocha/Pixel Chooser, Compare Mode or host GPU toggles.

## Parameters

| Name | Type | Default | Range / options | Description |
| --- | --- | --- | --- | --- |
| view | enum | "Output" | Output, Shadows, Midtones, Highlights | Output shows the split-toned image; Shadows, Midtones and Highlights are diagnostic matte views of the selected tonal band scaled by its opacity (white = fully selected). |
| shadows_opacity | float | 50 | 0..100 (percent) | Strength of the shadow tint colour; 0 disables the shadow tint. |
| shadows_color | color | "#2a6f97" | colour | Tint colour applied to the shadow band (clean-room default cool blue). |
| shadows_position | float | 15 | 0..100 (percent) | Source brightness at the centre of the shadow band; lower values target deeper shadows. 0 = black, 50 = midtones, 100 = white. |
| shadows_range | float | 40 | 0..100 (percent) | Half-width of the shadow selection around Position (100 = 0.5 luma). Higher values include more of the image as shadows. |
| midtones_opacity | float | 25 | 0..100 (percent) | Strength of the midtone tint colour; 0 disables the midtone tint. |
| midtones_color | color | "#c49a6c" | colour | Tint colour applied to the midtone band (clean-room default warm beige). |
| midtones_position | float | 50 | 0..100 (percent) | Source brightness at the centre of the midtone band. 0 = black, 50 = midtones, 100 = white. |
| midtones_range | float | 45 | 0..100 (percent) | Half-width of the midtone selection around Position (100 = 0.5 luma). Higher values include more of the image as midtones. |
| highlights_opacity | float | 50 | 0..100 (percent) | Strength of the highlight tint colour; 0 disables the highlight tint. |
| highlights_color | color | "#ffd6a0" | colour | Tint colour applied to the highlight band (clean-room default warm cream). |
| highlights_position | float | 82 | 0..100 (percent) | Source brightness at the centre of the highlight band. 0 = black, 50 = midtones, 100 = white. |
| highlights_range | float | 40 | 0..100 (percent) | Half-width of the highlight selection around Position (100 = 0.5 luma). Higher values include more of the image as highlights. |
| preserve_highlights | float | 30 | 0..100 (percent) | Reduces the tint weight on bright pixels over Rec.709 luma 0.5..1.0 so white areas stay white. |
| exposure_compensation | float | 0 | -4..4 (stops) | Brightens (positive) or darkens (negative) the tinted result to add back brightness lost through tinting; applied before Mix with Original. |
| mix_with_original | float | 0 | 0..100 (percent) | Blends the filtered result back toward the original source; 0 = fully split-toned, 100 = original. |
| gpu_rendering | enum | "Default" | Default, 16 Bit Float, 32 Bit Float, Disabled | Documented Continuum GPU Rendering menu kept for control parity; NinoCut always computes in f32, so it does not change output. |

## Presets

| Preset | Description |
| --- | --- |
| classic_teal_orange | Teal-blue shadows, warm neutral midtones and golden highlights with gentle exposure compensation. |
| sepia_split | Warm sepia toning with brown shadows, amber midtones and cream highlights. |
| cold_cinema | Deep blue shadows, cool slate midtones and warm cream highlights for a cinematic split. |
| golden_hour | Violet shadows, terracotta midtones and rich golden highlights. |
| matte_pastel | Soft pastel split with muted blue shadows, dusty rose midtones and creamy highlights blended 15% with original. |
| muted_green_shadows | Muted forest-green shadows with a light warm highlight tint and almost neutral midtones. |
| shadows_matte_view | Diagnostic Shadows view showing the selected shadow band matte for positioning. |
| highlights_matte_view | Diagnostic Highlights view showing the selected highlight band matte for positioning. |

## Build

```pwsh
& 'D:/fx/ninocut-sdk-v1.8.0/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/bcc_split_tone' --check --json
& 'D:/fx/ninocut-sdk-v1.8.0/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/bcc_split_tone' --out 'D:/fx/ninocut-fx-test/wave2/bcc_split_tone/plugin.wasm' --json
```

## Sources (public documentation)

- https://borisfx.com/documentation/continuum/bcc-split-tone/
- https://borisfx.com/documentation/continuum/bcc-effects-list/
- https://borisfx.com/documentation/continuum/bcc-common-controls/

License: MIT. BCC and Continuum are trademarks of Boris FX; this is an independent clean-room implementation.
