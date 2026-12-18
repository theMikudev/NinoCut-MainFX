# Minimax

NinoCut MainFX effect `com.themikudev.mainfx.minimax` (After Effects 27.0.1 Channel, catalog `fx-native-minimax`).

Minimax assigns each channel of a pixel (R, G, B and A independently, premultiplied RGBA) the minimum or maximum value found within a radius along the chosen axis. With **Minimum**, bright areas shrink and dark areas grow; with **Maximum**, bright areas grow and dark areas shrink. This is commonly used to erode or dilate mattes.

## After Effects reference
After Effects 27.0.1 -> Channel -> Minimax (catalog `fx-native-minimax`). Adobe documents Operation (Minimum, Maximum, Minimum Then Maximum, Maximum Then Minimum), Direction (Horizontal & Vertical documented; other axis options are not enumerated in the consulted source) and Radius (example value 1; full range and defaults not documented). The operation is applied per channel and scans along the chosen axis within the radius; Minimum Then Maximum performs Minimum then Maximum, Maximum Then Minimum performs Maximum then Minimum.

## NinoCut implementation and formulas
- **Operation**: Minimum and Maximum each run a horizontal and/or vertical min/max pass. Sequential modes chain the two operations (4 axis passes for Horizontal & Vertical, 2 for a single axis).
- **Direction**: `Horizontal & Vertical` scans horizontally then vertically (separable box neighborhood); `Horizontal` restricts to horizontal passes; `Vertical` restricts to vertical passes.
- **Radius / sampling cap**: NinoCut caps radius at **0..10** (integer, default **1**; Adobe does not document a range or default). Each axis pass samples `k = -ceil(radius/st) .. +ceil(radius/st)` along the chosen axis with bilinear taps at `x + k*st, y` or `x, y + k*st`; out-of-frame taps are skipped (clamping would only repeat an in-frame edge tap already included). **Single operations** (Minimum, Maximum) use `st = max(1, radius/4)` -> at most **9 taps per axis pass** (4 per side plus center), so Horizontal & Vertical uses at most **18 taps per channel per pixel** (9 taps per axis x 2 axes). **Sequential operations** (Minimum Then Maximum, Maximum Then Minimum) use `st = max(1, radius/2)` in stage 1 and stage 2 -> at most **5 taps per axis pass**, so Horizontal & Vertical uses 4 axis passes x 5 = at most **20 taps per channel per pixel** (80 bilinear taps per RGBA pixel). Radius 0 is an exact identity. At integer steps the box morphology is exact; at larger fractional radii the passes sample along the axis instead of covering the full 2D disk. This 18-20 taps-per-channel bound was reduced from an earlier 17-taps-per-axis-pass design that exhausted the 200M SDK fuel budget at 64x64 in sequential mode.
- **Alpha**: every channel, including alpha, is processed by the same min/max. Passes are rgba32f; the final RGBA8 output clamps to 0..1.
- **NinoCut defaults** (Adobe defaults are undocumented): operation Minimum, direction Horizontal & Vertical, radius 1.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| operation | enum | "Minimum" | Minimum, Maximum, Minimum Then Maximum, Maximum Then Minimum | Minimum shrinks bright areas, Maximum expands them; Minimum Then Maximum and Maximum Then Minimum apply both operations in sequence (morphological opening/closing). |
| direction | enum | "Horizontal & Vertical" | Horizontal & Vertical, Horizontal, Vertical | Scan axis. Horizontal & Vertical runs horizontal then vertical passes; Horizontal or Vertical restricts the operation to one axis. |
| radius | int | 1 | 0..10 (pixels) | Search radius per axis. NinoCut caps radius at 10. Single operations use step max(1, radius/4) (at most 9 taps per axis pass); sequential operations use step max(1, radius/2) (at most 5 taps per axis pass), keeping the whole effect at 18-20 taps per channel per pixel. |

## Presets

| Preset | Description |
| --- | --- |
| erode_1 | Minimum with radius 1 in both axes (shrinks bright areas by 1 px per side). |
| dilate_1 | Maximum with radius 1 in both axes (expands bright areas by 1 px per side). |
| open_2 | Minimum Then Maximum with radius 2 (morphological opening, removes small bright specks). |
| close_2 | Maximum Then Minimum with radius 2 (morphological closing, fills small dark holes). |
| horizontal_min_3 | Horizontal-only Minimum with radius 3. |
| vertical_max_4 | Vertical-only Maximum with radius 4. |

## Build

```pwsh
& 'D:/fx/ninocut-sdk-v1.5.1/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/minimax' --check --json
& 'D:/fx/ninocut-sdk-v1.5.1/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/minimax' --json
```

License MIT. Original NinoCut DSL v3 implementation.
