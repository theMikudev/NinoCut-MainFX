# Etching

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_etching`. Clean-room remake of the publicly documented Boris FX Sapphire 2027 **Etching** effect (AutoPaint & HalfTone category, plug-in identifier S_Etching). No vendor code was used; internal formulas are documented clean-room choices.

## Documented Sapphire behavior

- Produces a version of the source from two sets of black-and-white lines with varying thickness, creating an etching or lithograph appearance.
- **Lines Frequency** (default 50, >= 0) sets overall line density; **Lines1 Frequency** and **Lines2 Frequency** (default 1, >= 0) scale each set.
- **Lines Angle** (default 0), **Lines1 Angle** (default 30), **Lines2 Angle** (default -20) rotate the overall pattern and each set (degrees, any).
- **Lines Shift** (default [0, 0]) shifts the pattern; the frame centre is the centre of rotation.
- **Lines Sharpness** (default 4, >= 0), **Lines Add Width** (default 0, any), **Smooth Source** (default 0, >= 0).
- **Color1** (default white) is the brighter pattern color; **Color0** (default black) is the darker line color.
- **Wave Amp** (default 0.1, >= 0), **Wave Frequency** (default 2, >= 0): waviness of both line sets.
- **Warp Amp** (default 0.04, any), **Warp Smooth** (default 0.044, >= 0): brightness-driven warping of the pattern.
- **Edges Scale** (default 0.5, >= 0), **Edges Threshold** (default 0.3, >= 0), **Edges Width** (default 0, >= 0), **Edges Sharpness** (default 3, >= 0): adds source edges to the etching pattern.
- **Opacity** (default Normal): All Opaque, Normal or As Premult.
- Optional **Mask** (Mask Use Luma/Alpha, Blur Mask default 0.05, Invert Mask).

## NinoCut clean-room math

- **Source preparation.** Normal unpremultiplies the source; All Opaque / As Premult treat the RGB as straight. Smooth Source is a bounded 5-point cross Gaussian (centre 0.4, four neighbours at sigma*0.15) with `sigma = clamp(Smooth Source, 0, 100) * 0.5 * min(width, height)` px; disabled at 0. Smoothed Rec.709 luminance `L` drives line thickness.
- **Warp.** When Warp Amp != 0, source luma is smoothed with a 4-neighbour cross (centre weight 0.4, four neighbours at 0.15 with `sigma = clamp(Warp Smooth, 0, 100) * 0.5 * min(width, height)` px). Pattern displacement is `warp_amp * smoothed_luma * min(width, height) * 0.5` px along x and 0.6x along y. Warp Amp 0 is an early-out that skips these four taps.
- **Line sets.** Set angles are `Lines Angle + Lines1 Angle` and `Lines Angle + Lines2 Angle`; cycles across the short side are `Lines Frequency * Lines1 Frequency` and `Lines Frequency * Lines2 Frequency`. Coordinates include `Lines Shift * (width, height)` plus warp displacement. Each set adds a sine wave of amplitude Wave Amp (line cycles) and Wave Frequency waves across the short side along the line-perpendicular coordinate; the second set uses a +1.7 rad phase.
- **Thickness and edge profile.** Both sets share thickness `th = clamp(0.06 + 0.50 * (1 - L) + 0.5 * Lines Add Width, 0, 1)` in line cycles. Distance to the nearest line centre is `tri = abs(fract(u) - 0.5) * 2`; line coverage = `1 - smoothstep(max(th - aa, 0), th + aa, tri)` with `aa = 0.015 + 0.30 / (1 + 2.5 * Sharpness)`. Coverage <= 0.0005 is 0 and >= 0.9995 is 1. The two sets are unioned: `ink = 1 - (1 - c1)(1 - c2)`.
- **Added edges.** Forward luminance gradient on the original source (2 taps: right, down) with `g = hypot(L(x+1,y) - L, L(x,y+1) - L)`. Threshold `ecut = max(0.005, 0.02 + 0.30 * Edges Threshold - 0.18 * Edges Width)`; edge coverage = `smoothstep(ecut, ecut + 2*eaa + 0.35*Edges Width, g)` with `eaa = 0.02 + 0.25 / (1 + 2.5 * Edges Sharpness)`. Edge ink `clamp(edge_coverage * Edges Scale, 0, 1)` is unioned into the line ink. Edges Scale 0 is an early-out skipping both taps.
- **Color, alpha, mask.** Result = `mix(Color1, Color0, ink)`. Normal preserves source alpha; All Opaque outputs alpha 1; As Premult outputs premultiplied RGBA with source alpha. Matte pass converts the optional mask to straight-RGB Rec.709 luma or alpha and blurs it with a 5-point cross Gaussian with sigma = Blur Mask pixels; result = `mix(source, etching, matte)`. Use Mask Input off or missing mask yields matte 1; Invert Mask flips it.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| lines_frequency | float | 50 | 0..500 | Overall line density across the short side. |
| lines1_frequency | float | 1 | 0..10 | First set frequency multiplier. |
| lines2_frequency | float | 1 | 0..10 | Second set frequency multiplier. |
| lines_angle | float | 0 | -360..360 | Overall pattern rotation. |
| lines1_angle | float | 30 | -360..360 | Relative angle of set 1. |
| lines2_angle | float | -20 | -360..360 | Relative angle of set 2. |
| lines_shift | vec2 | [0, 0] | frame fractions | Pattern translation. |
| lines_sharpness | float | 4 | 0..100 | Line edge sharpness. |
| lines_add_width | float | 0 | -1..1 | Adds/removes line thickness. |
| smooth_source | float | 0 | 0..100 | 5-tap source pre-blur (frame fraction). |
| color1 | color | #ffffff | color | Brighter pattern color. |
| color0 | color | #000000 | color | Darker line color. |
| wave_amp | float | 0.1 | 0..4 | Line waviness amplitude in cycles. |
| wave_frequency | float | 2 | 0..100 | Waviness frequency across the short side. |
| warp_amp | float | 0.04 | -4..4 | Brightness-driven pattern warp. |
| warp_smooth | float | 0.044 | 0..100 | Warp brightness field blur (frame fraction). |
| edges_scale | float | 0.5 | 0..8 | Strength of added source-edge ink. |
| edges_threshold | float | 0.3 | 0..8 | Edge gradient threshold. |
| edges_width | float | 0 | 0..2 | Widens/softens edge strokes. |
| edges_sharpness | float | 3 | 0..100 | Edge stroke sharpness. |
| opacity | enum | "Normal" | Normal, All Opaque, As Premult | Opacity handling. |
| use_mask / mask_use / blur_mask / invert_mask | bool/enum/float/bool | off / Luma / 0.05 / off | sigma 0..100 px | Optional mask input controls. |

## Presets

`classic_etching`, `fine_lithograph`, `coarse_linocut`, `soft_drypoint`, `crossed_static`, `clean_print`.

## Clean-room approximations and fuel

- Sapphire's actual line-set synthesis, source-detail smoothing, waviness and edge-to-line integration are undocumented. NinoCut uses two analytic sine-warped periodic line sets with luminance-driven coverage, a 4-neighbour brightness warp, and 2-tap forward gradient edges unioned into the ink.
- Open-ended Sapphire ranges are bounded (frequencies 0..500/0..10, angles +/-360, smooth/wave/warp/sharpness bounded); values are clamped at the bounds. Lines Angle etc. use the frame centre and Lines Shift in frame fractions.
- Taps per pixel: optional 5-tap Smooth Source (only when > 0), optional 4-neighbour Warp Smooth (only when Warp Amp != 0), 2 forward edge taps (only when Edges Scale > 0), and the mask pass (5 taps only when enabled and supplied). Default settings use 4 warp taps + 2 edge taps. Bounded operations stay within SDK 1.8.0 fuel limits.
- Inputs: implicit `source`; optional `mask` (matte role). Output: premultiplied RGBA8, same dimensions.
