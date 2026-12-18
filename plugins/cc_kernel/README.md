# CC Kernel

NinoCut MainFX effect `com.themikudev.mainfx.cc_kernel` (After Effects 27.0.1 Color Correction, Cycore CC Kernel, catalog `fx-native-cc-kernel`). Primary sources: CycoreFX HD 1.8.9 Manual, CC Kernel (pp. 15-16), and Adobe's Cycore plug-ins overview.

CC Kernel is a **3 x 3 convolution filter** that computes each output pixel from a 3 x 3 neighborhood. The center matrix weight at **Line 2 -> [2 - L2]** applies to the pixel being processed; the other eight weights apply to its relative neighbors. Typical uses are blur, sharpen, emboss and find-edges kernels. **Divider** scales the matrix sum, **Absolute Values** makes negative results positive, and **Blend w. Original** mixes the kernel result back with the source layer.

## Inputs

_No extra inputs._ Implicit input 0 (= source) is RGBA8 premultiplied.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| l1_c1 | float | 0 | -1000..1000 | Row 1, column 1 matrix weight (top-left neighbor at dx=-1, dy=-1). |
| l1_c2 | float | 0 | -1000..1000 | Row 1, column 2 matrix weight (top neighbor at dx=0, dy=-1). |
| l1_c3 | float | 0 | -1000..1000 | Row 1, column 3 matrix weight (top-right neighbor at dx=+1, dy=-1). |
| l2_c1 | float | 0 | -1000..1000 | Row 2, column 1 matrix weight (left neighbor at dx=-1, dy=0). |
| l2_c2 | float | 1 | -1000..1000 | Center matrix weight applied to the processed pixel (dx=0, dy=0). Default 1 makes the identity kernel with Divider 1. |
| l2_c3 | float | 0 | -1000..1000 | Row 2, column 3 matrix weight (right neighbor at dx=+1, dy=0). |
| l3_c1 | float | 0 | -1000..1000 | Row 3, column 1 matrix weight (bottom-left neighbor at dx=-1, dy=+1). |
| l3_c2 | float | 0 | -1000..1000 | Row 3, column 2 matrix weight (bottom neighbor at dx=0, dy=+1). |
| l3_c3 | float | 0 | -1000..1000 | Row 3, column 3 matrix weight (bottom-right neighbor at dx=+1, dy=+1). |
| divider | float | 1 | 0.001..1000 | Scales all nine matrix values: the weighted sum is divided by this value. Use sums of weights (for example 9 for a box blur or 16 for a 3x3 Gaussian) so colors keep their brightness. |
| absolute_values | bool | false | bool | Off: relative values, negative convolution results clip to black in RGBA8. On: negative results are made positive with abs() before blending. |
| blend_with_original | float | 0 | 0..100 (%) | Mixes the kernel result back with the original source: 0% = full effect, 50% = even blend, 100% = original source only. |

## Formulas

Notation: source premultiplied RGBA is S(x,y) = (R,G,B,A); the 3x3 weights are w11..w33 in row-major order:

| Row | Column 1 | Column 2 | Column 3 |
| --- | --- | --- | --- |
| Line 1 (dy=-1) | l1_c1: dx=-1, dy=-1 | l1_c2: dx=0, dy=-1 | l1_c3: dx=+1, dy=-1 |
| Line 2 (dy=0) | l2_c1: dx=-1, dy=0 | l2_c2: dx=0, dy=0 (center) | l2_c3: dx=+1, dy=0 |
| Line 3 (dy=+1) | l3_c1: dx=-1, dy=+1 | l3_c2: dx=0, dy=+1 | l3_c3: dx=+1, dy=+1 |

For each of the 9 taps with offset (dx,dy) and each color channel c in {R,G,B}:

