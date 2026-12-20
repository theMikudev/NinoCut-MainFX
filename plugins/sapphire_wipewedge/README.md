# WipeWedge

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_wipewedge` (clean-room remake of Boris FX Sapphire 2027 **WipeWedge**, `S_WipeWedge`, category Wipe Transitions). Output is `rgba8`, same dimensions, premultiplied RGBA. Source is the foreground/first clip; required input **`to`** is the background/second clip (`--effect-input to=shot2.png`).

Animate `progress` from 0 to 1 to sweep one wedge shape across the frame.

## Wipe math and wedge geometry

- **Progress** runs **0..1** (Sapphire's documented *Wipe Percent* range). **Wipe Off to Bg** (default) maps progress to the transition ratio; **Wipe On from Bg** reverses it. **Auto Trans** uses `frame/(duration_frames-1)` instead of manual Progress. The effective ratio is `pe`. Exact early-outs: `pe <= 1e-6` returns raw source, `pe >= 1-1e-6` returns raw `to`.
- **Pattern coordinates**: frame-width units centered on the frame, `nx = (x-cx)/width`, `ny = (y-cy)/width` with `cx=(width-1)/2`, `cy=(height-1)/2`; rotated by `-Angle`: `px = nx*cos + ny*sin`, `py = -nx*sin + ny*cos`. At Angle 0 the wedge opens toward +px (right) with its apex on the horizontal centerline.
- **Wedge metric**: `m = |py| - k*px` with `k = Pointiness` (default 2). Every level set `m = C` is a pair of straight rays `|py| = k*px + C` meeting at the apex `px = -C/k`; the wedge region is `{m <= C}` and opens toward +px. For `C < 0` the apex lies right of the frame center (small source wedge, tip pointing left); at `C = 0` the apex is at the frame center; for `C > 0` the apex is left of center and the wedge covers most of the frame; at the extreme `C = -k*xax` the apex reaches the right frame edge and the frame is fully `to`. With `k = 0` the boundary is the flat half-plane `px = -C` (vertical line at Angle 0).
- **Threshold range**: `C0 = min(m)` and `C1 = max(m)` over the frame. `m` is linear in each quadrant/sign region, so the extrema are evaluated exactly from the four rotated frame corners `(|py| - k*px)` plus the pattern-axis crossings: the `px=0` line crosses the frame edges at `|py| = yax = min(hx/|sin|, hy/|cos|)` (value `+yax`), and the `py=0` line crosses at `px = ±xax` with `xax = min(hx/|cos|, hy/|sin|)` (values `-k*xax` at `+xax` and `+k*xax` at `-xax`), in frame-width half-extents `hx=(width-1)/(2*width)`, `hy=(height-1)/(2*width)`. `C1 = max(yax, k*xax, corner max)`, `C0 = min(-k*xax, corner min)`.
- **Wedge In** (default): the wedge region holds the **source** and shrinks. `C = mix(C1, C0, pe)`: whole frame in source at pe=0; the wedge narrows from the left corners/edges as the apex slides right; empty at pe=1.
- **Wedge Out**: the wedge region holds **`to`** and grows. `C = mix(C0, C1, pe)`: empty at pe=0, whole frame in `to` at pe=1.
- **Signed edge distance**: `s_in = (C - m) / sqrt(k^2 + 1)` (positive inside the wedge region). The border/softness coordinate is `s = s_in` for Wedge In (positive = source side) and `s = -s_in` for Wedge Out (positive = source side).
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
| auto_trans | bool | false | bool | Off: drive the wipe with Progress. On: compute progress from frame/(duration_frames-1). |
| wipe_direction | enum | Wedge In | "Wedge In" (default), "Wedge Out" | Wedge In: the wedge holds the first image (source) and shrinks. Wedge Out: the wedge holds the second image (to) and grows outwards. |
| edge_softness | float | 0 | 0..1 (frame-width fraction) | Width of the soft transition edges (docs default 0, range 0 or greater; cap 1). 0 gives a hard threshold. |
| angle | float | 0 | -360..360 (degrees) | Rotation angle of the wedge in degrees (docs default 0, range any; NinoCut -360..360). |
| pointiness | float | 2 | 0..8 (slope) | Sharpness of the wedge point: boundary slope k in \|py\| = k*px + C (docs default 2, range 0 or greater; NinoCut cap 8). 0 gives a flat half-plane boundary. |
| border_width | float | 0 | 0..1 (frame-width fraction) | If positive, draws a colored border band centered on the shifted wipe edge (docs default 0; NinoCut fraction of frame width, cap 1). |
| border_color | color | #bf0000 | color | Color of the wipe border (documented default rgb [0.75, 0, 0]). No effect unless Border Width is positive. |
| border_opacity | float | 1 | 0..1 (normalized) | Opacity of the border overlay (docs default 1, range 0..1). |
| border_softness | float | 0 | 0..1 (frame-width fraction) | Softens both edges of the border band (docs default 0, range 0 or greater; NinoCut cap 1). |
| border_shift | float | 0 | -1..1 (frame-width fraction) | Shifts the border band along the signed edge coordinate (positive moves it ahead of the wipe front toward the source side; docs default 0, range any; NinoCut -1..1). |
| border_glow | float | 0 | 0..4 (x) | Adds a glow along the border; the value determines glow brightness (docs default 0, range 0 or greater; NinoCut cap 4). |
| glow_width | float | 0.1 | 0..1 (frame-width fraction) | Width of the glowing border falloff (docs default 0.1, range 0 or greater; NinoCut fraction of frame width, cap 1). |
| width_red | float | 1 | 0..4 (x) | Scales the red glow width (docs default 1, range 0 or greater; NinoCut cap 4). |
| width_green | float | 1.2 | 0..4 (x) | Scales the green glow width (docs default 1.2, range 0 or greater; NinoCut cap 4). |
| width_blue | float | 1.4 | 0..4 (x) | Scales the blue glow width (docs default 1.4, range 0 or greater; NinoCut cap 4). |
| glow_color | color | #ffffff | color | Color of the glowing border (documented default rgb [1, 1, 1]). |
| noise_amp | float | 1 | 0..4 (x) | Amount of time-varying noise added to the glowing border (docs default 1, range 0 or greater; NinoCut cap 4; 0 disables noise sampling). |
| noise_freq | float | 16 | 0.1..20 (cycles/frame-width) | Spatial frequency of the glow noise (docs default 16, range 0.1..20). |
| noise_speed | float | 2 | -20..20 (cycles/second) | Speed at which the glow noise boils over time (docs default 2, range any; NinoCut cap -20..20). |
| opacity | enum | Normal | "All Opaque", "Normal" (default), "As Premult" | All Opaque ignores input alpha and outputs alpha 1; Normal outputs premultiplied RGBA with alpha raised to cover border/glow; As Premult processes stored premultiplied RGBA. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Second/background clip revealed by the wedge wipe. |

## Presets

| Preset | Description |
| --- | --- |
| start | 0%: source only (Wipe Off to Bg, Wedge In). |
| quarter | 25% Wedge In with soft wedge edges. |
| half | 50% Wedge In: the single source wedge has shrunk to half the frame, apex at the center. |
| wedge_out_half | 50% Wedge Out: a single to-image wedge grows from the left with its apex at the center. |
| pointy_rotated | 45% rotated 30 degrees with sharp pointiness 4. |
| blunt_half | 50% with low pointiness 0.5: a short, blunt wedge tip. |
| border_glow | 35% Wedge In with red border and blue fringe glow. |
| wedge_out_border | 40% Wedge Out with shifted soft border and white glow. |
| reverse | Reverse direction (Wipe On from Bg) at 30% progress: effective 70%, Wedge In. |
| three_quarter | 75% Wedge In: the source wedge has shrunk toward the right edge. |
| full | 100%: to only. |

## Documented approximations and fuel

- Sapphire documents controls/defaults but not internal formulas or units. NinoCut models the single wedge as the level set `|py| - Pointiness*px = C` (apex on the horizontal axis, opening toward +px at Angle 0); `Pointiness` is the boundary slope (default 2 matches the documented default). The exact orientation of Sapphire's wedge at Angle 0 (which side the tip enters from) is not documented; here Wedge In starts with the source covering the frame and the apex sweeping left-to-right.
- Ranges documented only as "0 or greater" or "any" are capped for NinoCut: edge_softness/border_width/border_softness/glow_width 0..1, angle -360..360, pointiness 0..8, border_shift -1..1, border_glow 0..4, width_* 0..4, noise_amp 0..4, noise_speed -20..20. Noise Freq keeps the documented 0.1..20.
- The AE-only on-screen widget toggles "Show Angle" (default off) and "Show Glow Width" (default off) are host UI features and are not exposed as parameters. Shared Sapphire Load/Save Preset, Mocha, motion blur and OCIO framework controls are also not exposed.
- Single direct shader pass, no spatial sampling loops; at most 8 nearest input reads/pixel (4 from `to` + border tail) plus one noise3 call when glow+noise are active. Border/glow math is skipped entirely when those parameters are zero. Low fuel cost; safe under SDK 1.8.0 fuel limits.

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
