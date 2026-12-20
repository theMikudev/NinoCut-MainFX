# BCC+ Textures

NinoCut MainFX effect `com.themikudev.mainfx.bcc_textures` — clean-room v3 implementation of **BCC+ Textures** (Boris FX Continuum 2027, category *BCC Textures*).

Composites a procedural tactile texture (organic mottling, fine grain, fibers and woven strands) onto an image to create a stylized, print/canvas-like look. The texture can be cropped, corner-pinned and transformed with position, scale, rotation, shear and anchor controls, and sampled through seven named reconstruction filters. Built only from public documentation; no vendor code or texture files were used.

## Documentation mapping

| Group | Documented control(s) | Implementation |
| --- | --- | --- |
| Effect controls | View (Output / Texture), Amount, Complexity, Randomize | `view` shows the textured Output or the generated grayscale Texture; `amount` 0..100% controls Overlay strength; `complexity` 0..100% sets the mottled fbm octave count 2..5 (fine grain/fiber weights stay fixed); `randomize` 0..100 seeds the procedural generator. |
| Crop | Top, Bottom, Left, Right | `top`, `bottom`, `left`, `right` 0..100%: hard-edged percentage crop of frame height/width in which texture is suppressed; output returns source unchanged there, Texture view is black there. |
| Corner Pin | Upper-Left, Upper-Right, Lower-Right, Lower-Left | `upper_left`, `upper_right`, `lower_right`, `lower_left` vec2 corners in normalized layer coordinates. Identity corners skip the inverse solve; otherwise 3 fixed Newton iterations invert the bilinear quad map. |
| Corner Pin | Position X/Y, Scale X/Y, Gang Scale, Rotate, Shear X/Y, Anchor X/Y | `position_x`/`position_y` ±1 normalized offset, `scale_x`/`scale_y` 0.05..5, `gang_scale` bool (Y follows X), `rotate` ±180°, `shear_x`/`shear_y` ±100% (slope clamped ±0.95), `anchor_x`/`anchor_y` 0..1. |
| Corner Pin | Filter: Triangle, Quadratic, Cubic, Catmull-Rom, Gaussian, Mitchell, Sinc | `filter` enum. Triangle = single procedural sample; the other six use 3×3 separable reconstruction kernels with distinct radii/weights. |

Boris FX does not publish numeric defaults, ranges, internal formulas or the texture recipe. Defaults, bounds, presets and formulas below are clean-room choices. Mocha tracking, layer-based textures, Compare Mode, Pixel Chooser and FX Editor preset management are omitted. The docs list no Mix with Original control; Amount serves as texture strength.

## Formulas (clean-room)

1. **Crop mask.** Normalized pixel center `(pu, pv) = ((x+0.5)/W, (y+0.5)/H)`. Texture exists only if `pu >= left/100`, `pu <= 1 - right/100`, `pv >= top/100` and `pv <= 1 - bottom/100`. Crop is evaluated in screen space before corner pin. Outside the rectangle, Output returns the source and Texture view returns black (premultiplied by source alpha).
2. **Corner pin (layer → quad).** Forward map from texture-quad coordinates `(s,t)` to layer:
   `P = UL + s(UR-UL) + t(LL-UL) + s·t(LR-UR-LL+UL)`.
   Identity corners skip the solve. Otherwise 3 Newton iterations starting at `(pu,pv)` solve the inverse; steps with |det J| <= 1e-6 are skipped.
3. **Inverse DVE transform (screen → texture).** `p = (s,t) - anchor - (position_x, position_y)`; rotate by −Rotate; unscale by Scale X/Y (Scale Y = Scale X if Gang Scale); unshear with `qx = (px - shx·py)/det`, `qy = (py - shy·px)/det`, `det = 1 - shx·shy` (shears clamped ±0.95, |det| floored at 0.05); then `(u,v) = anchor + (qx,qy)`. The inverse is exact for the forward order shear → scale → rotate → translate about anchor.
4. **Procedural texture.** Octaves `N = clamp(2 + round(3·complexity/100), 2, 5)`; seed `σ = 7.3 + 13.37·randomize`:
   `T(u,v) = clamp(0.5 + 1.10·(fbm2(3.6u + 0.731σ + 2.3, 3.6v + 1.137σ + 7.1, σ+3, N) - 0.5) + 0.24·(noise2(29u + 1.7σ + 5, 29v + 0.9σ + 11, σ+17) - 0.5) + 0.14·(noise2(71u + 2.3σ + 1, 71v + 1.9σ + 3, σ+29) - 0.5) + 0.075·sin(2π·(8u + 2.2·(noise2(2.4u + 0.7σ + 4, 2.4v + 9, σ+7) - 0.5))) + 0.060·sin(2π·(11v + 2.0·(noise2(2.1u + 13, 2.1v + 0.9σ + 5, σ+11) - 0.5))), 0, 1)`.
   This combines mottled fbm, two grain frequencies and two warped cross-weave fiber fields around neutral 0.5.