```text
A_tap = sample_a(dx, dy)
S*_c(dx,dy) = (A_tap > 0) ? clamp(sample_c(dx, dy) / A_tap, 0, 1) : 0
T_c(x,y) = (w11*S*_c(-1,-1) + w12*S*_c(0,-1) + w13*S*_c(1,-1)
          + w21*S*_c(-1,0)  + w22*S*_c(0,0)  + w23*S*_c(1,0)
          + w31*S*_c(-1,1)  + w32*S*_c(0,1)  + w33*S*_c(1,1)) / divider
E_c = absolute_values ? abs(T_c) : T_c
K_c = clamp(E_c, 0, 1)
effect_premult_c = K_c * A(x,y)
out_c = mix(effect_premult_c, S_c(x,y), clamp(blend_with_original, 0, 100) / 100)
out_a = A(x,y)   (unchanged source alpha)
```

- **Sampling**: exactly **9 taps per pixel** (one per matrix cell), each reading alpha plus R, G and B (36 scalar channel samples total); neighbor reads use nearest sampling clamped at the image borders (edge pixels repeat, no wrap and no fractional offsets). There are no extra scaling taps or passes.
- **Channels and alpha**: the matrix is applied to **straight (unpremultiplied) RGB**. Each tap is unpremultiplied by that neighbor's own sampled alpha before weighting; alpha is **not** convolved. The straight kernel result is clamped, re-premultiplied by the unchanged source alpha, and the source alpha passes through untouched. This matches NinoCut's Sharpen / Find Edges convention: zero-sum edge kernels stay fully visible on opaque layers (alpha stays 1, flat areas become opaque black), and layer coverage/matte edges are never changed. With the identity default the output is an exact pass-through.
- **Divider**: the weighted sum is divided by the divider (all matrix values are effectively scaled by 1/divider). A missing or near-zero divider falls back to 1.0 in the shader; the declared range is 0.001..1000. Example: enter 9 for all-ones box blur, 16 for the 3x3 Gaussian [1 2 1; 2 4 2; 1 2 1] or 1 for sharpen/emboss.
- **Absolute Values**: off = relative values; negative straight RGB results clamp to black in the RGBA8 output. On = `abs()` is applied to each straight RGB result before clamping/premultiplication. The manual documents off as the default.
- **Blend w. Original**: mixes in premultiplied RGBA after clamping: 0% = full kernel result, 50% = even blend with the source, 100% = source layer only (exact pass-through). Alpha is unaffected by the blend.

## Defaults and AE compatibility notes

- Adobe documents **Absolute Values** default as unchecked (off) and the 100%/50% meaning of Blend w. Original. The manual does **not** document the matrix, divider or blend defaults, numeric ranges, alpha handling or edge rule. NinoCut defaults (explicit choices): identity matrix (**l2_c2 = 1**, all other eight weights 0), **Divider = 1**, **Absolute Values = off**, **Blend w. Original = 0%**. Weight range is -1000..1000, Divider 0.001..1000, Blend 0..100%.
- The manual says negative results are allowed in 32-bpc float but interpreted as black in 8/16 bpc. NinoCut outputs RGBA8 only, so negative values below 0 clamp to black unless Absolute Values is on.
- Alpha handling, border rule and color space are undocumented by Adobe; NinoCut defines them as described above (RGB convolved on straight/unpremultiplied values; alpha preserved unchanged; clamped borders; no gamma/color-space conversion).

## Limits

- Single pass, no buffers; RGBA8 output, same dimensions as source.
- Cost: exactly 9 taps per pixel (each tap reads A, R, G, B = 36 scalar channel samples), plus unpremultiply/re-premultiply arithmetic; no loops, no passes, no buffers. Fuel budget: 200M per frame.

## Presets

