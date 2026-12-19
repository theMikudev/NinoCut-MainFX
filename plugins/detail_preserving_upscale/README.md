# Detail-preserving Upscale (native After Effects effect)

NinoCut MainFX effect `com.themikudev.mainfx.detail_preserving_upscale` (catalog `fx-native-detail-preserving-upscale`, After Effects 27.0.1 Distort, clean-room 1:1 remake; SDK 1.7.0 custom-sized output).

Scales a frame up while keeping sharp lines and curves crisp (for example SD to HD or HD to digital cinema) using a **custom output size**: the rendered frame is `round(source_width * s) x round(source_height * s)` with `s = effective Scale / 100` and bounds origin `(0, 0)`. Adobe documents the controls (Fit To Comp Width, Fit To Comp Height, Scale with minimum 100%, Reduce Noise, Detail, Alpha default Bicubic) but not the internal upscaling algorithm; the formulas below are a deterministic clean-room approximation.

## Documented behavior mapped to this plugin
- **Scale** (percent, minimum 100%): uniform upscale factor. Output dimensions grow with Scale; the host encodes PNG/JPEG/WebP and multi-frame output at these custom dimensions.
- **Fit To Comp Width / Fit To Comp Height**: After Effects quick buttons that set Scale so the layer width/height matches the composition. In NinoCut the effect input frame is already comp-sized, so either boolean overrides Scale to 100% (source-sized output).
- **Reduce Noise**: edge-preserving noise reduction applied before the scaling calculations so grain/compression noise is not mistaken for detail.
- **Detail**: edge sharpness/contrast retained after scaling; high values can introduce ringing/halo artifacts, low values keep edges smoother and more natural.
- **Alpha**: alpha is resampled separately from color with **Bilinear** (smoother alpha edges) or **Bicubic** (Catmull-Rom, sharper cutouts/logos/text; default).

## Clean-room formulas
Let `s = fit_to_comp_width || fit_to_comp_height ? 1 : clamp(scale, 100, 400) / 100`. For output pixel `(x, y)`: source coordinate `sx = (x + 0.5) / s - 0.5`, `sy = (y + 0.5) / s - 0.5`, `x0 = floor(sx)`, `y0 = floor(sy)`, `tx = clamp(sx - x0, 0, 1)`, `ty = clamp(sy - y0, 0, 1)`. Source pixel centers sit at integer coordinates; border samples clamp to the source border (wrap 0).

**Per RGB channel (4 bilinear source taps per channel = 12 taps/pixel):**
1. Gather `P00, P10, P01, P11` at `(x0, y0), (x0+1, y0), (x0, y0+1), (x0+1, y0+1)` and form the bilinear base `b = mix(mix(P00, P10, tx), mix(P01, P11, tx), ty)`.
2. **Reduce Noise (joint bilateral, pre-scaling):** weights `w_i = 1 / (1 + (P_i - b)^2 / sigma^2)` with `sigma = mix(0.015, 0.135, Reduce Noise/100)`; `jp = sum(w_i * P_i) / sum(w_i)`; denoised taps `P_i~ = mix(P_i, jp, Reduce Noise/100)`. At 0% taps are untouched; at 100% all taps equal the edge-preserving bilateral average.
3. Bilinear base on the denoised taps: `b~ = mix(mix(P00~, P10~, tx), mix(P01~, P11~, tx), ty)`.
4. **Edge-directed correction:** diagonal strengths `s1 = |P11~ - P00~|`, `s2 = |P10~ - P01~|`; diagonal estimates `e1 = mix(P00~, P11~, 0.5*(tx+ty))` and `e2 = mix(P10~, P01~, 0.5*(1-tx+ty))`; proximity `q1 = max(0, 1-|tx-ty|)`, `q2 = max(0, 1-|tx+ty-1|)`; coherence `c1 = clamp((s2-s1)/(s1+s2+0.004), 0, 1)`, `c2 = clamp((s1-s2)/(s1+s2+0.004), 0, 1)`. The estimate along the smoother diagonal pulls the interpolant toward that diagonal: `corr = q1*c1*(e1-b~) + q2*c2*(e2-b~)`. The correction is zero at exact integer source positions, on flat areas and for symmetric cell-centered step edges; diagonal edges and corners are pulled toward the smoother diagonal instead of being cross-blurred (on oblique linear ramps this adds a small edge-directed bias).
5. **Detail:** `d = Detail/100`, output = `clamp(b~ + (2*d) * corr, 0, 1)`. Detail 0 = plain bilinear (smooth, natural); Detail 50 = full edge-directed refinement (no extrapolation beyond the edge estimate; zero correction at integer source positions and on flat areas); Detail 100 = 2x extrapolated correction, which increases edge contrast and can overshoot into ringing/halos as documented.
6. **Alpha (1 tap/pixel):** `input_a("source", sx, sy, filter, clamp)` with `filter = 1` (Bilinear) or `2` (Catmull-Rom Bicubic, default), clamped to 0..1. Alpha never passes through the color denoise or detail correction.

Color is premultiplied RGBA8 clamped to 0..1; the output pixel grid is the custom upscale frame (no padding, `offset_x = offset_y = 0`, `EffectOutput.bounds = (0, 0)`). At effective Scale 100%, Reduce Noise 0% and Detail 0% the output equals the source pixel-for-pixel.

