---
name: mainfx-sapphire-streaks
description: mainfx-sapphire-streaks usage notes for the NinoCut MainFX suite.
---

# Streaks

Clean-room NinoCut effect `com.themikudev.mainfx.sapphire_streaks` (Light Beams) motion-blurs bright source regions into light streaks along a From→To spatial transform path.

## When to use

- Radial light bursts / zoom flares from highlights: default From Z 1 → To Z 0.8.
- Directional motion/directional beams: From Z = To Z, `from_shift` and `to_shift` set start/end offsets in frame fractions.
- Rotating/arcing swirls: `from_rotate` and `to_rotate` differ.
- Selective streaks from highlights only: raise `threshold` (e.g. 0.8) and lower `threshold_add_color` influence; `mix_source_brights` 0 replaces highlights with beams, 1 keeps them.
- Restrict/remove streaks with `--effect-input matte=<png>` (matte scales source before thresholding; `invert_matte` flips).

## Key controls

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| center | vec2 | [0,0] | [0,0] | Center of rotation and zooming, in screen coordinates relative to the frame center, expressed as fractions of frame width (x) and height (y). [0,0] = exact frame center; with zero shifts this is the beam origin. |
| from_z_dist | float | 1 | 0.001..100 | Z distance of the From transformation. Larger Z samples a smaller radius (zooms the transformed copy out); smaller Z zooms in. With zero shifts, From 1 → To 0.8 traces radial streaks outward from each bright source. |
| from_rotate | float | 0 | -360..360 | Rotation angle of the From transformation in degrees about Center. Default 0. |
| from_shift | vec2 | [0,0] | [0,0] | Horizontal and vertical translation of the From transformation in fractions of frame width/height. Non-zero values give directional streaks; Center becomes less meaningful when shifts are non-zero. |
| to_z_dist | float | 0.8 | 0.001..100 | Z distance of the To transformation. Default 0.8 against From Z 1 gives a radial zoom smear; set To Z Dist equal to From for pure translate/rotate streaks. |
| to_rotate | float | 0 | -360..360 | Rotation angle of the To transformation in degrees about Center. Default 0. |
| to_shift | vec2 | [0,0] | [0,0] | Horizontal and vertical translation of the To transformation in fractions of frame width/height. For example [0.2,0] with From Z = To Z = 1 produces horizontal light streaks. |
| exposure_bias | float | 0 | 0..1 | Variable exposure along the path from From to To: 0 concentrates exposure at the From end, 0.5 weights all taps evenly, 1 concentrates exposure at the To end. Default 0. |
| streaks_brightness | float | 1 | 0..100 | Scales the brightness of the generated streak light. Default 1; range 0 or greater (slider cap 100). |
| threshold | float | 0.5 | 0..10 | Luminance threshold above which source regions generate streaks: only energy above threshold contributes. 0 streaks every non-black area; 0.9 only the brightest spots. Default 0.5. |
| threshold_add_color | color | "#000000" | "#000000" | Per-channel color added to the luminance threshold weighted by pixel RGB, reducing streaks from areas containing that color (e.g. red [1,0,0] raises the threshold on red pixels). Default black = no effect. |
| mix_source_darks | float | 1 | 0..1 | Scales and adds the dark non-streaked component of the source (source minus thresholded bright component) to the result. 1 keeps all source darks; 0 removes them. Default 1. |
| mix_source_brights | float | 0 | 0..1 | Scales and adds the original bright component that generated the streaks. 0 = bright source is replaced by streaks only (default); 1 = keep bright source as well. |
| result_brightness | float | 1 | 0..100 | Scales the brightness of the combined result after Add/Screen. Default 1; range 0 or greater (slider cap 100). |
| combine | enum | "Add" | Add, Screen | How streak light is combined with the source base: Add simply adds (base + streaks); Screen uses base + streaks - base*streaks to avoid overly bright clipping. Default Add. |
| wrap | enum | "No" | No, Tile, Reflect | How transformed streak taps outside the source frame are read: No gives black beyond borders, Tile repeats the frame, Reflect mirrors it (mirror usually hides edges best). Default No. |
| streaks_res | enum | "Full" | Full, Half, Quarter | Streak sampling quality: Full = 8 path taps, Half = 4 taps, Quarter = 4 taps. The unstreaked source mix always stays at full resolution. Default Full. |
| subpixel | bool | true | true | Use bilinear taps along the transform path; off uses nearest-neighbor taps (faster, blockier). Default on. |
| affect_alpha | float | 1 | 0..10 | Scales how much streak brightness (max RGB of generated streak light) contributes to output alpha, screened together with the source alpha. 0 keeps source alpha only. Default 1. |
| matte_type | enum | "Color" | Luma, Color, Alpha | undefined |
| blur_matte | float | 0 | 0..200 | Softens the optional matte with a capped 4-tap box at offsets (+-r, +-r) before use. 0 disables. Ignored when no matte input is supplied. |
| invert_matte | bool | false | false | Inverts the matte factors (Luma/Alpha: 1-v, Color: 1-channel) so streaks are removed where the matte is white and kept where it is black. Ignored when no matte is supplied. |
| opacity | enum | "Normal" | All Opaque, Normal, As Premult | undefined |
| show_center | bool | true | true | After Effects on-screen widget toggle stored for manifest compatibility; no pixel effect in NinoCut. |
| show_from_transfm | bool | true | true | After Effects on-screen widget toggle stored for manifest compatibility; no pixel effect in NinoCut. |
| show_to_transform | bool | true | true | After Effects on-screen widget toggle stored for manifest compatibility; no pixel effect in NinoCut. |
| show_from_shift | bool | false | false | After Effects on-screen widget toggle stored for manifest compatibility; no pixel effect in NinoCut. |
| show_to_shift | bool | false | false | After Effects on-screen widget toggle stored for manifest compatibility; no pixel effect in NinoCut. |

