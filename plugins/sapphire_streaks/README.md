# Streaks

Clean-room NinoCut MainFX v3 effect `com.themikudev.mainfx.sapphire_streaks` - a single-shader remake of the documented Boris FX Sapphire 2027 **Streaks** effect (Light Beams), implemented from public documentation summaries and parameter descriptions only. No vendor code, binaries or presets were used.

- Plugin id: `com.themikudev.mainfx.sapphire_streaks`
- Output: `rgba8`, dimensions `same`
- Inputs: implicit `source` and optional matte `matte` (`--effect-input matte=<png>`)

## Behavior

Motion-blurs bright regions of the source, turning them into streaks between the From and To transformations. The transformations are spatial (not temporal): each output pixel integrates source samples along a path whose zoom (`From/To Z Dist`), rotation (`From/To Rotate`) and translation (`From/To Shift`) interpolate around `Center`. With defaults (From Z 1, To Z 0.8, zero shift/rotation) highlights smear radially outward into soft zoom beams. Using equal Z distances and different From/To Shifts yields directional streaks; differing rotations yields arcs. Threshold controls which pixels feed the streaks, Mix Source Darks/Brights restores source components, and Add/Screen combines streak light with that base.

### Clean-room math (exact for this plugin)

1. **Working color / Opacity** - Normal unpremultiplies source RGBA to straight RGB and re-premultiplies the output by final alpha; All Opaque uses stored RGB as opaque with alpha 1; As Premult processes stored premultiplied RGB directly.
2. **Transform path** - `c = ((W-1)/2 + center.x·W, (H-1)/2 + center.y·H)`; for tap `t = k/(T-1)` in [0,1], `z = mix(from_z, to_z, t)`, `rot = radians(mix(from_rot, to_rot, t))`, `shift = (mix(from_shift.x,to_shift.x,t)·W, mix(from_shift.y,to_shift.y,t)·H)`. Output-relative `p = (x-cx, y-cy)`, source offset `a = (p - shift)·z`, rotated back `q = c + R(-rot)·a`. `z` is clamped ≥ 0.001; larger `z` samples closer to Center (zoom out), smaller `z` samples farther out (zoomed-in copy smears outward from bright sources).
3. **Taps** - Full = 8, Half = 10, Quarter = 4 taps. `Subpixel` selects bilinear (1) vs nearest (0) sampling. `Wrap`: No = black outside source bounds, Tile = repeat, Reflect = mirror.
4. **Matte** (only when a `matte` input is available) - sampled at each tap (4-tap box when `blur_matte > 0.02`) and converted to per-channel factors: Luma = Rec.709 luma of straight matte RGB (scalar), Alpha = matte alpha (scalar), Color = matte stored RGB (per channel). `invert_matte` maps each factor to `1-f`. The sampled source RGB is multiplied by the factors before thresholding, matching the documented "source is scaled by matte before streaked areas are determined".
5. **Soft threshold** - for scaled tap color `s`: `L = luma(s)`, `thr = Threshold + s.r·AddColor.r + s.g·AddColor.g + s.b·AddColor.b`, `gate = clamp(L - thr, 0, 1) / max(L, 1e-5)`, bright contribution = `s·gate`. Threshold 0 lets every non-black pixel streak; larger values isolate highlights. `Threshold Add Color` raises the threshold for pixels containing that color.
6. **Exposure bias** - tap weight `w = mix(1-t, t, Exposure Bias) + 0.02`; 0 weights the From end, 0.5 all taps equally, 1 the To end. Accumulated streak color = `Σ w·bright_t / Σ w`.
7. **Source mixes** - at the original pixel, `bright0 = s0·gate0`, `dark0 = max(s0 - bright0, 0)` from the unmatted working source. Base = `dark0·Mix Source Darks + bright0·Mix Source Brights`.
8. **Combine** - `streak = accumulated·Streaks Brightness`; Add: `out = base + streak`; Screen: `out = base + streak - base·streak`; then `out *= Result Brightness`.
9. **Alpha** - `a_extra = clamp(max(streak RGB)·Affect Alpha, 0, 1)`; `outA = All Opaque ? 1 : clamp(srcA + a_extra·(1-srcA), 0, 1)`. Normal premultiplies `out` by `outA`; All Opaque/As Premult leave RGB un-premultiplied.

## Parameters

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

## Inputs

- `source` (implicit): RGBA8 premultiplied frame.
- `matte` (optional, `role: matte`): scales the source before thresholding streaks per `matte_type`, `blur_matte`, `invert_matte`. Without a matte input, scaling is 1.

## Clean-room approximations and notes

- Public documentation lists controls and behavior but not the internal transform formula or integration kernel. The path equation, soft threshold gate, exposure weighting (`+0.02` floor), 8/6/4 tap counts and Color-matte stored-RGB interpretation are clean-room choices that reproduce the documented defaults and controls.
- `Streaks Res` Half/Quarter reduce tap count instead of rendering a separate lower-resolution buffer; results are close to full-res sampling with fewer taps. `Subpixel` off uses nearest taps. The unstreaked source mix is always full resolution.
- `Center` and `From/To Shift` are fractions of frame width (x) and height (y); Center default [0,0] is the frame center. `From Rotate` / `To Rotate` are linear degrees.
- Blur Matte uses a compact 4-tap box (cap 200 px). Show Center / From / To widget toggles are stored no-ops for After Effects hosts. Mocha, host preset browser and native motion blur are not implemented. Presets are clean-room NinoCut presets.
- Threshold Add Color weights the threshold by scaled tap RGB (dot product), a clean-room interpretation of raising the threshold on a specific color.

## Fuel

Single shader pass. Defaults: 8 taps × 4 source channel reads = 64 bilinear reads per pixel, far under the SDK 1.8.0 budget `min(2e9, 2e8 + width·height·1024)`. Quarter resolution uses 4 taps (24 reads). A supplied matte adds 4 reads per tap (8 more when `blur_matte` > 0.02). Safe for 64x64 and HD frames.

- Fuel note: streak taps capped to 8/6/4 by resolution (Full/Half/Quarter) instead of 16/10/6 so all Full presets pass the 64x64 SDK 1.8.0 budget; verified default + all presets pass at 64x64 on CLI 1.8.0.
