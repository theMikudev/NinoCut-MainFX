# Crosshatch

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_crosshatch`. Clean-room remake of the publicly documented Boris FX Sapphire 2027 **Crosshatch** effect (AutoPaint & HalfTone category, plug-in identifier S_Crosshatch). No vendor code was used; internal formulas are documented clean-room choices.

## Documented Sapphire behavior

- Simulates a pen-sketch crosshatched appearance with overlapping strokes. The source is split into four bands by luma and each band, from dark to light, gets a different stroke pattern.
- **Mode** (default CrosshatchPencil): Pencil = dark pen/pencil strokes on white paper; Chalk = white chalk strokes on dark paper.
- **Stroke Frequency** (default 100, 1..500), **Stroke Length** (default 10, >= 0.1), **Stroke Strength** (default 0.55, 0..1: 0 strokes vanish, 1 strokes everywhere), **Stroke Softness** (default 0.1, 0.001..1), **Stroke Angle** (default 45 deg, any), **Stroke Shift** (default [0,0]).
- **Animate Speed** (default 1, 0..5): subtle stroke animation; 0 is static.
- **Threshold Darks** (0.15), **Threshold Mids** (0.35), **Threshold Brights** (0.6), **Thresholds Add** (0), **Mix Threshold** (0.005): four luma bands and soft borders. Darks get double overlapping strokes (or empty dark paper in chalk mode); darker mids get denser strokes; brighter mids get sparser strokes; brights get the lightest pattern.
- **Strokes Use Source** (0..1), **Stroke Color** (default black; white in chalk mode), **Posterize Amount** (0..1), **Posterize Smooth** (0..1), **Posterize Phase** (any): stroke/source colour options.
- **Edge Strength** (0), **Edge Width** (0.002), **Edge Threshold** (0.5), **Edge Color** (black), **Suppress Small Edges** (0.5), **Edge Sharpen** (0): added cartoon-like outlines.
- **Back Style** (Solid Color or Source), **Solid Color** (default white), **Pre Blur Bg** (0): background and source pre-blur.
- **Use Source Alpha** (default 1, 0..1): cuts strokes by source alpha; 0 draws the texture everywhere.
- **Saturation** (1, >= 0), **Scale Lights** (1, >= 0), **Offset Darks** (0, any), **Tint Lights** (white), **Tint Darks** (black), **Mix With Source** (0, 0..1), **Seed** (0.123, >= 0).
- **Opacity** (default Normal): All Opaque, Normal or As Premult. Optional **Mask** (Mask Use Luma/Alpha, Blur Mask default 0.05, Invert Mask).

## NinoCut clean-room math

- **Source and pre-blur.** Normal unpremultiplies the source; All Opaque / As Premult use straight RGB (premult-encoded). Pre Blur Bg is a bounded 5-point cross Gaussian (centre 0.4, four neighbours at sigma*0.15) with `sigma = clamp(Pre Blur Bg, 0, 100) * 0.5 * min(width, height)` px; 0 skips the taps. The blurred source drives Rec.709 luma, tone bands, posterization, background and optional stroke colour.
- **Tone bands.** Adjusted thresholds are `T = clamp(T + Thresholds Add, 0, 1)` for Darks, Mids and Brights. Smoothstep borders have half-width `mt = max(Mix Threshold, 0.0005)`: `s1 = smoothstep(Td-mt, Td+mt, L)`, `s2` at `Tm`, `s3` at `Tb`. Band weights are `b0 = 1-s1`, `b1 = s1(1-s2)`, `b2 = s2(1-s3)`, `b3 = s3`.
- **Stroke lattice.** Cell = `clamp(min(width, height) * 0.9 / (Stroke Frequency + 8), 1, 96)` px. Coordinates are centred, shifted by `Stroke Shift * (width, height)`, rotated by Stroke Angle and divided by cell size into `(u, v)`. Four layers use rotations 0, +60, -60 and +90 degrees. Each layer hashes its row with `hash2` to shift dash phase along the stroke and divides the along coordinate into dash periods `seg = max(Stroke Length, 0.1) * 1.25` cells. Segment half-length = `0.42*seg*(0.35 + 0.65*Strength)*(0.8 + 0.2*hash3) + 0.18*seg*Strength^2`; ends use smoothstep half-width `0.01 + 0.22*Softness`. Across-stroke half-widths are `0.5*clamp(Strength * {1.06, 1.00, 0.92, 0.86}, 0, 1)` with edge half-width `0.006 + 0.35*Softness`. At Strength 1 the primary layers fill the cell so the pattern disappears; at 0 all strokes vanish.
- **Band coverage.** Pencil weights (layers 0..3): `b0+b1+0.95*b2`, `b0+0.9*b1`, `b0+0.8*b1`, `0.9*b0` (brights get no strokes). Chalk weights: `0.85*b1+0.95*b2+b3`, `0.7*b1+0.88*b2+b3`, `0.78*b2+b3`, `0.55*b2+b3` (darkest band gets no chalk, leaving dark paper). A boost term `smoothstep(0.78, 1.0, Strength) * Strength` is added to every layer weight (clamped 0..1) so that as Strength approaches 1, strokes also fill the normally empty band and at Strength 1 coverage is full everywhere (the hatch pattern disappears, matching the documented behavior). Layers combine by union: `ink = 1 - product(1 - wj*cj)`.
- **Animation.** `t = time * Animate Speed`; row drift `0.025*t` and along-stroke drift `0.07*t` per layer slowly slide dash rows. At Animate Speed 0 strokes are static.
- **Posterize.** Active only when Posterize Amount > 0: level count `round(mix(24, 3, Amount))`; each channel is quantized with the existing-phase soft-step helper (phase in band steps) and blended back toward the source by Posterize Smooth. Posterized source colour is used for the source background and for the source portion of strokes.
- **Edges.** When Edge Strength > 0, forward luminance gradient `g = hypot(L(x+1,y)-L, L(x,y+1)-L)` from 2 source taps. `cut = 0.015 + 0.12*Edge Threshold + 0.06*Suppress Small Edges`; `ew = 0.02 + Edge Width * min(width,height) * 0.5`; edge mask = `smoothstep(cut, cut+ew, g)`, optionally contrast-expanded by `1 + 0.8*Edge Sharpen` around 0.5. Overlay alpha = `clamp(mask * Edge Strength, 0, 1)`; Edge Color is composited over the sketch.
- **Grade.** Let `yg` = pre-grade luma. Scale Lights multiplies RGB by `sc`; Saturation scales chroma around `yg*sc`; Offset Darks adds `Offset Darks * (1 - yg)` to RGB; Tint Lights multiplies RGB by `mix(1, Tint Lights, yg)`; Tint Darks adds `Tint Darks * (1 - yg)`. Defaults are identity.
- **Mask, mix and alpha.** Matte pass blends `mix(source, graded_result, matte)`; then `mix(matte_result, source, Mix With Source)`. Final alpha: All Opaque = 1; As Premult = source alpha; Normal = `mix(1, source alpha, Use Source Alpha)`; RGB is premultiplied by final alpha. Mask pass converts the optional mask to straight-RGB Rec.709 luma or alpha and blurs it with a 5-point cross Gaussian with sigma = Blur Mask pixels. Use Mask Input off or missing mask = matte 1; Invert Mask flips it.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| mode | enum | "CrosshatchPencil" | CrosshatchPencil, CrosshatchChalk | Pencil or chalk paper/stroke polarity. |
| stroke_frequency | float | 100 | 1..500 | Stroke density (higher = finer). |
| stroke_length | float | 10 | 0.1..100 | Stroke length relative to width. |
| stroke_strength | float | 0.55 | 0..1 | Stroke size/coverage (0 vanish, 1 everywhere). |
| stroke_softness | float | 0.1 | 0.001..1 | Edge softness of strokes. |
| stroke_angle | float | 45 | -360..360 | Base stroke angle. |
| stroke_shift | vec2 | [0, 0] | frame fractions | Overall pattern translation. |
| animate_speed | float | 1 | 0..5 | Subtle stroke animation speed (0 = static). |
| threshold_darks | float | 0.15 | 0..1 | Darkest band boundary. |
| threshold_mids | float | 0.35 | 0..1 | Darker/brighter mids boundary. |
| threshold_brights | float | 0.6 | 0..1 | Brightest band start. |
| thresholds_add | float | 0 | -1..1 | Offset added to all thresholds. |
| mix_threshold | float | 0.005 | 0..0.1 | Band-border softness. |
| strokes_use_source | float | 0 | 0..1 | Blend Stroke Color toward source color. |
| stroke_color | color | #000000 | color | Stroke colour (default black for pencil). |
| posterize_amount | float | 0 | 0..1 | Source posterization amount. |
| posterize_smooth | float | 0 | 0..1 | Posterization edge smoothing. |
| posterize_phase | float | 0 | -8..8 | Posterization phase in bands. |
| edge_strength | float | 0 | 0..8 | Added edge overlay strength. |
| edge_width | float | 0.002 | 0..2 | Edge overlay width/softness. |
| edge_threshold | float | 0.5 | 0..8 | Edge gradient threshold. |
| edge_color | color | #000000 | color | Added edge color. |
| suppress_small_edges | float | 0.5 | 0..8 | Extra small-edge suppression. |
| edge_sharpen | float | 0 | 0..8 | Edge mask sharpening. |
| back_style | enum | "Solid Color" | Solid Color, Source | Background under strokes. |
| solid_color | color | #ffffff | color | Solid background color. |
| pre_blur_bg | float | 0 | 0..100 | 5-tap source pre-blur (frame fraction). |
| use_source_alpha | float | 1 | 0..1 | Alpha cut-out of strokes in Normal mode. |
| saturation | float | 1 | 0..4 | Result saturation. |
| scale_lights | float | 1 | 0..8 | Result brightness multiplier. |
| offset_darks | float | 0 | -2..2 | Additive shadow offset. |
| tint_lights | color | #ffffff | color | Highlight tint multiplier. |
| tint_darks | color | #000000 | color | Shadow tint addition. |
| mix_with_source | float | 0 | 0..1 | Blend result back toward original source. |
| seed | float | 0.123 | 0..9999 | Stroke hash seed. |
| opacity | enum | "Normal" | Normal, All Opaque, As Premult | Opacity handling. |
| use_mask / mask_use / blur_mask / invert_mask | bool/enum/float/bool | off / Luma / 0.05 / off | sigma 0..100 px | Optional mask input controls. |

## Presets

`pencil_default`, `chalk_board`, `fine_ink`, `bold_sketch`, `over_source`, `sepia_engraving`.

## Clean-room approximations and fuel

- Sapphire's real multi-stroke rasterizer, taper/pen-pressure profile, stroke-overlap simulation and animation noise are undocumented. NinoCut approximates them with four hashed analytic line lattices (0/+60/-60/+90 degrees) of segmented strokes, unioned by band-dependent weights. Strokes are rectangular bands with optional soft ends rather than tapered pen nibs.
- Default Stroke Color is black (matching the default pencil mode); Sapphire switches the default to white in chalk mode. Because one manifest has one default, set `stroke_color` to white (or use chalk_board) with CrosshatchChalk. Likewise Solid Color default is documented white; set a dark `solid_color` for chalk.
- Open-ended controls are bounded: Stroke Length 0.1..100, Animate Speed 0..5, Edge controls capped at 2..8, grade bounds as listed; values clamp at the bounds. Stroke Shift is interpreted in frame fractions, Mix Threshold in luma.
- Taps per pixel: optional 5-tap Pre Blur Bg (skipped at 0), optional 2 forward gradient taps for Edge Strength > 0 (skipped at 0), and the mask pass (5 taps only when enabled and supplied). Defaults use 0 source taps in the shader. Four hashed hatch layers cost a fixed number of hash/arithmetic ops, well inside SDK 1.8.0 fuel limits.
- Inputs: implicit `source`; optional `mask` (matte role). Output: premultiplied RGBA8, same dimensions.
