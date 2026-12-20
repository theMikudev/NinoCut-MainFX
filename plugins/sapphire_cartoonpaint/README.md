# CartoonPaint

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_cartoonpaint`. Clean-room remake of the publicly documented Boris FX Sapphire 2027 **CartoonPaint** effect (AutoPaint & HalfTone category, plug-in identifier S_CartoonPaint). No vendor code was used; internal paint rasterization, edge detection and posterize formulas are undocumented, so all formulas below are documented clean-room choices.

## Documented Sapphire behavior

- Automatically produces a cartoon, paint-brushed version of the source clip: locates edges and draws new outlines around them; colours between edges are replaced by paint brush shapes.
- **Edge**: Edge Width (default 0.02), Edge Strength (default 2), Edge Threshold (default 0.1), Edge Color (default #000000), Suppress Small Edges (default 0.5), Edge Sharpen (default 0).
- **Paint**: Frequency (default 50, range >= 0.3), Stroke Length (default 2; negative switches Van Gogh / Hairy Paint), Stroke Align (default 0.2), Smooth Colors (default 0), Seed (default 0), Jitter Frames (default 0).
- **Posterize**: Posterize Amount (default 0, 0..1), Posterize Smooth (default 0.1, 0..1), Posterize Phase (default 0; 1 equals 0).
- **Color Correct**: Saturation (default 1), Scale Lights (default 1), Offset Darks (default 0), Tint Lights (default #ffffff), Tint Darks (default #000000).
- Optional **Mask** (Mask Use Luma/Alpha, Blur Mask default 0.05, Invert Mask): white uses the result, black uses the source.

## NinoCut clean-room math

Pipeline: 5 passes + final shader in premultiplied RGBA32F passes.

1. **cp_paint (painted fill + grade).** Stroke cells are `sp = clamp(min(width,height) * 0.9 / (Frequency + 8), 1, 96)` px; each cell is hashed with Seed (+ `0.731*floor(frame/Jitter Frames)` when Jitter Frames >= 1). Stroke direction comes from a forward luminance gradient (2 nearest taps: right and down): positive Stroke Length follows the edge tangent `(-gy, gx)/|g|` (Van Gogh), negative switches to edge-perpendicular Hairy Paint `(gx, gy)/|g|`; Stroke Align mixes in the random cell direction by `align*0.85`. One displaced colour tap at the hashed anchor along the signed stroke paints the cell; it is nearest unless Smooth Colors > 0.001 (bilinear, also blended toward the centre by `(s*0.25)/(1+s*0.25)`). Straight colour then goes through saturation, per-channel posterize (`levels = mix(24, 3, Amount)`, soft threshold width `mix(0.03, 0.5, Smooth)`, phase shift; Smooth = 1 is linear) and colour correct (`(q * mix(1, Tint Lights, sqrt(luma)) + Tint Darks*(1-luma) + Offset Darks*(1-luma)) * Scale Lights`).
2. **cp_esmooth (5-tap cross).** `0.4*centre + 0.15*(left+right+up+down)` over the painted fill at radius `0.5 + 0.5*Smooth Colors` px, giving cleaner edges on the brush-painted image.
3. **cp_edge (4-tap central gradient).** Luminance gradient on cp_esmooth: `gx = 0.5*(L(x+1,y)-L(x-1,y))`, `gy = 0.5*(L(x,y+1)-L(x,y-1))`; gate `smoothstep(0, 0.004 + 0.06*Suppress Small Edges, m)`; `e = clamp(gate*(m*2*Edge Strength - Edge Threshold), 0, 1)`; Edge Sharpen raises e to `1 + 0.5*Edge Sharpen`.
4. **cp_ewide (5-tap dilation).** Maximum of cp_edge at the centre and four cross neighbours at `Edge Width * min(width,height)` px (bilinear above 0.5 px; skipped below 0.25 px).
5. **shader.** Stroke `smoothstep(0.12, 0.62, edge_wide)`; straight colour `mix(painted fill, Edge Color, s)`, premultiplied by source alpha; mask blend `mix(source, effect, matte)`. No Mix With Source exists for CartoonPaint (matching the documented control list).

The mask pass (`cp_mask`) builds the matte from straight-RGB Rec.709 luma or mask alpha; Blur Mask is a 5-point cross Gaussian (centre 0.4, four neighbours at sigma, 0.15 each). If Use Mask Input is on without a supplied mask, the matte is 1 (effect everywhere).

## Parameters

| Name | Type | Default | Range / Options |
| --- | --- | --- | --- |
| edge_width | float | 0.02 | 0..0.25 (fraction of min(width,height)) |
| edge_strength | float | 2 | 0..10 |
| edge_threshold | float | 0.1 | 0..2 |
| edge_color | color | #000000 | |
| suppress_small_edges | float | 0.5 | 0..5 |
| edge_sharpen | float | 0 | 0..10 |
| frequency | float | 50 | 0.3..200 |
| stroke_length | float | 2 | -4..4 |
| stroke_align | float | 0.2 | 0..1 |
| smooth_colors | float | 0 | 0..4 |
| seed | float | 0 | 0..9999 |
| jitter_frames | int | 0 | 0..100 |
| posterize_amount | float | 0 | 0..1 |
| posterize_smooth | float | 0.1 | 0..1 |
| posterize_phase | float | 0 | 0..1 |
| saturation | float | 1 | 0..3 |
| scale_lights | float | 1 | 0..4 |
| offset_darks | float | 0 | -1..1 |
| tint_lights | color | #ffffff | |
| tint_darks | color | #000000 | |
| use_mask / mask_use / blur_mask / invert_mask | bool/enum/float/bool | off / Luma / 0.05 / off | |

## Presets

`cartoon_paint_default`, `comic_paint`, `ink_van_gogh`, `hairy_impression`, `soft_pastel_paint`, `animated_paint`, `cyan_neon_ink`, `sepia_cartoon_paint`, `masked_cartoon_paint`.

## Clean-room approximations and fuel

- Sapphire does not publish how CartoonPaint rasterizes brush shapes, finds outlines, suppresses small edges or thresholds posterize regions. NinoCut reuses the clean-room AutoPaint stroke sampler (one hashed stroke tap per cell, not geometric stroke splatting), a 5-tap cross pre-smooth, a 4-tap central-difference gradient with smoothstep noise gate and power sharpen, and a 5-tap cross maximum dilation. Frequency, Stroke Length and Smooth Colors are bounded clean-room ranges.
- Postersize quantizes RGB channels independently to 3..24 levels; Tint Lights uses a sqrt(luma) weight and Tint Darks / Offset Darks a 1-luma weight.
- Taps: cp_paint = 2 gradient taps + 1 stroke tap; cp_esmooth = 5 sample positions; cp_edge = 4; cp_ewide = 5; shader = 2 pass-taps; mask pass = up to 5 points only when enabled. Passes: 5 + shader (limit 8). Early-outs at transparent pixels and when painting has no coverage. Safe under SDK 1.8.0 fuel limits.
- Inputs: implicit `source`; optional `mask` (matte role). Output: premultiplied RGBA8, same dimensions.