**Tap / fuel limits:** one loop-free shader, no passes, no buffers, no persistent state. 12 bilinear source taps for RGB + 1 alpha filter tap = 13 sampling built-in calls per output pixel (bounded well under 25). At 13 taps the shader consumes roughly 8,000 fuel per output pixel, so the 200M per-frame fuel budget covers up to 225% (144x144, 20,736 px) for a 64x64 source; 240% (154x154) already exceeds it. The default (128x128) and all presets stay at <= 225% and pass; higher Scale values or larger frames exhaust the fuel budget and fail with the host fuel error. Larger output frames exhaust the fuel budget and fail with the host fuel error; maximum output dimension is 16384.

## Parameters
| Name | Type | Default | Range / Options | Animatable | Description |
| --- | --- | --- | --- | --- | --- |
| `scale` | float | 200 | 100..400 (%) | yes | Uniform upscale percentage (minimum 100%). Output width and height are round(source * scale / 100), so the custom output frame grows with Scale. Clean-room range 100..400% (clamped in the DSL as well). |
| `fit_to_comp_width` | bool | false | true / false | no | Quick-fit control: overrides Scale so the output width matches the composition (rendered frame) width. In NinoCut the effect input frame is comp-sized, so this selects effective Scale 100% (source-sized output). |
| `fit_to_comp_height` | bool | false | true / false | no | Quick-fit control: overrides Scale so the output height matches the composition (rendered frame) height. In NinoCut the effect input frame is comp-sized, so this selects effective Scale 100% (source-sized output). |
| `reduce_noise` | float | 0 | 0..100 (%) | yes | Edge-preserving noise reduction applied before the scaling/detail calculations. Blends each of the 4 gathered source taps toward their joint-bilateral average (sigma 0.015..0.135) so grain and compression noise are not amplified as detail. 0 = off. |
| `detail` | float | 50 | 0..100 (%) | yes | Sharpness/contrast of edges and textures retained after scaling. Scales the edge-directed correction by 2 * detail/100: 0 = plain bilinear (smooth), 50 = full edge-directed refinement, 100 = 2x extrapolated correction (strongest edge contrast, may ring/halo). |
| `alpha` | enum | "Bicubic" | Bilinear, Bicubic | no | Resampling filter for the alpha channel only (color uses the edge-directed detail path). Bilinear gives slightly softer alpha edges; Bicubic (Catmull-Rom) keeps cutouts, logos and text crisp. |

## Presets
| Preset | Output for a 64x64 source | Description |
| --- | --- | --- |
| `hd_200` | 128x128 | Default double-resolution upscale (200% -> 128x128 from 64x64) with neutral Detail 50 and no noise reduction. |
| `sd_to_hd_150` | 96x96 | Moderate 150% upscale (96x96 from 64x64) for grainy or compressed footage: light pre-denoise, stronger detail restoration. |
| `subtle_125` | 80x80 | Mild 125% upscale (80x80 from 64x64) with soft Detail 35 and Bilinear alpha. |
| `fit_to_comp_width` | 64x64 | Fit To Comp Width enabled: overrides stored Scale 400% to effective 100%, so output stays source/comp-sized (64x64); Detail 0 and Reduce Noise 0 return the source pixels unchanged. |
| `fit_to_comp_height` | 64x64 | Fit To Comp Height enabled: overrides stored Scale 300% to effective 100%, so output stays source/comp-sized (64x64) with Detail 35 and Bilinear alpha. |
| `grainy_footage_denoise` | 128x128 | Heavy Reduce Noise (70%) before scaling so grain is not mistaken for detail; 200% output (128x128). |
| `crisp_lines` | 128x128 | High Detail 90% with mild denoise for sharp lines and curves; extrapolated edge correction may ring/halo at strong edges; 200% output (128x128). |
| `soft_natural` | 112x112 | Low Detail 10% with 30% denoise for smooth natural edges at a 175% output size (112x112); Bilinear alpha. |
| `logo_cutout_bilinear_alpha` | 144x144 | 225% output (144x144) for cutouts/logos: edge-directed color with Detail 25 and smoother Bilinear alpha edges. |

Output size is `round(source_width * effective_scale)` x `round(source_height * effective_scale)`; Fit To Comp presets force effective Scale 100% regardless of the stored Scale value.

## Approximations, defaults and limits
- Adobe does not publish internal formulas, numeric defaults or ranges other than Scale minimum 100% and Alpha default Bicubic. Clean-room defaults chosen here: Scale 200%, Reduce Noise 0%, Detail 50%, Alpha Bicubic; ranges Scale 100..400%, Reduce Noise 0..100%, Detail 0..100%.
- The clean-room algorithm is a classical 4-tap edge-directed + joint-bilateral gather with Detail-scaled correction, not a machine-learned model; it preserves sharp lines/curves and suppresses noise before scaling, but does not hallucinate new texture like an AI upscaler.
- Fit To Comp Width/Height are modeled as boolean overrides to 100% because the NinoCut effect-plugin input frame is comp-sized; After Effects computes `comp_size / layer_size * 100` for smaller layers.
- Custom output: manifest `output = {"formats":["rgba8"],"dimensions":"custom"}`. Multi-frame renders require identical final dimensions; keep Scale static for video. Node plugin effects reject custom-sized output that changes region dimensions.
- No extra inputs, no persistent state, no temporal dependency.

## Build
Build.exe --dir plugins\\detail_preserving_upscale --check --json ; Build.exe --dir plugins\\detail_preserving_upscale --json
License MIT. Original NinoCut DSL v3 implementation, no third-party assets.
