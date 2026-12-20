# Sketch

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_sketch` (Sapphire 2027 **Sketch**, S_Sketch, AutoPaint & HalfTone). Clean-room remake from public documentation and paraphrased research notes only.

Gives the input a hand-drawn, sketched appearance: cell-based pen strokes aligned with image edges over a **Background Color**, controlled by **Frequency**, **Stroke Length**, **Stroke Align**, **Smooth Colors**, **Line Thickness** and **Line Strength**. Output is premultiplied RGBA8, same dimensions.

> **Clean-room note.** Internal formulas are undocumented. The brush-cell layout follows the sibling AutoPaint clean-room design; the stroke rasterization and ink model below are exact for this plugin, not 1:1 with Sapphire. Results depend on resolution.

## Pipeline and formulas

Coordinates are `x` right, `y` down; `W`, `H` are frame dimensions.

### Pass `sk_mask`

- Optional mask matte: when `use_mask` is on and a `mask` input exists, sample a 5-point cross around `(x,y)` with weights 0.4 (centre) and 0.15 (four neighbours at `±Blur Mask` px, bilinear sampling), from Alpha (Mask Use = Alpha) or unpremultiplied Rec.709 Luma; Invert Mask flips it. `use_mask` off or missing mask => matte 1 (effect everywhere).

### Pass `sk_src`

- Prepared straight source. Normalised/unpremultiplied unless Opacity is All Opaque or As Premult (then stored RGB is used straight).
- **Smooth Colors** = 0 copies the centre pixel nearest; positive values apply a 5-point cross Gaussian with `sigma = clamp(Smooth Colors, 0, 50)` px (centre weight 1, four neighbours weight `exp(-0.5)`, bilinear taps, each tap unpremultiplied before weighting), clamped 0..1; alpha = source centre alpha.

### Shader

1. **Matte early-out:** matte < 0.00001 returns the untouched source pixel.
2. **Brush cells:** `freq = clamp(Frequency, 1, 200)`, `sl = clamp(Stroke Length, -4, 4)`, `align = clamp(Stroke Align, 0, 1) * 0.9`. `sp = clamp(min(W,H)*0.9/(freq+8), 1, 96)` px spacing; `cx = floor(x/sp)`, `cy = floor(y/sp)`. `seed = Seed + floor(frame/max(Jitter Frames,1))*0.731` (no jitter when Jitter Frames = 0). Three hashes `r1, r2, r3 = hash3(cell + offsets, seed + const)`.
3. **Edge direction:** prepared luminance at centre, `(x+1,y)` and `(x,y+1)` (3 nearest prepared taps); `gx = L(x+1)-L0`, `gy = L(y+1)-L0`, `gl = hypot(gx, gy)`.
4. **Stroke direction:** random angle `ra = r2*2π`, `(rcx, rcy) = (cos ra, sin ra)`. If `gl > 1e-5`, the edge unit is the contour tangent `(-gy, gx)/gl` for **Sketch** and the gradient `(gx, gy)/gl` for **Bumpy Sketch**; a negative Stroke Length swaps the two styles. `dir = normalize(mix(random, edge, align))`. With flat gradient the hashed random angle is used.
5. **Cell-local stroke:** cell centre `((cx+0.5)sp, (cy+0.5)sp)`; local offsets `lx, ly`; along `ac = lx*dx + ly*dy`; across `qc = -lx*dy + ly*dx`. `sgn = sl < 0 ? -1 : 1`. Half-length `hlen = clamp(|sl|*0.25, 0.05, 1)*sp*0.5`; half-width `hwid = max(clamp(Line Thickness,0,1), 0.001)*sp*0.5`. Anchor `a0 = sgn*(r1*2-1)*max(sp*0.5-hlen, 0)`, `q0 = sgn*(r3*2-1)*max(sp*0.5-hwid, 0)`.
6. **Stroke mask:** anti-alias softness `aa = 0.6` px; `band = clamp(1 - smoothstep(hwid-aa, hwid+aa, |qc-q0|), 0, 1)`; tapered ends `taper = clamp(1 - smoothstep(0.65*hlen, hlen+aa, |ac-a0|), 0, 1)`; `cov = band*taper`. Strokes are clipped to their own square cell (no cross-cell overlap).
7. **Stroke colour:** one bilinear prepared-source tap at the anchor `(x + dx*a0 - dy*q0, y + dy*a0 + dx*q0)`; line colour = `clamp(strokeRGB * (0.5 + 0.5*Line Strength), 0, 1)`.
8. **Ink compositing:** `gain = clamp(Line Strength*2, 0, 1)`; `detail = 0.4 + 0.6*clamp(gl*4, 0, 1)`; `ink = clamp(cov*gain*detail, 0, 1)`; result straight = `mix(Background Color, line colour, ink)`.
9. **Opacity and output:** Normal => source alpha preserved, source RGB unpremultiplied; All Opaque => alpha 1, stored RGB straight; As Premult => source alpha preserved, stored RGB used without unpremultiplying. Result RGB is premultiplied by output alpha and blended with the untouched premultiplied source by the matte: `out = mix(source, sketch, matte)`.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| style | enum | "Sketch" | Sketch, Bumpy Sketch | Stroke directions tangent to edges or perpendicular (gradient). |
| frequency | float | 50 | 1..200 (cells) | Stroke density; cell spacing = clamp(min(W,H)*0.9/(frequency+8), 1, 96) px. |
| stroke_length | float | 2 | -4..4 | Stroke length in cell units; negative swaps styles and reverses anchor. |
| stroke_align | float | 0.2 | 0..1 | Mixes random cell angle toward edge direction (more parallel strokes when higher). |
| smooth_colors | float | 0 | 0..50 (px) | 5-point cross Gaussian pre-blur of prepared source (sigma px). |
| seed | float | 0 | 0..9999 | Deterministic stroke random seed. |
| jitter_frames | int | 0 | 0..100 | 0 fixed; N re-randomizes strokes every N frames. |
| background_color | color | [0.8,0.8,0.8] | — | Background over which lines are drawn. |
| line_thickness | float | 0.04 | 0..1 (cell) | Half-width = value * spacing * 0.5 px. |
| line_strength | float | 0.3 | 0..4 (x) | Ink opacity gain (strength*2 clamped) and line brightness multiplier (0.5+0.5*strength). |
| opacity | enum | "Normal" | Normal, All Opaque, As Premult | Opacity handling. |
| mask_use | enum | "Luma" | Luma, Alpha | Monochrome conversion for the optional mask. |
| blur_mask | float | 0.05 | 0..100 (px) | 5-point cross blur of the mask matte. |
| invert_mask | bool | false | — | Flips matte coverage. |
| use_mask | bool | false | — | NinoCut toggle for Mask = None: off = effect everywhere; on = blend via optional mask. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| mask | matte | no | Optional mask image (--effect-input mask=<image>), used when use_mask is on. White = sketch, black = source; missing mask applies the effect everywhere. |

## Presets

`default_sketch` (documented defaults), `bumpy_sketch`, `negative_swap`, `heavy_ink`, `pencil_light`, `smooth_charcoal`, `animated_boil`, `masked_sketch` (needs `--effect-input mask=<image>`).

## Clean-room approximations, caps and fuel

- **Stroke rasterization:** strokes are analytic tapered line segments clipped to their square brush cell instead of splatted brush textures; Line Thickness scales with cell spacing; Line Strength linearly drives both ink opacity and line brightness; flat areas keep 40% of the line ink so light texture remains visible away from edges.
- **Stroke Align direction:** higher values pull hashed cell angles toward the local edge direction (Sapphire's wording: nearby strokes become more parallel); cap 0..1.
- **Smooth Colors / Blur Mask:** interpreted as pixel Gaussian sigma with 5-point cross kernels (caps 50 px / 100 px). Mask weights 0.4 centre + 0.15 per neighbour as in sibling Sketch/AutoPaint clean-room plugins.
- **Caps:** Frequency 1..200, Stroke Length -4..4, Stroke Align 0..1, Smooth Colors 0..50, Seed 0..9999, Jitter Frames 0..100, Line Thickness 0..1, Line Strength 0..4.
- **Performance/fuel:** 2 passes (mask: 5 taps only when Use Mask on with mask; prepared source: 1 tap, or 5×4 channel reads when Smooth Colors > 0) + shader (3 prepared taps + 1 stroke tap, no dynamic loops). Early-out for matte 0. Well within SDK 1.8.0 fuel `min(2B, 200M + W*H*1024)`.
- **Not implemented:** Mocha/tracking, preset UI, OCIO, host widgets.

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\sapphire_sketch' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\sapphire_sketch' --out 'D:\fx\ninocut-fx-test\wave18\sapphire_sketch\plugin.wasm' --no-package --json
```

License MIT. Clean-room NinoCut DSL v3 implementation; Sapphire and Sketch are trademarks of Boris FX, used only to identify the documented effect.
