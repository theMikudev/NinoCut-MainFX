# WipeMoire

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_wipemoire` (clean-room remake of Boris FX Sapphire 2027 **WipeMoire**, `S_WipeMoire`, category Wipe Transitions). Output is `rgba8`, same dimensions, premultiplied RGBA. Source is the foreground/first clip; required input **`to`** is the background/second clip (`--effect-input to=shot2.png`).

Animate `progress` from 0 to 1 to reveal `to` through an expanding interference pattern of two concentric ring families.

## Wipe math and moire pattern

- **Progress** runs **0..1** (Sapphire's documented *Wipe Percent* range). **Wipe Off to Bg** (default) maps progress to the transition ratio; **Wipe On from Bg** reverses it. **Auto Trans** uses `frame/(duration_frames-1)` instead of manual Progress. The effective ratio is `pe`.
- **Centers**: A Center (default [-0.208,-0.231]) and B Center (default [0.208,0.231]) are normalized offsets from the frame center in frame-width units: `cx = (width-1)/2 + center.x*width`, `cy = (height-1)/2 + center.y*width`.
- **Ring pattern**: for pattern A with pixel offset `(dx,dy)` from its center, rotate into the pattern's local axes with `Rotate` degrees `(u0 = dx*cos + dy*sin, v0 = -dx*sin + dy*cos)`, stretch horizontally `u = u0/Rel Width`, `v = v0` (Rel Width > 1 gives wider rings), and compute normalized radius `r = hypot(u,v)/width`. The ring argument in ring periods is `argA = frequency*A Rel Freq*rA - pa`; pattern B is identical with its own center, Rel Freq, Rel Width, Rotate and `pb`.
- **Phases**: `base = Phase Start + pe*Phase Speed`, `rel = Moire Phase + pe*Moire Speed`; `pa = mod(base + 0.5*rel, 1)`, `pb = mod(base - 0.5*rel, 1)`. So the relative phase difference is exactly Moire Phase (A rings shift out, B rings shift in), and integer changes of any phase reproduce the same pattern (period 1 ring).
- **Moire field**: `v = 0.5 + 0.25*(cos(2*pi*argA) + cos(2*pi*argB))` in `[0,1]`; the two ring families interfere so iso-contours form moire fringes.
- **Timing gradient** (evaluated when Grad Add is non-zero): `g = Grad Add*(t - 0.5)` with `t` the 0..1 projection along `grad_angle` normalized across the frame corners.
- **Threshold**: `q = v + g`, `th = mix(-|Grad Add|/2, 1 + |Grad Add|/2, pe)`. Signed edge distance in frame-width units is `s = (q - th) / max(frequency*2, 0.5)`: negative = wiped (`to`), positive = source side. `m_to = 1 - smoothstep(-h, h, s)` with `h = 0.5*Edge Softness` (default Edge Softness 0.02).

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| progress | float | 0 | 0..1 | Wipe ratio 0..1 (Sapphire's documented Wipe Percent range is 0..1). Off to Bg: 0 shows source, 1 shows to. Ignored when Auto Trans is on. |
| transition_dir | enum | "Wipe Off to Bg" | Wipe Off to Bg, Wipe On from Bg | Wipe Off to Bg: transition from foreground/source to background/to. Wipe On from Bg: reverse direction. |
| auto_trans | bool | false | bool | Off: drive the wipe with Progress. On: compute progress from frame/(duration_frames-1) across the rendered sequence (Sapphire YES-NO popup documented default No). |
| edge_softness | float | 0.02 | 0..1 (frame-width fraction) | Width of the soft transition edges between ring fringes (docs default 0.02, range 0 or greater; NinoCut cap 1). |
| a_center | vec2 | [-0.208, -0.231] | normalized offset (frame-width units) | Center location of the A ring pattern as a normalized offset from the frame center in frame-width units (docs X & Y default [-0.208 -0.231], range any). |
| b_center | vec2 | [0.208, 0.231] | normalized offset (frame-width units) | Center location of the B ring pattern as a normalized offset from the frame center in frame-width units (docs X & Y default [0.208 0.231], range any). |
| frequency | float | 5 | 0.5..50 (cycles/frame-width) | Frequency of the moire ring patterns; increase for more and smaller elements, decrease for fewer and larger (docs default 5, range 0.5 or greater; NinoCut cap 50). |
| phase_start | float | 0 | -100..100 (ring periods) | Start phase of the ring patterns; increase to shift outwards from the centers, decrease to shift inwards. Relative to the ring period 1/frequency, so changing by 1 gives the same result (docs default 0, range any; NinoCut -100..100). |
| phase_speed | float | 1 | -100..100 (ring periods / transition) | Automatic change in phase during the transition period (driven by effective progress) (docs default 1, range any; NinoCut -100..100). |
| moire_phase | float | 0 | -100..100 (ring periods) | Relative start phase of the two ring patterns; shifts the A rings out and the B rings in by half this amount each (relative difference = Moire Phase) (docs default 0, range any; NinoCut -100..100). |
| moire_speed | float | 0 | -100..100 (ring periods / transition) | Automatic change in the relative phase of the two ring patterns during the transition period (docs default 0, range any; NinoCut -100..100). |
| a_rel_freq | float | 1 | 0.1..10 (x) | Scales the ring frequencies of the A ring pattern (docs default 1, range 0.1 or greater; NinoCut cap 10). |
| a_rel_width | float | 1 | 0.2..10 (x) | Relative horizontal size of the A ring pattern; increase for wider ring shapes, decrease for taller ones (docs default 1, range 0.2 or greater; NinoCut cap 10). No shape effect when 1; rotation still aligns the pattern axes. |
| a_rotate | float | 0 | -360..360 (degrees) | Rotation in degrees of the A ring pattern's axes; only changes the shape when A Rel Width differs from 1 (docs default 0, range any; NinoCut -360..360). |
| b_rel_freq | float | 1 | 0.1..10 (x) | Scales the ring frequencies of the B ring pattern (docs default 1, range 0.1 or greater; NinoCut cap 10). |
| b_rel_width | float | 1 | 0.2..10 (x) | Relative horizontal size of the B ring pattern; increase for wider ring shapes, decrease for taller ones (docs default 1, range 0.2 or greater; NinoCut cap 10). |
| b_rotate | float | 0 | -360..360 (degrees) | Rotation in degrees of the B ring pattern's axes; only changes the shape when B Rel Width differs from 1 (docs default 0, range any; NinoCut -360..360). |
| grad_add | float | 0 | -10..10 (x) | Adds a linear timing gradient across the frame during the wipe so the pattern sweeps across the screen. Positive values shift timing along Grad Angle; negative values reverse it (docs default 0, range -10..10; docs say positive values show the Wipe widget). Clean-room: signed gradient. |
| grad_angle | float | 0 | -360..360 (degrees) | Direction of the timing gradient in degrees: 0 = left-to-right, 90 = top-to-bottom. No effect unless Grad Add is non-zero (docs default 0, range any; NinoCut -360..360). |
| border_width | float | 0 | 0..1 (frame-width fraction) | If positive, draws a colored border band centered on the shifted wipe edge. Clean-room NinoCut unit: fraction of frame width; 0 disables the border (docs default 0, range 0 or greater; NinoCut cap 1). |
| border_color | color | "#bf0000" | color | Color of the wipe border (Sapphire documented default rgb [0.75, 0, 0] = #bf0000). No effect unless Border Width is positive. |
| border_opacity | float | 1 | 0..1 | Opacity of the border overlay (docs default 1, range 0..1). |
| border_softness | float | 0 | 0..1 (frame-width fraction) | Softens both edges of the border band (docs default 0, range 0 or greater; NinoCut cap 1). |
| border_shift | float | 0 | -1..1 (frame-width fraction) | Shifts the border band along the signed edge coordinate s (positive moves the border ahead of the wipe front / toward the source side). Clean-room unit: frame-width fraction (docs default 0, range any; NinoCut -1..1). |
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
| quarter | 25% moire ring wipe. |
| half | 50% classic moire ring wipe. |
| half_soft | 50% moire wipe with wide soft fringes. |
| phase_sweep | 50% with faster phase and quarter moire phase offset. |
| elliptical | 50% with rotated, elliptical ring patterns of opposite stretch. |
| asymmetric_freq | 50% with different A/B ring frequencies. |
| grad_sweep | 50% with a 60-degree timing gradient sweeping the moire pattern. |
| border_glow | 50% with soft red border and white noisy glow. |
| reverse_glow | Reverse direction at 30% progress (effective 70%) with glowing border. |
| full | 100%: to only. |

## Documented approximations and limits

- Sapphire documents controls/defaults but not the ring generator, phase coupling or threshold mapping. NinoCut uses the explicit cosine ring families, sum interference field, phase equations and value-to-distance scaling described above; exact ring profiles, fringe shapes and phase speed scaling differ from Sapphire.
- Ring centers, pattern sizes and edge/border/glow widths use frame-width-normalized units. Rotate only changes ring shape when Rel Width differs from 1 (rotation of a circle is invariant).
- Ranges documented only as "0 or greater" or "any" are capped for NinoCut: edge_softness/border_width/border_softness/glow_width 0..1, frequency 0.5..50, phase_start/phase_speed/moire_phase/moire_speed -100..100, a_rel_freq/b_rel_freq 0.1..10, a_rel_width/b_rel_width 0.2..10, a_rotate/b_rotate -360..360, grad_add -10..10, grad_angle -360..360, border_shift -1..1, border_glow 0..4, width_* 0..4, noise_amp 0..4, noise_speed -20..20. Noise Freq keeps the documented 0.1..20.
- Sapphire says Grad Add must be positive to show the Wipe widget; NinoCut has no widgets and applies the gradient with its sign across the documented -10..10 range.
- The AE-only on-screen widget toggles "Show Wipe" (default on) and "Show Glow Width" (default off) and the shared Sapphire Load/Save Preset, Mocha, motion blur and OCIO framework controls are host features and are not exposed.
- Single direct shader pass: two cosine ring evaluations per pixel, optional gradient projection, at most 8 nearest input reads for border/glow/opacity plus one noise3 call when glow+noise are active.

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
