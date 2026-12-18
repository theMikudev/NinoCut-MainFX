# Advanced Spill Suppressor

NinoCut MainFX effect `com.themikudev.mainfx.advanced_spill_suppressor`, ported from After Effects 27.0.1 -> Keying -> Advanced Spill Suppressor (catalog `fx-native-advanced-spill-suppressor`). Replaces the obsolete Spill Suppressor and is intended to be used after a keyer (and Key Cleaner).

## Behavior
The effect removes color spill from a foreground that has already been keyed; it does **not** change alpha. It unpremultiplies RGB (`C = RGB / alpha` when alpha > 0), performs closed-form despill, clamps to 0..1 and re-premultiplies by the original alpha.

### Method = Standard (automatic dominant key detection)
Adobe describes Standard as simpler, automatically detecting the dominant key color and requiring less user input. NinoCut detects the dominant channel of **Key Color** (ties: red, then green, then blue) and performs a primary-channel clamp:
- Red-dominant key: `R' = min(R, max(G, B))`
- Green-dominant key: `G' = min(G, max(R, B))`
- Blue-dominant key: `B' = min(B, max(R, G))`

Other channels and alpha are unchanged. This is fully automatic from Key Color, with no manual accuracy or suppression controls, matching the documented simplicity of Standard.

### Method = Ultra (Ultra Key-style chroma projection)
Adobe describes Ultra as based on the spill suppression of Premiere's Ultra Key. NinoCut models that as closed-form removal of the key-hue chroma component, using luma weights from **Color Space**:
- Rec.709: `wr = 0.2126, wg = 0.7152, wb = 0.0722`
- Rec.601: `wr = 0.299, wg = 0.587, wb = 0.114`

Steps per pixel:
1. `Y = wr*R + wg*G + wb*B`, opponent chroma `Cb = B - Y`, `Cr = R - Y`.
2. Key chroma `Kcb = Kb - Yk`, `Kcr = Kr - Yk`; length `L = hypot(Kcb, Kcr)`. A neutral key (`L <= 0.0001`) leaves the pixel unchanged.
3. Unit key direction `u = (Kcb/L, Kcr/L)`. Pixel chroma projection `proj = Pb*u_b + Pr*u_r`.
4. Remove positive spill: `Pb' = Pb - max(proj, 0)*u_b`, `Pr' = Pr - max(proj, 0)*u_r`.
5. Reconstruct `R' = Y + Pr'`, `B' = Y + Pb'`, `G' = (Y - wr*R' - wb*B') / wg`, clamp 0..1.

Luma and chroma perpendicular to the key hue are preserved. A fully spilled green pixel becomes neutral gray at its original luma; white and unrelated hues remain unchanged. For non-primary key colors, Ultra suppresses the spill hue accurately whereas Standard only clamps the dominant primary channel.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| method | enum | "Standard" | Standard, Ultra | Standard automatically detects the dominant key-color channel and clamps it (simpler, less input); Ultra uses closed-form Ultra Key-style chroma projection to suppress spill for arbitrary key colors. |
| key_color | color | "#00ff00" | color | Color treated as spill during despill (in AE this is linked to Keylight Screen Colour in the preset). Default green #00ff00; AE default not documented. |
| color_space | enum | "Rec.709" | Rec.709, Rec.601 | Luma/chroma coefficients used by the Ultra method (Rec.709 default; Rec.601 alternative). Standard ignores this setting. NinoCut implementation control for undocumented AE color-space handling. |

## Notes, defaults and limits
- Adobe's consulted documentation names only two controls: the spill-suppression method (exact UI label undocumented; here labeled **Spill Suppression Method**, options **Standard** and **Ultra**) and **Key Color** (linked by expression to Keylight's Screen Colour in Adobe's preset). It documents no numerical defaults, suppression strength, color-space handling or internal formula.
- NinoCut defaults: Method `Standard`, Key Color `#00ff00`, Color Space `Rec.709`. **Color Space** is a NinoCut implementation control selecting Rec.709 or Rec.601 opponent-chroma weights for Ultra because AE color-space behavior is undocumented; Standard ignores it.
- Standard corresponds to the automatic dominant key detection described by Adobe; Ultra's exact Premiere algorithm is not public, so the closed-form chroma projection above is a documented NinoCut approximation. There is no separate suppression slider in the documented Advanced Spill Suppressor controls.
- Single shader, no passes, constant cost per pixel; alpha preserved and RGB re-premultiplied.

## Presets
| Preset | Method | Key Color | Color Space |
| --- | --- | --- | --- |
| standard_green | Standard | #00ff00 | Rec.709 |
| standard_blue | Standard | #0000ff | Rec.709 |
| ultra_green | Ultra | #00ff00 | Rec.709 |
| ultra_blue | Ultra | #0000ff | Rec.709 |
| ultra_green_rec601 | Ultra | #00ff00 | Rec.601 |
| ultra_custom_cyan | Ultra | #00b7ff | Rec.709 |

## Build
`Build.exe --dir plugins\advanced_spill_suppressor --check --json` ; `Build.exe --dir plugins\advanced_spill_suppressor --json`.

License MIT. Original NinoCut DSL v3 implementation.
