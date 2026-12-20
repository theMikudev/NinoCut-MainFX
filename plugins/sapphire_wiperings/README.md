# WipeRings

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_wiperings` (clean-room remake of Boris FX Sapphire 2027 **WipeRings**, `S_WipeRings`, category Wipe Transitions). Output is `rgba8`, same dimensions, premultiplied RGBA. Source is the foreground/first clip; required input **`to`** is the background/second clip (`--effect-input to=shot2.png`).

Animate `progress` from 0 to 1 so concentric rings reveal `to` across the frame. Grad Add / Grad Angle and Radial Grad let the ring timing advance across the frame or outward/inward while the wipe proceeds.

## Wipe math and ring geometry

- **Progress** runs **0..1** (Sapphire's documented *Wipe Percent* range). **Wipe Off to Bg** (default) maps progress to the transition ratio; **Wipe On from Bg** reverses it. **Auto Trans** uses `frame/(duration_frames-1)` instead of manual Progress. The effective ratio is `pe`. Exact early-outs: `pe <= 1e-6` returns raw source, `pe >= 1-1e-6` returns raw `to`.
- **Center**: normalized offset from the frame center in frame-width units: `cx = (width-1)/2 + center.x*width`, `cy = (height-1)/2 + center.y*width` (default [0, 0]).
- **Pattern coordinates**: `nx = (x-cx)/width`, `ny = (y-cy)/width`, rotated by `-Rotate`: `px = nx*cos + ny*sin`, `py = -nx*sin + ny*cos`; then horizontal scaling `ux = px/Rel Width`, `uy = py`; radius `r = hypot(ux, uy)` in frame-width units. Rel Width > 1 gives wider (horizontal) rings; Rel Width = 1 is circular and Rotate has no effect.
- **Ring phase**: `phase = r*Frequency*(1 + 0.5*Bulge*r) - Shift Stripes`. The extra radial term makes the local ring wavelength grow with radius for positive Bulge (inner rings thicker than outer) and shrink for negative Bulge (outer rings thicker). **Ring coordinate** `d = 2*|fract(phase) - 0.5|` lies in 0..1: `d = 0` at each ring center, `d = 1` at the seam between rings. Frequency default 4 yields four ring periods across the frame radius.
- **Timing threshold**: `pl = pe + 4*pe*(1-pe) * (Grad Add * gt - Radial Grad * (rn - 0.5))`. `gt = clamp((fx*gdx + fy*gdy)/gspan, -0.5, 0.5)` is the frame-centered projection along **Grad Angle** normalized by the frame span `gspan = |gdx|*(width-1)/width + |gdy|*(height-1)/width`; `rn = r / rmax` is the radius normalized by the largest corner radius in pattern units. The window `4*pe*(1-pe)` vanishes at pe = 0 and 1, so endpoints stay exact. Positive **Grad Add** advances timing along Grad Angle (pattern moves across the screen); positive **Radial Grad** advances inner radii first, moving the pattern outwards from the center (negative moves it inwards).
- **Reveal rule**: a pixel is `to` where `d <= pl` (and source where `d > pl`). At pe = 0.5 with default settings each ring period reveals its middle half (`fract(phase)` in 0.25..0.75), thickening as pe grows until full coverage.
- **Signed edge distance**: `|grad d| = 2*Frequency*(1 + Bulge*r)` in frame-width units (radial approximation, ignoring the oval/rotation scale), so the border/softness coordinate is `s = (d - pl) / max(2*Frequency*(1 + Bulge*r), 1e-4)`. Positive `s` is the not-yet-revealed (source) side, negative is the `to` side.
- **Edge Softness** `e` (0..1 frame-width fraction, default 0): half-width `h = 0.5*e`; `m_to = 1 - smoothstep(-h, h, s)` when `e > 0`, else the hard test `s <= 0`.

## Border, glow and noise

- **Border Shift** `sh` evaluates the border on `q = |s - sh|` (positive shifts the border ahead of the advancing reveal front, toward the not-yet-revealed side). **Border Width** `bw` (frame-width fraction, 0..1) gives half-width `bhalf = 0.5*bw`.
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
| edge_softness | float | 0 | 0..1 (frame-width fraction) | Width of the transition edges around each ring boundary (docs default 0, range 0 or greater; NinoCut unit: fraction of frame width, cap 1). 0 gives a hard cutoff. |
| frequency | float | 4 | 0.1..64 (rings) | Frequency of the rings pattern: increase for more and smaller rings, decrease for fewer and larger ones (docs default 4, range 0.1 or greater; NinoCut cap 64). |
| rel_width | float | 1 | 0.1..20 (x) | Relative horizontal size of the rings: increase for wider rings (horizontal ovals), decrease for taller ones (docs default 1, range 0.1 or greater; NinoCut cap 20). |
| shift_stripes | float | 0 | -5..5 (cycles) | Translation of the concentric stripe (ring) pattern in ring cycles (docs default 0, range -5..5). |
| center | vec2 | [0, 0] | normalized offset, frame-width units | Center location of the ring pattern as a normalized offset from the frame center in frame-width units ([0, 0] = frame center; docs default [0 0], range any). |
| bulge | float | 0 | -1..1 (normalized) | Increase to make the inner rings thicker than the outer rings, or set negative to make the outer rings thicker (docs default 0, range -1..1). Implemented as a radial phase term F*r*(1 + 0.5*Bulge*r). |
| rotate | float | 0 | -360..360 (degrees) | Rotation angle of the ring pattern in degrees (docs default 0, range any; NinoCut -360..360). No visible effect when Rel Width = 1. |
| grad_add | float | 0 | -10..10 (x) | Adds a linear gradient along Grad Angle to the timing of the transition pattern so it moves across the screen during the wipe (docs default 0, range -10..10). Windowed by 4*pe*(1-pe) so endpoints stay exact. |
| grad_angle | float | 0 | -360..360 (degrees) | Direction of the linear wipe gradient in degrees from the right (docs default 0, range any; NinoCut -360..360). No effect unless Grad Add is non-zero. |
| radial_grad | float | 0 | -10..10 (x) | Adds a radial gradient to the timing of the rings pattern: positive moves outwards from the center during the wipe, negative moves inwards towards the center (docs default 0, range any; NinoCut -10..10). |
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
| start | 0%: source only. |
| quarter | 25% with soft ring edges. |
| half | 50%: four concentric to-image rings at default frequency 4. |
| half_shifted | 50% with the ring pattern shifted by 0.35 cycles. |
| bulge_inner | 50%, frequency 5, Bulge +0.6: thicker inner rings. |
| bulge_outer | 50%, frequency 5, Bulge -0.6: thicker outer rings. |
| oval_rotated | 50% wide rotated rings at an offset center. |
| grad_sweep | 45% with a linear timing gradient along 30 degrees. |
| radial_out | 50%, frequency 5, Radial Grad +1.5: the pattern advances outwards from the center. |
| radial_in | 50%, frequency 5, Radial Grad -1.5: the pattern advances inwards towards the center. |
| border_glow | 50% with gold border and blue fringe glow. |
| reverse | Reverse direction at 30% progress (effective 70%). |
| full | 100%: to only. |

## Documented approximations and fuel

- Sapphire documents controls/defaults but not internal formulas or units. NinoCut models rings as the periodic triangular coordinate `d = 2*|fract(phase) - 0.5|` revealed while `d <= pl`; Bulge is a radial wavelength modulation `F*r*(1 + 0.5*Bulge*r)`; Grad Add and Radial Grad use the windowed threshold formula above (documented range -10..10 for both, although the docs say Grad Angle has no effect unless Grad Add is positive, and the on-screen Wipe widget is AE/Premiere-only). The signed edge coordinate treats `|grad d| = 2*Frequency*(1+Bulge*r)` radially and ignores oval/rotation anisotropy.
- Ranges documented only as "0 or greater" or "any" are capped for NinoCut: edge_softness/border_width/border_softness/glow_width 0..1, frequency 0.1..64, rel_width 0.1..20, rotate -360..360, grad_angle -360..360, radial_grad -10..10, border_shift -1..1, border_glow 0..4, width_* 0..4, noise_amp 0..4, noise_speed -20..20. Shift Stripes keeps the documented -5..5, Bulge -1..1, Grad Add -10..10 and Noise Freq 0.1..20.
- The AE-only on-screen widget toggles "Show Wipe" (default on) and "Show Glow Width" (default off) are host UI features and are not exposed as parameters. Shared Sapphire Load/Save Preset, Mocha, motion blur and OCIO framework controls are also not exposed.
- Single direct shader pass, no spatial sampling loops; at most 8 nearest input reads/pixel (4 from `to` + border tail) plus one noise3 call when glow+noise are active. Border/glow math is skipped entirely when those parameters are zero. Low fuel cost; safe under SDK 1.8.0 fuel limits.

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