5. **Reconstruction filters.** Triangle samples `T(u,v)` once. Other filters evaluate a 3×3 grid at offsets `(i·r, j·r)`, `i,j ∈ {-1,0,1}`, with separable weights `w(i,j) = w1(i)·w1(j)`, `w1(0) = 1 - 2a`, `w1(±1) = a`, normalized by the weight sum (sum = 1 for all kernels; guarded at 1e-4):
   - Quadratic: `a = 0.20, r = 0.0025` (smoothing tent-like kernel).
   - Cubic: `a = 0.15, r = 0.0045` (classic smoothing cubic-like kernel).
   - Catmull-Rom: `a = -0.06, r = 0.0035` (negative outer lobes → sharper, slight ringing).
   - Gaussian: `a = 0.25, r = 0.0100` (wide soft kernel).
   - Mitchell: `a = 0.12, r = 0.0070` (balanced soft kernel).
   - Sinc: `a = -0.035, r = 0.0080` (wide kernel with negative side lobes / ringing).
6. **Composite.** Straight source RGB `S`, texture scalar `T` (clamped 0..1), `amt = amount/100`:
   `overlay(S,T) = S < 0.5 ? 2·S·T : 1 - 2·(1-S)·(1-T)`; `O = mix(S, overlay(S,T), amt)`. At `T = 0.5` the overlay is exactly neutral. Output RGB = `O` clamped, multiplied by source alpha; output alpha = source alpha. Texture view outputs `(T,T,T) × source alpha` with alpha = source alpha.

## Alpha, colour and early-outs

Input/output are premultiplied RGBA8. The effect preserves alpha and works on straight RGB after unpremultiplying (alpha > 1e-6). Texture view is diagnostic and ignores Amount. Early-outs: with View = Output, cropped-margin pixels return the source immediately; pixels with Amount <= 0 also return the source; pixels with source alpha 0 return premultiplied zeros. Identity corner pins skip the Newton solve, and Triangle filter takes the single-sample path with no kernel loop. Crop checks happen before any texture evaluation.

## Caps, approximations and fuel

- **Capped octaves**: complexity maps to fbm2 octaves 2..5 (rounded and clamped); the built-in fbm2 accepts up to 8. No other loops are variable except the fixed 3×3 filter grid (9 taps, unrolled at compile time as a bounded for loop).
- **Fuel**: each texture evaluation costs 1 fbm2 (2..5 noise octaves) + 4 noise2 calls. The default Triangle filter evaluates once per pixel: at default complexity 50 (4 octaves) that is the equivalent of 8 2D value-noise evaluations per pixel. The six 3×3 filters evaluate 9 taps: 9× that cost (about 72 noise evaluations/pixel at complexity 50, 81 at complexity 100). Prefer Triangle for long timelines or high-resolution renders; use Quadratic/Cubic/Gaussian/Mitchell/Catmull-Rom/Sinc for stills, short shots, or smaller preview regions. Kernel loops are bounded to 3×3 and are skipped entirely for Triangle.
- **Approximations**: the vendor's texture set, procedural/asset recipe and exact filter kernels are not published. This plugin always generates its own deterministic canvas/fiber/organic texture (there is no external texture picker in the documented controls list); Crop is a hard-edged screen-space coverage mask; Corner Pin uses 3 Newton iterations and can lose accuracy on strongly non-convex quads; the seven filters are 3×3 separable approximations (not true 4×4/6×6 or Sinc windowed resamplers), with negative outer weights for Catmull-Rom/Sinc providing sharpening/ringing; Gang Scale simply uses Scale X for both axes. The transform is an inverse analytic DVE mapping, not a pixel-displacement warp. No manifest fuel override exists.

