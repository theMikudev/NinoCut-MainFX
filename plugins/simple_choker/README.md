# Simple Choker

NinoCut MainFX effect `com.themikudev.mainfx.simple_choker` (After Effects 27.0.1 Matte, catalog `fx-native-simple-choker`).

Simple Choker shrinks or expands the edges of a matte in small increments. Negative **Choke Matte** values spread (expand/dilate) the matte; positive values choke (shrink/erode) it. **View** selects Final Output (the image with the adjusted matte applied) or Matte (black-and-white matte, white = opaque, black = transparent).

## After Effects reference
After Effects 27.0.1 -> Matte -> Simple Choker (catalog `fx-native-simple-choker`). Adobe documents Choke Matte (negative spreads, positive chokes) and the View options Final Output and Matte; numeric defaults, ranges and the exact edge-adjustment algorithm are not documented. Adobe notes Simple Choker works in 8/16/32-bpc and supports multi-frame rendering.

## NinoCut implementation and formulas
- **Matte adjustment**: NinoCut implements Choke Matte as bounded separable alpha morphology. Positive choke erodes the alpha matte with a per-axis minimum over a box of radius `|choke_matte|`; negative choke dilates it with a per-axis maximum. A horizontal `choker_h` pass feeds a vertical `choker_v` pass (both rgba32f).
- **Sampling cap**: Choke Matte range is **-10..10 pixels** (default **0**; Adobe does not document a range). Each axis pass uses `st = max(1, |choke_matte| / 5)` and samples `k = -ceil(radius/st) .. +ceil(radius/st)`, giving at most **11 bilinear alpha taps per axis pass** and **22 alpha taps per pixel** total (limit ~25 per pixel). Out-of-range coordinates clamp to the edge. Values with |choke_matte| < 0.5 are an exact identity.
- **Final Output**: straight RGB is recovered from the premultiplied source, the output alpha is `source_alpha * matte`, and RGB is re-premultiplied by that alpha. **Matte**: outputs opaque grayscale `(matte, matte, matte, 1)` (white = opaque, black = transparent).
- **Limits / NinoCut choices**: Adobe does not document numeric defaults, ranges, bit-depth or algorithm details; the morphology model, the -10..10 cap, the 22-sample bound and default Choke Matte 0 / View Final Output are NinoCut choices. Alpha is the only channel used to build the matte; RGB is preserved. Output is RGBA8, same dimensions, no extra inputs.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| choke_matte | float | 0 | -10..10 (pixels) | Positive values choke (shrink/erode) the matte; negative values spread (expand/dilate) it. NinoCut caps the range at -10..10 pixels and uses a step of max(1, /choke//5) so each axis pass takes at most 11 alpha taps. |
| view | enum | "Final Output" | Final Output, Matte | Final Output shows the image with the adjusted matte applied; Matte shows the matte as opaque black-and-white (white = opaque, black = transparent). |

## Presets

| Preset | Description |
| --- | --- |
| choke_1 | Choke (shrink) the matte by 1 pixel in both axes. |
| choke_3 | Choke (shrink) the matte by 3 pixels in both axes. |
| spread_2 | Spread (expand) the matte by 2 pixels in both axes. |
| soft_spread_5 | Spread (expand) the matte by 5 pixels using stepped axis sampling. |
| matte_view | Show the choked matte as opaque black-and-white. |

## Build

```pwsh
& 'D:/fx/ninocut-sdk-v1.5.1/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/simple_choker' --check --json
& 'D:/fx/ninocut-sdk-v1.5.1/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/simple_choker' --json
```

License MIT. Original NinoCut DSL v3 implementation.