| Preset | Description | Parameter overrides |
| --- | --- | --- |
| `identity` | Identity matrix: center weight 1, all other weights 0, Divider 1 (pass-through). | `{"l1_c1":0,"l1_c2":0,"l1_c3":0,"l2_c1":0,"l2_c2":1,"l2_c3":0,"l3_c1":0,"l3_c2":0,"l3_c3":0,"divider":1,"absolute_values":false,"blend_with_original":0}` |
| `box_blur` | 3x3 box blur: all nine weights 1, Divider 9. | `{"l1_c1":1,"l1_c2":1,"l1_c3":1,"l2_c1":1,"l2_c2":1,"l2_c3":1,"l3_c1":1,"l3_c2":1,"l3_c3":1,"divider":9,"absolute_values":false,"blend_with_original":0}` |
| `gaussian_blur` | 3x3 Gaussian-like blur: [1 2 1; 2 4 2; 1 2 1], Divider 16. | `{"l1_c1":1,"l1_c2":2,"l1_c3":1,"l2_c1":2,"l2_c2":4,"l2_c3":2,"l3_c1":1,"l3_c2":2,"l3_c3":1,"divider":16,"absolute_values":false,"blend_with_original":0}` |
| `sharpen` | Sharpen: [0 -1 0; -1 5 -1; 0 -1 0], Divider 1. | `{"l1_c1":0,"l1_c2":-1,"l1_c3":0,"l2_c1":-1,"l2_c2":5,"l2_c3":-1,"l3_c1":0,"l3_c2":-1,"l3_c3":0,"divider":1,"absolute_values":false,"blend_with_original":0}` |
| `emboss` | Emboss: [-2 -1 0; -1 1 1; 0 1 2], Divider 1, relative values. | `{"l1_c1":-2,"l1_c2":-1,"l1_c3":0,"l2_c1":-1,"l2_c2":1,"l2_c3":1,"l3_c1":0,"l3_c2":1,"l3_c3":2,"divider":1,"absolute_values":false,"blend_with_original":0}` |
| `find_edges` | Laplacian edge detect: [-1 -1 -1; -1 8 -1; -1 -1 -1], Absolute Values on. | `{"l1_c1":-1,"l1_c2":-1,"l1_c3":-1,"l2_c1":-1,"l2_c2":8,"l2_c3":-1,"l3_c1":-1,"l3_c2":-1,"l3_c3":-1,"divider":1,"absolute_values":true,"blend_with_original":0}` |
| `edge_relief` | Directional edge relief: [-1 -1 0; -1 0 1; 0 1 1], Absolute Values on. | `{"l1_c1":-1,"l1_c2":-1,"l1_c3":0,"l2_c1":-1,"l2_c2":0,"l2_c3":1,"l3_c1":0,"l3_c2":1,"l3_c3":1,"divider":1,"absolute_values":true,"blend_with_original":0}` |
| `sharpen_half` | Sharpen blended 50% with the original source. | `{"l1_c1":0,"l1_c2":-1,"l1_c3":0,"l2_c1":-1,"l2_c2":5,"l2_c3":-1,"l3_c1":0,"l3_c2":-1,"l3_c3":0,"divider":1,"absolute_values":false,"blend_with_original":50}` |

## CLI examples

```pwsh
ninocut render start project.json --output sharpen.png --frame 0 `
  --effect-plugin com.themikudev.mainfx.cc_kernel --effect-preset sharpen --session-id <ID> --json

# Custom edge kernel: Absolute Values on, blend 50% with original
ninocut render start project.json --output edges.png --frame 0 `
  --effect-plugin com.themikudev.mainfx.cc_kernel `
  --effect-params '{"l1_c1":-1,"l1_c2":-1,"l1_c3":-1,"l2_c1":-1,"l2_c2":8,"l2_c3":-1,"l3_c1":-1,"l3_c2":-1,"l3_c3":-1,"divider":1,"absolute_values":true,"blend_with_original":50}' `
  --session-id <ID> --json
```

## Build

```pwsh
& 'D:/fx/ninocut-sdk-v1.5.1/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/cc_kernel' --check --json
& 'D:/fx/ninocut-sdk-v1.5.1/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/cc_kernel' --json
```

License MIT. Original NinoCut DSL v3 implementation, no third-party assets.
