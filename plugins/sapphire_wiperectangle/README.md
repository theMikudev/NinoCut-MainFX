# WipeRectangle

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_wiperectangle` (clean-room remake of Boris FX Sapphire 2027 **WipeRectangle**, `S_WipeRectangle`, category Wipe Transitions). Output is `rgba8`, same dimensions, premultiplied RGBA. Source is the foreground/first clip; required input **`to`** is the background/second clip (`--effect-input to=shot2.png`).

Animate `progress` from 0 to 1 so a rectangle shrinks inwards (Rect In) or grows outwards (Rect Out).

## Wipe math and rectangle geometry

- **Progress** runs **0..1** (Sapphire's documented *Wipe Percent* range). **Wipe Off to Bg** (default) maps progress to the transition ratio; **Wipe On from Bg** reverses it. **Auto Trans** uses `frame/(duration_frames-1)` instead of manual Progress. The effective ratio is `pe`. Exact early-outs: `pe <= 1e-6` returns raw source, `pe >= 1-1e-6` returns raw `to`.
- **Center**: normalized offset from the frame center in frame-width units: center pixel `cx = (width-1)/2 + center.x*width`, `cy = (height-1)/2 + center.y*width` (default [0, 0]).
- **Pattern coordinates**: pixel offset from the rectangle center in frame-width units `nx = (x-cx)/width`, `ny = (y-cy)/width`, rotated by `-Angle`: `px = nx*cos + ny*sin`, `py = -nx*sin + ny*cos`.
- **Rectangle metric**: `d = max(|px/Rel Width|, |py|)`. The level set `d = R` is an axis-aligned-in-pattern-space rectangle of half-width `R*Rel Width` and half-height `R` (frame-width units), rotated by Angle. Larger **Rel Width** (default 1.25) makes it wider; smaller makes it thinner.
- **Threshold**: `Rmax = max(d)` over the four frame corners relative to Center (clamped >= 1e-4), so the rectangle covers the whole frame exactly at its endpoint even when rotated, offset or resized. **Rect In** (default): the rectangle holds the **source** and shrinks: `R = Rmax*(1-pe)`. **Rect Out**: the rectangle holds **`to`** and grows: `R = Rmax*pe`.
- **Signed edge distance**: `s_in = R - d` (positive inside the rectangle). The border/softness coordinate is `s = s_in` for Rect In (positive = source side) and `s = -s_in` for Rect Out (positive = source side).
- **Edge Softness** `e` (0..1 frame-width fraction, default 0): half-width `h = 0.5*e`; `m_to = 1 - smoothstep(-h, h, s)` when `e > 0`, else the hard test `s <= 0`.

## Border, glow and noise

- **Border Shift** `sh` evaluates the border on `q = |s - sh|` (positive moves it ahead of the wipe front toward the source side). **Border Width** `bw` (frame-width fraction, 0..1) gives half-width `bhalf = 0.5*bw`.
- **Border Color** default #bf0000 (Sapphire rgb [0.75, 0, 0]), **Border Opacity** 0..1 (default 1), **Border Softness** `bs` 0..1: with `bw > 0`, hard band `q <= bhalf` when `bs = 0`, otherwise `border_mask = 1 - smoothstep(bhalf - 0.5*bs, bhalf + 0.5*bs, q)`; effective border alpha `ba = border_mask * border_opacity`. The border is composited over the wiped image: `rgb = rgb_base*(1-ba) + border_color*ba`, `alpha = alpha_base*(1-ba) + ba` (in straight RGB for All Opaque).
- **Border Glow** (0..4, default 0) adds light along the border band. Distance outside the band is `g = max(q - bhalf, 0)`. Per-channel width `w_R = Glow Width * Width Red`, `w_G = Glow Width * Width Green`, `w_B = Glow Width * Width Blue` (defaults 0.1, 1, 1.2, 1.4). Channel falloff is `exp(-3*(g/w_c)^2)` (1 when `w_c = 0` and `g = 0`, otherwise 0). **Glow Color** default #ffffff.
- **Noise** (only sampled when Border Glow > 0 and Noise Amp > 0): `n = noise3((x/width)*Noise Freq, (y/width)*Noise Freq, time*Noise Speed + 17.3, 4.2)`, modulation `clamp(1 + Noise Amp*(n - 0.5), 0, 2)`. Added emission per channel is `Border Glow * falloff_c * modulation * Glow Color_c`.
- Glow emission is added to RGB; in Normal/As Premult alpha is raised to `max(alpha, max(R,G,B))` so premultiplied RGB stays <= alpha. In All Opaque RGB is clamped and alpha stays 1.
- **Early-outs**: effective ratio 0 returns the source unchanged and 1 returns `to` unchanged (raw, bypassing border/glow). Border and glow are therefore visible only during the transition `0 < pe < 1`.
- **Opacity**: All Opaque unpremultiplies both inputs, ignores alpha and outputs alpha 1; Normal and As Premult composite in premultiplied RGBA and clamp RGB into alpha.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| progress | float | 0 | 0..1 (normalized) | Wipe ratio 0..1 (Sapphire's documented Wipe Percent range is 0..1). Wipe Off to Bg: 0 shows source, 1 shows to. Ignored when Auto Trans is on. |
| transition_dir | enum | Wipe Off to Bg | "Wipe Off to Bg" (default), "Wipe On from Bg" | Wipe Off to Bg: transition from foreground/source to background/to. Wipe On from Bg: reverse direction. |
| auto_trans | bool | false | bool | Off: drive the wipe with Progress. On: compute progress from frame/(duration_frames-1) across the rendered sequence (Sapphire YES-NO popup documented default No). |
| wipe_direction | enum | Rect In | "Rect In" (default), "Rect Out" | Direction of the rectangle wipe. Rect In: the rectangle contains the first image (source) and shrinks inwards. Rect Out: the rectangle contains the second image (to) and grows outwards (docs popup default Rect In). |
| edge_softness | float | 0 | 0..1 (frame-width fraction) | Width of the transition edges around the rectangle boundary (docs default 0, range 0 or greater; NinoCut unit: fraction of frame width, cap 1). 0 gives a hard cutoff. |
| angle | float | 0 | -360..360 (degrees) | Rotation angle of the rectangle in degrees (docs default 0, range any; NinoCut -360..360). |
| rel_width | float | 1.25 | 0.02..20 (x) | Relative width of the rectangle: increase for a wider rectangle, decrease for a thinner one (docs default 1.25, range 0.02 or greater; NinoCut cap 20). |
| center | vec2 | [0, 0] | normalized offset, frame-width units | Rectangle center as a normalized offset from the frame center in frame-width units ([0, 0] = frame center; docs default [0 0], range any). The rectangle size is re-normalized to the farthest corner so the wipe endpoint still covers the whole frame. |
| border_width | float | 0 | 0..1 (frame-width fraction) | If positive, draws a colored border band centered on the shifted wipe edge (docs default 0, range 0 or greater; NinoCut unit: fraction of frame width, cap 1). 0 disables the border. |
| border_color | color | #bf0000 | color | Color of the wipe border (Sapphire documented default rgb [0.75, 0, 0] = #bf0000). No effect unless Border Width is positive. |
| border_opacity | float | 1 | 0..1 (normalized) | Opacity of the border overlay (docs default 1, range 0..1). |
| border_softness | float | 0 | 0..1 (frame-width fraction) | Softens both edges of the border band (docs default 0, range 0 or greater; NinoCut cap 1). |
| border_shift | float | 0 | -1..1 (frame-width fraction) | Shifts the border band along the signed edge coordinate (positive moves the border ahead of the wipe front toward the source side; docs default 0, range any; NinoCut -1..1). |
| border_glow | float | 0 | 0..4 (x) | Adds a glow along the border of the wipe; the value determines glow brightness (docs default 0, range 0 or greater; NinoCut cap 4). |
| glow_width | float | 0.1 | 0..1 (frame-width fraction) | Width of the glowing border falloff (docs default 0.1, range 0 or greater; NinoCut unit: fraction of frame width, cap 1). |
| width_red | float | 1 | 0..4 (x) | Scales the red glow width. Equal widths match Glow Color; unequal widths give a colored fringe (docs default 1, range 0 or greater; NinoCut cap 4). |
| width_green | float | 1.2 | 0..4 (x) | Scales the green glow width (docs default 1.2, range 0 or greater; NinoCut cap 4). |
| width_blue | float | 1.4 | 0..4 (x) | Scales the blue glow width (docs default 1.4, range 0 or greater; NinoCut cap 4). |
| glow_color | color | #ffffff | color | Color of the glowing border (Sapphire documented default rgb [1, 1, 1] = #ffffff). |
| noise_amp | float | 1 | 0..4 (x) | Amount of time-varying noise added to the glowing border (docs default 1, range 0 or greater; NinoCut cap 4; 0 disables noise sampling). |
| noise_freq | float | 16 | 0.1..20 (cycles/frame-width) | Spatial frequency of the glow noise (docs default 16, range 0.1..20). |
| noise_speed | float | 2 | -20..20 (cycles/second) | Speed at which the glow noise boils over time (docs default 2, range any; NinoCut cap -20..20). |
| opacity | enum | Normal | "All Opaque", "Normal" (default), "As Premult" | All Opaque ignores input alpha and outputs alpha 1 (border/glow added to straight RGB); Normal outputs premultiplied RGBA (border composited over the wiped image, glow added and alpha raised to cover it); As Premult processes stored premultiplied RGBA (same premultiplied composite, RGB kept <= alpha). |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Second/background clip revealed by the wipe. |

## Presets

| Preset | Description |
| --- | --- |
| start | 0%: source only (Wipe Off to Bg, Rect In). |
| quarter | 25% Rect In with soft edges. |
| half | 50% Rect In: shrinking source rectangle at default 1.25 relative width. |
| rect_out_half | 50% Rect Out: growing to-image rectangle. |
| rotated_wide | 50% rotated 30 degrees at 2.2 relative width. |
| tall_offset | 50% thin upright rectangle offset to the upper left. |
| diamond_half | 50% rotated 45 degrees (diamond-like corners) with soft edges. |
| border_glow | 40% Rect In with gold border and blue fringe glow. |
| rect_out_border | 45% Rect Out with shifted soft border and white glow. |
| reverse | Reverse direction at 30% progress (effective 70%, Rect In). |
| three_quarter | 75% Rect In: small source rectangle remaining. |
| full | 100%: to only. |

## Documented approximations and fuel

- Sapphire documents controls/defaults but not internal formulas or units. NinoCut uses an exact cornered rectangle (Chebyshev metric) rather than rounded superellipse corners; the edge coordinate `R - d` is exact as Euclidean distance only when Rel Width = 1 and is anisotropically scaled otherwise. Moving Center re-normalizes `Rmax` to the farthest corner so the effective progress still completes the wipe at the frame edges.
- Ranges documented only as "0 or greater" or "any" are capped for NinoCut: edge_softness/border_width/border_softness/glow_width 0..1, angle -360..360, rel_width 0.02..20, border_shift -1..1, border_glow 0..4, width_* 0..4, noise_amp 0..4, noise_speed -20..20. Noise Freq keeps the documented 0.1..20.
- The AE-only on-screen widget toggles "Show Angle" (default off), "Show Center" (default on) and "Show Glow Width" (default off) are host UI features and are not exposed as parameters. Shared Sapphire Load/Save Preset, Mocha, motion blur and OCIO framework controls are also not exposed.
- Single direct shader pass, no spatial sampling loops; at most 8 nearest input reads/pixel (4 from `to` + border tail) plus one noise3 call when glow+noise are active. Border/glow math is skipped entirely when those parameters are zero. Low fuel cost; safe under SDK 1.8.0 fuel limits.

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