## Presets

- `default_radiation`: Documented defaults: radial streak smear from From Z 1 to To Z 0.8, threshold 0.5, Add, 8 taps.
- `horizon_smear`: Horizontal light trails: equal Z distances and a rightward To Shift. Works like directional exposure streaks.
- `zoom_burst`: Aggressive inward zoom smear with a lower threshold and brighter streaks for beams bursting out of highlights.
- `linear_beam`: Diagonal soft beams: translate from lower-left toward upper-right with Screen combine and equal path weights.
- `twirl_nebula`: Rotational arc streaks: 32° rotation plus slight zoom between From and To.
- `screen_soft`: Gentle screen-blended highlight glow for over-bright footage; keeps bright source mix.
- `fast_preview`: Low-cost 6-tap quarter-resolution streaks with nearest sampling for quick previews.
- `bright_stars_only`: Only near-white highlights streak: high threshold 0.85, bright source removed, additive beams.

## Examples

- Default radial beams: `--effect-plugin com.themikudev.mainfx.sapphire_streaks --effect-preset default_radiation`
- Horizontal trails: `horizon_smear`; diagonal soft beams: `linear_beam`; circular arcs: `twirl_nebula`
- Fast preview: `streaks_res` Quarter + `subpixel` false (6 nearest taps)
- Matte: add `--effect-input matte=matte.png`; choose `matte_type` Color/Luma/Alpha, optional `blur_matte`, `invert_matte`

## Clean-room notes and fuel

Path formula, soft threshold, exposure weights, tap counts 8/6/4 and Color-matte handling are clean-room approximations (see README). `center`, `from_shift`, `to_shift` are frame fractions; `streaks_res` reduces taps instead of separate buffers. One pass, 8 taps default (64 reads/pixel), 6 at Quarter; matte adds 4 reads/tap. Fuel is far below the 200M/frame budget and 64x64-safe. Output RGBA8, same dimensions. Show widget toggles are stored no-ops.

- Fuel note: streak taps capped to 8/6/4 by resolution (Full/Half/Quarter) instead of 16/10/6 so all Full presets pass the 64x64 SDK 1.8.0 budget; verified default + all presets pass at 64x64 on CLI 1.8.0.
