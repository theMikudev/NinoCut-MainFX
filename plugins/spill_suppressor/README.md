# Spill Suppressor

NinoCut MainFX effect `com.themikudev.mainfx.spill_suppressor`, ported from After Effects 27.0.1 -> Keying / Obsolete -> Spill Suppressor (catalog `fx-native-spill-suppressor`).

## Behavior
Spill Suppressor removes traces of a key color from a foreground whose screen was already keyed out. It does **not** generate or modify alpha: it operates on straight RGB (`C = RGB / alpha`), clamps the result to 0..1, and re-premultiplies by the original alpha.

### Color Accuracy = Faster (primary-color clamp)
The dominant channel of **Color To Suppress** is selected (ties: red, then green, then blue). Only that primary channel is limited to the larger of the other two, which removes blue, green or red screen spill:
- Red key: `R' = clamp(R - S * max(R - max(G, B), 0), 0, 1)`
- Green key: `G' = clamp(G - S * max(G - max(R, B), 0), 0, 1)`
- Blue key: `B' = clamp(B - S * max(B - max(R, G), 0), 0, 1)`

`S = Suppression` (0..2). At `S = 1` the dominant channel is clamped exactly to `max(other two)`; `S = 0` is identity; `S > 1` over-suppresses toward 0. The other two channels are unchanged. This is the closed-form version of "Faster suppresses blue, green or red".

### Color Accuracy = Better (arbitrary-color chroma projection)
Works for any key color, including non-primary hues. With luma weights `(wr, wg, wb)` from **Color Space** (Rec.709: 0.2126/0.7152/0.0722; Rec.601: 0.299/0.587/0.114):
1. `Y = wr*R + wg*G + wb*B`, chroma `Cb = B - Y`, `Cr = R - Y`.
2. Key chroma: `Kcb = Kb - Yk`, `Kcr = Kr - Yk`, length `L = hypot(Kcb, Kcr)`. If `L <= 0.0001` (neutral key color) the pixel is left unchanged.
3. Pixel chroma projected on the unit key-chroma direction `u = (Kcb/L, Kcr/L)`: `proj = Pb*u_b + Pr*u_r`.
4. Remove positive spill: `rem = max(proj, 0) * S`; `Pb' = Pb - rem*u_b`, `Pr' = Pr - rem*u_r`.
5. Reconstruct `R' = Y + Pr'`, `B' = Y + Pb'`, `G' = (Y - wr*R' - wb*B') / wg`, then clamp to 0..1.

Luma `Y` and chroma orthogonal to the key hue are preserved; only the component pointing along the key hue is reduced. A green screen pixel becomes neutral gray at the same luma with `S = 1`, while white and unrelated hues are untouched. Chroma components are unscaled opponent differences; scaling cancels in normalization.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| color_to_suppress | color | "#00ff00" | color | Screen/key color treated as spill (also called the Key Color swatch). Default green #00ff00; AE default is not documented. |
| color_accuracy | enum | "Faster" | Faster, Better | Faster suppresses the dominant primary channel (red, green or blue) by clamping it to the larger of the other two channels; Better suppresses arbitrary key colors using luma/chroma projection in the selected Color Space. |
| suppression | float | 1 | 0..2 (x) | Spill removal strength: 0 leaves pixels unchanged, 1 removes the detected spill fully, values above 1 over-suppress (clamped to 0..1 RGB). |
| color_space | enum | "Rec.709" | Rec.709, Rec.601 | Luma/chroma coefficients used by the Better algorithm (Rec.709 default; Rec.601 alternative). Faster ignores this setting. NinoCut implementation control because AE does not document color-space handling. |

## Notes, defaults and limits
- Adobe documents the controls (Color To Suppress / Key Color swatch, Color Accuracy Faster/Better, Suppression) without numeric defaults, ranges, formulas or color-space handling. NinoCut defaults: Color To Suppress `#00ff00`, Color Accuracy `Faster`, Suppression `1.0`, Color Space `Rec.709`; Suppression accepts 0..2.
- **Color Space** is a NinoCut implementation control (Rec.709 or Rec.601 luma weights for Better) because AE color-space behavior is undocumented; Faster ignores it.
- Closed-form per pixel, single shader, no passes, no color analysis pass; "Better may require more careful color analysis in AE" is approximated by the closed-form chroma projection above.
- Alpha is unchanged and RGB is re-premultiplied; if alpha is 0 straight RGB is treated as 0.
- The obsolete stand-alone "Key Color" swatch and "Color To Suppress" eyedropper select the same color in AE, represented here by the single `color_to_suppress` parameter.

## Presets
| Preset | Settings |
| --- | --- |
| green_screen_faster | #00ff00, Faster, 1.0, Rec.709 |
| blue_screen_faster | #0000ff, Faster, 1.0, Rec.709 |
| red_screen_faster | #ff0000, Faster, 1.0, Rec.709 |
| green_screen_better | #00ff00, Better, 1.0, Rec.709 |
| custom_cyan_better | #00b7ff, Better, 1.0, Rec.601 |
| strong_suppression | #00ff00, Better, 1.5, Rec.709 |

## Build
`Build.exe --dir plugins\spill_suppressor --check --json` ; `Build.exe --dir plugins\spill_suppressor --json`.

License MIT. Original NinoCut DSL v3 implementation.
