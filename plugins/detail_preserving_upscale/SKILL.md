---
name: mainfx-detail-preserving-upscale
description: mainfx-detail-preserving-upscale usage notes for the NinoCut MainFX suite.
---

# Detail-preserving Upscale (native After Effects effect)

Use `com.themikudev.mainfx.detail_preserving_upscale` (After Effects Distort, custom-sized output) to upscale a frame 1x-4x while keeping edges and lines sharp. Output dimensions are `round(source * effective_scale)`, bounds origin (0, 0).

## Controls
- `scale` (100..400%, default 200, animatable): uniform upscale; output width/height = round(source * scale / 100).
- `fit_to_comp_width` / `fit_to_comp_height` (bool, non-animatable): quick-fit overrides that force effective Scale 100% (source/comp-sized output) because the NinoCut input frame is comp-sized.
- `reduce_noise` (0..100%, default 0, animatable): joint-bilateral pre-denoise fused into the 4-tap source gather; raise on grainy/compressed footage.
- `detail` (0..100%, default 50, animatable): scales the edge-directed correction by 2*d; 0 = bilinear, 50 = full edge-directed refinement, above ~70 extrapolates and may ring/halo at strong edges.
- `alpha` (`Bilinear` | `Bicubic`, default `Bicubic`): alpha-only resampling filter; Bilinear softens edges, Bicubic (Catmull-Rom) keeps cutouts/logos crisp.

## Presets
- `hd_200`: Default double-resolution upscale (200% -> 128x128 from 64x64) with neutral Detail 50 and no noise reduction.
- `sd_to_hd_150`: Moderate 150% upscale (96x96 from 64x64) for grainy or compressed footage: light pre-denoise, stronger detail restoration.
- `subtle_125`: Mild 125% upscale (80x80 from 64x64) with soft Detail 35 and Bilinear alpha.
- `fit_to_comp_width`: Fit To Comp Width enabled: overrides stored Scale 400% to effective 100%, so output stays source/comp-sized (64x64); Detail 0 and Reduce Noise 0 return the source pixels unchanged.
- `fit_to_comp_height`: Fit To Comp Height enabled: overrides stored Scale 300% to effective 100%, so output stays source/comp-sized (64x64) with Detail 35 and Bilinear alpha.
- `grainy_footage_denoise`: Heavy Reduce Noise (70%) before scaling so grain is not mistaken for detail; 200% output (128x128).
- `crisp_lines`: High Detail 90% with mild denoise for sharp lines and curves; extrapolated edge correction may ring/halo at strong edges; 200% output (128x128).
- `soft_natural`: Low Detail 10% with 30% denoise for smooth natural edges at a 175% output size (112x112); Bilinear alpha.
- `logo_cutout_bilinear_alpha`: 225% output (144x144) for cutouts/logos: edge-directed color with Detail 25 and smoother Bilinear alpha edges.

## Notes and limits
- Single-frame PNG/JPEG/WebP output is written at the custom output size; for multi-frame video keep Scale static so every frame has identical dimensions.
- Fit To Comp presets (`fit_to_comp_width`, `fit_to_comp_height`) produce source-sized output (64x64 for the 64x64 test project) even though they store Scale 400%/300%.
- Bounded taps: 12 bilinear source taps + 1 alpha tap per output pixel, one shader, no loops or state. Fuel (~8k/px) caps a 64x64 source at 225% (144x144); 240% already fails, so presets stay <= 225%.
- Example: `render start project.json --output out.png --frame 0 --effect-plugin com.themikudev.mainfx.detail_preserving_upscale --effect-preset crisp_lines --session-id <ID> --json`
