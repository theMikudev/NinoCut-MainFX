# WipeStar

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_wipestar` (clean-room remake of Boris FX Sapphire 2027 **WipeStar**, `S_WipeStar`, category Wipe Transitions). Output is `rgba8`, same dimensions, premultiplied RGBA. Source is the foreground/first clip; required input **`to`** is the background/second clip (`--effect-input to=shot2.png`).

Animate `progress` from 0 to 1 so a star-shaped wipe shrinks inwards (Star In) or grows outwards (Star Out).

## Wipe math and star geometry

- **Progress** runs **0..1** (Sapphire's documented *Wipe Percent* range). **Wipe Off to Bg** (default) maps progress to the transition ratio; **Wipe On from Bg** reverses it. **Auto Trans** uses `frame/(duration_frames-1)` instead of manual Progress. The effective ratio is `pe`. Exact early-outs: `pe <= 1e-6` returns raw source, `pe >= 1-1e-6` returns raw `to`.
- **Center**: normalized offset from the frame center in frame-width units: `cx = (width-1)/2 + center.x*width`, `cy = (height-1)/2 + center.y*width` (default [0, 0]).
- **Pattern coordinates**: `nx = (x-cx)/width`, `ny = (y-cy)/width`, rotated by `-Angle`: `px = nx*cos + ny*sin`, `py = -nx*sin + ny*cos`; horizontal scaling `ux = px/Rel Width`, `uy = py`. Radius `r = hypot(ux, uy)` and polar angle `theta = atan2(uy, ux)`.
- **Star polygon boundary**: with `n = Points` (integer 3..16, default 5), `alpha = pi/n`, and valley ratio `t = 1/(1 + Pointiness)` (default Pointiness 1.1 gives t ≈ 0.476; Pointiness 0 gives t = 1): the local angle is `theta_local = |fract(theta/(2*alpha) + 0.5) - 0.5| * 2*alpha` in [0, alpha], folded to the nearest tip (theta_local = 0) or valley (theta_local = alpha). The boundary radius factor is `shape(theta) = t*sin(alpha) / (t*sin(alpha)*cos(theta_local) + (1 - t*cos(alpha))*sin(theta_local))`, so each edge is the straight chord between a tip at radius `R` and the adjacent valley at radius `R*t`. A tip points along +x at Angle 0. At t = 1 the boundary is a regular 2n-gon; smaller t gives deeper valleys and sharper spikes.
- **Threshold**: `Rmax = max(r / shape(theta))` over the four frame corners relative to Center (clamped >= 1e-4), so the star reaches the far corners exactly at its endpoint even when rotated, stretched or offset. **Star In** (default): the star holds the **source** and shrinks: `R = Rmax*(1-pe)`. **Star Out**: the star holds **`to`** and grows: `R = Rmax*pe`.
- **Signed edge coordinate**: `s_in = R*shape(theta) - r` (positive inside the star; radial first-order distance in frame-width units, exact along the ray). The border/softness coordinate is `s = s_in` for Star In (positive = source side) and `s = -s_in` for Star Out (positive = source side).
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
| wipe_direction | enum | Star In | "Star In" (default), "Star Out" | Direction of the star wipe. Star In: the star contains the first image (source) and shrinks inwards. Star Out: the star contains the second image (to) and grows outwards (docs popup default Star In). |
| edge_softness | float | 0 | 0..1 (frame-width fraction) | Width of the transition edges around the star outline (docs default 0, range 0 or greater; NinoCut unit: fraction of frame width, cap 1). 0 gives a hard cutoff. |
| points | int | 5 | 3..16 | Number of points in the star (docs integer default 5, range 3 or greater; NinoCut cap 16). |
| pointiness | float | 1.1 | 0..8 (x) | Pointiness of the star: increase for sharp spikes, decrease for more regular polygonal shapes (docs default 1.1, range 0 or greater; NinoCut cap 8). Implemented as valley-to-tip radius ratio t = 1/(1 + Pointiness): 0 gives a regular 2*Points-gon, larger values deepen the valleys. |
| angle | float | 0 | -360..360 (degrees) | Rotation angle of the star in degrees (docs default 0, range any; NinoCut -360..360). |
| rel_width | float | 1 | 0.1..20 (x) | Relative horizontal size of the star: increase for a wider star, decrease for a taller one (docs default 1, range 0.1 or greater; NinoCut cap 20). |
| center | vec2 | [0, 0] | normalized offset, frame-width units | Star center as a normalized offset from the frame center in frame-width units ([0, 0] = frame center; docs default [0 0], range any). The star tip radius is re-normalized to the farthest frame corner so endpoints stay exact. |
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
| start | 0%: source only (Wipe Off to Bg, Star In). |
| quarter | 25% Star In with soft edges. |
| half | 50% Star In: five-pointed source star shrinking toward the center. |
| star_out_half | 50% Star Out: growing five-pointed to-image star. |
| seven_points | 50% Star In with 7 points. |
| sharp_six | 50% Star Out with 6 points and sharp pointiness 3. |
| blunt_polygon | 50% with pointiness 0: regular polygon-like star with 5 points. |
| rotated_wide | 45% rotated 18 degrees, 1.6x wider star. |
| offset_wide | 50% wide star at an offset center. |
| border_glow | 45% Star In with gold border and blue fringe glow. |
| star_out_border | 40% Star Out with shifted soft border and white glow. |
| reverse | Reverse direction at 30% progress (effective 70%, Star In). |
| three_quarter | 75% Star In: small source star remaining. |
| full | 100%: to only. |

## Documented approximations and fuel

- Sapphire documents controls/defaults but not internal formulas or units. NinoCut builds a straight-edged star polygon {n/t} in rotated pattern space; `Pointiness` maps to the valley/tip ratio `t = 1/(1 + Pointiness)` so 0 gives the most regular polygon-like outline and larger values sharpen the spikes. The signed edge coordinate is the radial difference `R*shape(theta) - r` (first-order distance, approximate at glancing edge angles). Moving Center re-normalizes `Rmax` to the farthest corner.
- Ranges documented only as "0 or greater" or "any" are capped for NinoCut: edge_softness/border_width/border_softness/glow_width 0..1, points 3..16, pointiness 0..8, angle -360..360, rel_width 0.1..20, border_shift -1..1, border_glow 0..4, width_* 0..4, noise_amp 0..4, noise_speed -20..20. Noise Freq keeps the documented 0.1..20.
- The AE-only on-screen widget toggles "Show Angle" (default off), "Show Center" (default on) and "Show Glow Width" (default off) are host UI features and are not exposed as parameters. Shared Sapphire Load/Save Preset, Mocha, motion blur and OCIO framework controls are also not exposed.
- Single direct shader pass, no spatial sampling loops; at most 8 nearest input reads/pixel (4 from `to` + border tail) plus one noise3 call when glow+noise are active. Border/glow math is skipped entirely when those parameters are zero. Low fuel cost; safe under SDK 1.8.0 fuel limits.

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
