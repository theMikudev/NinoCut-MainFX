# Cartoon

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_cartoon`. Clean-room remake of the publicly documented Boris FX Sapphire 2027 **Cartoon** effect (AutoPaint & HalfTone category, plug-in identifier S_Cartoon). No vendor code was used; internal edge detection, smoothing and posterize formulas are undocumented, so all formulas below are documented clean-room choices.

## Documented Sapphire behavior

- Creates a cartoon-style version of the source clip: detects edges and draws fresh outlines along them; colours between outlines are smoothed and can optionally be posterized to fewer values.
- **Edge**: Edge Width (default 0.02), Edge Strength (default 2), Edge Threshold (default 0.1), Edge Color (default #000000), Suppress Small Edges (default 0.5), Edge Sharpen (default 0).
- **Smooth** (default 0.1): blur amount in non-edge regions.
- **Posterize**: Posterize Amount (default 0, 0..1), Posterize Smooth (default 0.1, 0..1), Posterize Phase (default 0; phase 1 equals 0).
- **Color Correct**: Saturation (default 1), Scale Lights (default 1), Tint Lights (default #ffffff), Tint Darks (default #000000), Offset Darks (default 0), Mix With Source (default 0, 0..1).
- Optional **Mask** (Mask Use Luma/Alpha, Blur Mask default 0.05, Invert Mask): white uses the result, black uses the source.

## NinoCut clean-room math

The effect is a 5-pass + final-shader pipeline in premultiplied RGBA32F passes:

1. **ct_smooth (5-tap cross blur).** Radius `d = Smooth * 0.01 * min(width,height)` px. When d < 0.02 the stage is a pass-through; otherwise result = `0.4*centre + 0.15*(left+right+up+down)` at offset d (bilinear when d >= 0.5, nearest otherwise).
2. **ct_edge (4-tap central gradient).** Luminance (Rec.709 of premultiplied RGB) gradient `gx = 0.5*(L(x+1,y) - L(x-1,y))`, `gy = 0.5*(L(x,y+1) - L(x,y-1))`, magnitude `m = hypot(gx,gy)`. Noise gate `gate = smoothstep(0, 0.004 + 0.06*Suppress Small Edges, m)`; outline value `e = clamp(gate * (m * 2 * Edge Strength - Edge Threshold), 0, 1)`; Edge Sharpen raises it to the power `1 + 0.5*Edge Sharpen`. A forward/central gradient on premultiplied luminance also produces crisp silhouette outlines at alpha edges.
3. **ct_ewide (5-tap dilation).** Maximum of the edge image at the centre and four cross neighbours at `Edge Width * min(width,height)` px (bilinear above 0.5 px); skipped when the offset is below 0.25 px.
4. **ct_fill (posterize + colour correct).** Straight colour comes from ct_smooth. Saturation mixes each channel from luma (`mix(luma, c, Saturation)`). Posterize Amount > 0 quantizes each channel to `levels = mix(24, 3, Amount)` steps: `t = c*(levels-1) + Phase`, `q = (floor(t) + mix(smoothstep(0.5-w, 0.5+w, fract(t)), fract(t), Posterize Smooth) - Phase) / (levels-1)` with `w = mix(0.03, 0.5, Posterize Smooth)` (smooth = 1 is linear, phase 1 equals phase 0). Colour correct with `l = luma(q)`: `c = (q * mix(1, Tint Lights, sqrt(l)) + Tint Darks * (1-l) + Offset Darks * (1-l)) * Scale Lights`.
5. **shader.** Stroke `s = smoothstep(0.12, 0.62, edge_wide)`; straight colour `mix(fill, Edge Color, s)`; premultiplied by the source alpha; mask blend `mix(source, effect, matte)`; final `mix(masked, source, Mix With Source)`.

The mask pass (`ct_mask`) builds the matte from straight-RGB Rec.709 luma or mask alpha; Blur Mask is a 5-point cross Gaussian (centre 0.4, four neighbours at sigma, 0.15 each). If Use Mask Input is on without a supplied mask, the matte is 1 (effect everywhere).

## Parameters

| Name | Type | Default | Range / Options |
| --- | --- | --- | --- |
| edge_width | float | 0.02 | 0..0.25 (fraction of min(width,height)) |
| edge_strength | float | 2 | 0..10 |
| edge_threshold | float | 0.1 | 0..2 |
| edge_color | color | #000000 | |
| suppress_small_edges | float | 0.5 | 0..5 |
| edge_sharpen | float | 0 | 0..10 |
| smooth | float | 0.1 | 0..5 |
| posterize_amount | float | 0 | 0..1 |
| posterize_smooth | float | 0.1 | 0..1 |
| posterize_phase | float | 0 | 0..1 |
| saturation | float | 1 | 0..3 |
| scale_lights | float | 1 | 0..4 |
| tint_lights | color | #ffffff | |
| tint_darks | color | #000000 | |
| offset_darks | float | 0 | -1..1 |
| mix_with_source | float | 0 | 0..1 |
| use_mask / mask_use / blur_mask / invert_mask | bool/enum/float/bool | off / Luma / 0.05 / off | |

## Presets

`classic_cartoon`, `gentle_ink`, `bold_outline`, `comic_poster`, `soft_pastel`, `anime_crisp`, `sepia_print`, `night_neon`, `masked_outline`.

## Clean-room approximations and fuel

- Sapphire does not document its edge detector, edge anti-aliasing, suppression filter or colour-smoothing method. NinoCut uses a 5-tap cross blur, a 4-tap central-difference gradient on premultiplied luminance, a smoothstep noise gate (Suppress Small Edges), a power curve (Edge Sharpen) and a 5-tap cross maximum dilation (Edge Width) rather than Gaussian/derivative filters of arbitrary width. Edge Width, Edge Threshold and Suppress Small Edges are clamped to bounded ranges.
- Posterize quantizes each RGB channel independently to 3..24 levels with soft thresholds; Sapphire's palette/fewer-colours clustering is undocumented.
- Tint lights/darks use a sqrt(luma) lighter weight and 1-luma darker weight; Scale Lights multiplies the final result; Offset Darks adds gray weighted by 1-luma.
- Fuel: 5 passes + shader, at most 5 sample positions per pass (ct_smooth 5, ct_edge 4, ct_ewide 5, ct_fill 1 pass-tap, shader 2 pass-taps); early-outs at transparent pixels, Mix With Source = 1, and smooth < 0.02 px. Safe under SDK 1.8.0 fuel limits.
- Inputs: implicit `source`; optional `mask` (matte role). Output: premultiplied RGBA8, same dimensions.