## Parameters

| Name | Type | Default | Range / options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| view | enum | Output | Output, Texture | Effect Controls | Textured output or grayscale texture diagnostic. |
| amount | float | 60 | 0..100 % | Effect Controls | Overlay texture strength. |
| complexity | float | 50 | 0..100 % | Effect Controls | Detail: mottled fbm octaves 2..5 (rounded/clamped; grain/fiber terms fixed). |
| randomize | float | 0 | 0..100 steps | Effect Controls | Reseeds texture (seed = 7.3 + 13.37 × value). |
| top | float | 0 | 0..100 % | Crop | Crop texture from top down. |
| bottom | float | 0 | 0..100 % | Crop | Crop texture from bottom up. |
| left | float | 0 | 0..100 % | Crop | Crop texture from left to right. |
| right | float | 0 | 0..100 % | Crop | Crop texture from right to left. |
| upper_left | vec2 | [0,0] | normalized | Corner Pin | Upper-left texture quad corner. |
| upper_right | vec2 | [1,0] | normalized | Corner Pin | Upper-right texture quad corner. |
| lower_right | vec2 | [1,1] | normalized | Corner Pin | Lower-right texture quad corner. |
| lower_left | vec2 | [0,1] | normalized | Corner Pin | Lower-left texture quad corner. |
| position_x | float | 0 | -1..1 | Corner Pin | Horizontal texture offset. |
| position_y | float | 0 | -1..1 | Corner Pin | Vertical texture offset. |
| scale_x | float | 1 | 0.05..5 x | Corner Pin | Horizontal scale about anchor (drives Y when ganged). |
| scale_y | float | 1 | 0.05..5 x | Corner Pin | Vertical scale about anchor (ignored when ganged). |
| gang_scale | bool | false | true/false | Corner Pin | Scale Y follows Scale X. |
| rotate | float | 0 | -180..180 degrees | Corner Pin | Rotation about anchor. |
| shear_x | float | 0 | -100..100 % | Corner Pin | Horizontal shear slope (/100, clamped ±0.95). |
| shear_y | float | 0 | -100..100 % | Corner Pin | Vertical shear slope (/100, clamped ±0.95). |
| anchor_x | float | 0.5 | 0..1 | Corner Pin | Horizontal transform anchor. |
| anchor_y | float | 0.5 | 0..1 | Corner Pin | Vertical transform anchor. |
| filter | enum | Triangle | Triangle, Quadratic, Cubic, Catmull-Rom, Gaussian, Mitchell, Sinc | Corner Pin | Texture reconstruction filter (1 tap or 3×3 kernel). |

Inputs: none. Output: RGBA8 at source dimensions.

## Presets

| Preset | Description |
| --- | --- |
| canvas_texture | Balanced canvas/fiber texture at 60% Overlay, complexity 45, randomize 0, Triangle. |
| aged_paper | Aged-paper grain with subtle rotation, small offset and 75% amount. |
| soft_fabric | Soft woven fabric look with wide Gaussian kernel and reduced texture scale. |
| vintage_card | Cropped card-edge texture (top 8%, bottom 10%, left/right 6%), slight tilt, Quadratic filter. |
| perspective_poster | Corner-pinned texture sheet mapped onto a trapezoid with Cubic filter. |
| sharp_linen | Sharper linen-like weave with Catmull-Rom kernel, 1.15× scale, 65% amount. |
| crisp_sinc_print | Print-like texture with Sinc kernel, slight rotation, complexity 52. |
| texture_preview | Diagnostic Texture view at complexity 55. |

## Build

```pwsh
& 'D:/fx/ninocut-sdk-v1.8.0/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/bcc_textures' --check --json
& 'D:/fx/ninocut-sdk-v1.8.0/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/bcc_textures' --out 'D:/fx/ninocut-fx-test/wave20/bcc_textures/plugin.wasm' --no-package --json
```

## Sources (public documentation)

- https://borisfx.com/documentation/continuum/bcc-textures/
- https://borisfx.com/documentation/continuum/bcc-effects-list/
- https://borisfx.com/documentation/continuum/bcc-common-controls/

License: MIT. BCC and Continuum are trademarks of Boris FX; this is an independent clean-room implementation.
