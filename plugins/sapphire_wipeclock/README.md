# WipeClock

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_wipeclock` (clean-room remake of Boris FX Sapphire 2027 **WipeClock**, `S_WipeClock`, category Wipe Transitions). Output is `rgba8`, same dimensions, premultiplied RGBA. Source is the foreground/first clip; required input **`to`** is the background/second clip (`--effect-input to=shot2.png`).

Animate `progress` from 0 to 1 to sweep a radial clock-style sector around `center` until `to` fills the frame.

## Wipe math and clock geometry

- **Progress** runs **0..1** (Sapphire's documented *Wipe Percent* range). **Wipe Off to Bg** (default) maps progress to the transition ratio; **Wipe On from Bg** reverses it. **Auto Trans** uses `frame/(duration_frames-1)` instead of manual Progress. The effective ratio is `pe`.
- **Center** is a normalized offset from the frame center in frame-width units: `cx = (width-1)/2 + center.x*width`, `cy = (height-1)/2 + center.y*width` (default [0,0]). Pixel offset `(dx,dy) = (x-cx, y-cy)`.
- **Angles** are degrees in screen coordinates (y down): 0 = right, 90 = down, 180 = left, 270 = up. Clockwise uses `a = mod(atan2(dy,dx), 2*pi)` directly; CounterCW uses `a = mod(-atan2(dy,dx), 2*pi)`. Let `open = radians(Angle Open)`, `close = radians(Angle Close)` and `delta = mod(close - open, 2*pi)` measured in the rotation direction.
- **Clock sector**: the revealed (`to`) sector grows from 0 to a full turn. Trailing edge angle `T = mod(open + pe*delta, 2*pi)`; sector width `W = pe*2*pi`. Angular offset from the trailing edge `d = mod(a - T, 2*pi)`; the pixel is inside the wiped sector when `d <= W`. With Angle Open = Angle Close (`delta = 0`) this is a classic single rotating edge starting at Angle Open. With Angle Open = 0 and Angle Close = 180 the trailing edge rotates 180 degrees while the leading edge rotates 540 degrees, giving a double-edged clock wipe whose 180-degree wedge rotates clockwise while widening.
- **Signed edge distance**: radius in frame-widths `r = hypot(dx,dy)/width`. Inside the sector `s = -min(d, W-d)*r`; outside `s = min(d-W, 2*pi-d)*r`. Negative `s` is wiped (`to`), positive `s` is source side; `s` is an arc-length distance in frame-width units, so it narrows naturally toward the center.
- **Edge Softness** `e` (0..1 frame-width fraction, default 0): half-width `h = 0.5*e`; `m_to = 1 - smoothstep(-h, h, s)` when `e > 0`, else the hard test `s <= 0`.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| progress | float | 0 | 0..1 | Wipe ratio 0..1 (Sapphire's documented Wipe Percent range is 0..1). Off to Bg: 0 shows source, 1 shows to. Ignored when Auto Trans is on. |
| transition_dir | enum | "Wipe Off to Bg" | Wipe Off to Bg, Wipe On from Bg | Wipe Off to Bg: transition from foreground/source to background/to. Wipe On from Bg: reverse direction. |
| auto_trans | bool | false | bool | Off: drive the wipe with Progress. On: compute progress from frame/(duration_frames-1) across the rendered sequence (Sapphire YES-NO popup documented default No). |
| wipe_dir | enum | "Clockwise" | Clockwise, CounterCW | Direction of the edge rotation (Sapphire popup 'Direction'): Clockwise wipes with edges rotating clockwise; CounterCW rotates counter-clockwise. |
| edge_softness | float | 0 | 0..1 (frame-width fraction) | Width of the soft transition edge along the radial clock edges (docs default 0, range 0 or greater; NinoCut cap 1; 0 gives a hard cutoff). |
| angle_open | float | 0 | -360..360 (degrees) | Angle in degrees at which the wipe opens at the start; 0 = right, 90 = down, 180 = left, 270 = up in screen coordinates (docs default 0, range any; NinoCut -360..360). |
| angle_close | float | 0 | -360..360 (degrees) | Angle in degrees at which the wipe closes at the finish. Equal to Angle Open gives a single rotating edge; e.g. 180 for a double-edged clock wipe where both edges rotate (docs default 0, range any; NinoCut -360..360). |
| center | vec2 | [0, 0] | normalized offset (frame-width units) | Clock center as a normalized offset from the frame center in frame-width units ([0,0] = frame center; docs default [0 0], range any). |
| border_width | float | 0 | 0..1 (frame-width fraction) | If positive, draws a colored border band centered on the shifted wipe edge. Clean-room NinoCut unit: fraction of frame width; 0 disables the border (docs default 0, range 0 or greater; NinoCut cap 1). |
| border_color | color | "#bf0000" | color | Color of the wipe border (Sapphire documented default rgb [0.75, 0, 0] = #bf0000). No effect unless Border Width is positive. |
| border_opacity | float | 1 | 0..1 | Opacity of the border overlay (docs default 1, range 0..1). |
| border_softness | float | 0 | 0..1 (frame-width fraction) | Softens both edges of the border band (docs default 0, range 0 or greater; NinoCut cap 1). |
| border_shift | float | 0 | -1..1 (frame-width fraction) | Shifts the border band along the signed arc-length edge coordinate s (positive moves the border ahead of the wipe front / into the un-wiped sector). Clean-room unit: frame-width fraction (docs default 0, range any, limited within Edge Softness for clock wipes in Sapphire; NinoCut -1..1). |
| border_glow | float | 0 | 0..4 (x) | Adds a glow along the border of the wipe; value determines glow brightness (docs default 0, range 0 or greater; NinoCut cap 4). |
| glow_width | float | 0.1 | 0..1 (frame-width fraction) | Width of the glowing border falloff (docs default 0.1, range 0 or greater; NinoCut cap 1). |
| width_red | float | 1 | 0..4 (x) | Scales the red glow width; equal RGB widths match Glow Color, unequal widths create colored fringes (docs default 1). |
| width_green | float | 1.2 | 0..4 (x) | Scales the green glow width (docs default 1.2). |
| width_blue | float | 1.4 | 0..4 (x) | Scales the blue glow width (docs default 1.4). |
| glow_color | color | "#ffffff" | color | Color of the glowing border (Sapphire documented default rgb [1, 1, 1] = #ffffff). |
| noise_amp | float | 1 | 0..4 (x) | Amount of time-varying noise added to the glowing border (docs default 1, range 0 or greater; NinoCut cap 4; 0 disables noise sampling). |
| noise_freq | float | 16 | 0.1..20 (cycles/frame) | Spatial frequency of the glow noise (docs default 16, range 0.1..20). |
| noise_speed | float | 2 | -20..20 (cycles/second) | Speed at which the glow noise boils over time (docs default 2, range any; NinoCut cap -20..20). |
| opacity | enum | "Normal" | All Opaque, Normal, As Premult | All Opaque ignores input alpha and outputs alpha 1 (border/glow added to straight RGB); Normal outputs premultiplied RGBA (border composited over the wiped image, glow added and alpha raised to cover it); As Premult processes stored premultiplied RGBA (same premultiplied composite, RGB kept <= alpha). |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Second/background clip revealed by the wipe. |

## Presets

| Preset | Description |
| --- | --- |
| start | 0%: source only (Wipe Off to Bg). |
| quarter | 25% clockwise single-edge clock wipe with slight softness. |
| half | 50% clockwise single-edge clock wipe with slight softness. |
| half_soft | 50% clockwise clock wipe with wide soft edges. |
| double_edge | 50% double-edged clock wipe (Angle Close 180) with red border and glow. |
| countercw_half | 50% counter-clockwise clock wipe. |
| offset_border | 50% wipe around an offset center with translucent gold border shifted ahead. |
| open_close_45 | 50% double-edged wipe opening at 45 degrees and closing at 225 degrees. |
| reverse_glow | Reverse direction at 25% progress (effective 75%) with glowing border. |
| three_quarter | 75% clockwise single-edge clock wipe. |
| full | 100%: to only. |

## Documented approximations and limits

- Sapphire documents controls/defaults but not the internal angle progression. NinoCut models the clock as a growing sector whose trailing edge starts at Angle Open and advances `pe*delta` while the leading edge adds `pe*360`; this reproduces single-edge wipes (Angle Open = Angle Close) and double-edged wipes (e.g. Angle Close = Angle Open + 180) with both edges rotating when Open != Close.
- Edge Softness, border, glow and shift widths are measured along arc length in frame-width fractions (not pixels or degrees). Sapphire limits Border Shift to within Edge Softness for clock wipes; NinoCut keeps the shared -1..1 shift range without that extra clamp.
- Ranges documented only as "0 or greater" or "any" are capped for NinoCut: edge_softness/border_width/border_softness/glow_width 0..1, angle_open/angle_close/grad_angle -360..360, border_shift -1..1, border_glow 0..4, width_* 0..4, noise_amp 0..4, noise_speed -20..20. Noise Freq keeps the documented 0.1..20.
- The AE-only on-screen widget toggles "Show Center" (default on) and "Show Glow Width" (default off) and the shared Sapphire Load/Save Preset, Mocha, motion blur and OCIO framework controls are host features and are not exposed.
- Single direct shader pass, no spatial sampling loops; at most 8 nearest input reads/pixel plus one noise3 call when glow+noise are active.

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
