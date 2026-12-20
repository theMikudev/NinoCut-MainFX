# WipeFlux

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_wipeflux` (clean-room remake of Boris FX Sapphire 2027 **WipeFlux**, `S_WipeFlux`, category Wipe Transitions). Output is `rgba8`, same dimensions, premultiplied RGBA. Source is the foreground/first clip; required input **`to`** is the background/second clip (`--effect-input to=shot2.png`).

Animate `progress` from 0 to 1 to grow a flux texture composed mainly of round cells until `to` fills the frame.

## Wipe math and flux field

- **Progress** runs **0..1** (Sapphire's documented *Wipe Percent* range). **Wipe Off to Bg** (default) maps progress to the transition ratio; **Wipe On from Bg** reverses it. **Auto Trans** uses `frame/(duration_frames-1)` instead of manual Progress. The effective ratio is `pe`. Exact early-outs: `pe <= 1e-6` returns the raw source, `pe >= 1-1e-6` returns raw `to`.
- **Pattern coordinates** are `(x/width)*Frequency/Freq Rel X + Shift.x` and `(y/width)*Frequency + Shift.y` (frame-width based so patterns stay square on any aspect). **Morph** adds `Morph.x*0.35*sin(phi + 1.7*py + seed)` to x and `Morph.y*0.35*cos(phi + 1.7*px + seed*1.3)` to y with `phi = time*Morph Speed*2*pi`.
- **Bubble warping**: two low-frequency value-noise fields `(wa, wb)` at frequency `Frequency*0.5/(0.25+Bubble Smooth)` are rotated by `Rotate Warp Dir` and displace the pattern coordinates by `Bubble Amount * Bubble Smooth * 2 * (wa, wb)`.
- **Flux field**: an explicit octave loop sums `noise2` over the warped coordinates (each octave doubles frequency, halves amplitude, shifts the seed) and normalizes to `v` in 0..1.
- **Round-cell shaping**: with `b = clamp(|Bubble Amount|, 0, 1)`, positive Bubble Amount blends `v` toward the billowed profile `1 - |2v - 1|` (bright round cells); negative values blend toward `|2v - 1|` (dark-centred bubbles with bright edges). Magnitudes above 1 add contrast `1 + 0.25*(|Bubble Amount| - 1)`. Bubble Amount 0 gives plain fractal flux noise.
- **Timing gradient**: with `Grad Add` non-zero, a corner-normalized projection `gt` along `Grad Angle` adds `Grad Add*(gt - 0.5)` to the pattern value. Threshold `th = mix(-|Grad Add|/2, 1 + |Grad Add|/2, pe)`.
- **Signed edge distance**: `s = (v + grad - th) / max(1.5*Frequency, 0.05)` in frame-width units. Negative `s` is wiped (`to`), positive `s` is source side. Edge Softness `e`: `m_to = 1 - smoothstep(-e/2, e/2, s)` when `e > 0`, else the hard test `s <= 0`.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| progress | float | 0 | 0..1 (normalized) | Wipe ratio 0..1 (Sapphire's documented Wipe Percent range is 0..1). Wipe Off to Bg: 0 shows source, 1 shows to. Ignored when Auto Trans is on. |
| transition_dir | enum | Wipe Off to Bg | Wipe Off to Bg, Wipe On from Bg | Wipe Off to Bg: transition from foreground/source to background/to. Wipe On from Bg: reverse direction. |
| auto_trans | bool | false | bool | Off: drive the wipe with Progress. On: compute progress from frame/(duration_frames-1) across the rendered sequence (Sapphire YES-NO popup documented default No). |
| edge_softness | float | 0 | 0..1 (frame-width fraction) | Width of the soft transition edge around the wipe boundaries (docs default 0, range 0 or greater; NinoCut cap 1). 0 gives a hard threshold. |
| frequency | float | 6 | 0.1..50 (cycles/frame-width) | Frequency of the flux pattern; increase for more and smaller elements, decrease for fewer and larger (docs default 6, range 0.1 or greater; NinoCut cap 50). |
| freq_rel_x | float | 1 | 0.1..100 (x) | Relative horizontal frequency of the flux; increase to stretch it vertically, decrease to stretch it horizontally. Implemented as horizontal frequency divided by Freq Rel X (docs default 1, range 0.1 or greater; NinoCut cap 100). |
| seed | float | 0.432 | 0..1000 (seed) | Random seed for the flux noise; same seed gives repeatable results (docs default 0.432, range 0 or greater; NinoCut cap 1000). |
| shift | vec2 | [0, 0] | vec2 | Translation of the flux pattern in pattern cells, added to the noise coordinates (docs default [0 0], range any). |
| octaves | int | 2 | 1..10 (layers) | Number of summed fractal noise layers; each octave doubles frequency and halves amplitude (docs int default 2, range 1..10). |
| bubble_amount | float | 1 | -10..10 (x) | Amplitude of the domain warping that generates bubble shapes and blend weight of the round-cell shaping; negative values generate inverted bubbles with dark centres and bright edges (docs default 1, range any; NinoCut -10..10, signed). |
| bubble_smooth | float | 0.25 | 0.008..10 (x) | Smooths the warping pattern: higher values lower the warp-noise frequency and scale the displacement (docs default 0.25, range 0.008 or greater; NinoCut cap 10). |
| rotate_warp_dir | float | 0 | -360..360 (degrees) | Rotates the direction of the bubble warping displacement; can create twisting or inverted results near 180 (docs default 0, range any; NinoCut -360..360). |
| morph | vec2 | [0, 1] | vec2 | Horizontal and vertical amplitudes of the sinusoidal undulation of the underlying noise pattern over time (docs default [0 1], range any). |
| morph_speed | float | 0.3 | -20..20 (cycles/second) | Speed at which Morph undulates the underlying noise pattern over time (docs default 0.3, range any; NinoCut -20..20). |
| grad_add | float | 0 | -10..10 (x) | Adds a linear timing gradient across the frame during the wipe so the pattern sweeps across the screen. Positive values shift timing along Grad Angle; negative values reverse it (docs default 0, range -10..10). |
| grad_angle | float | 0 | -360..360 (degrees) | Direction of the timing gradient in degrees: 0 = left-to-right, 90 = top-to-bottom. No effect unless Grad Add is non-zero (docs default 0, range any; NinoCut -360..360). |
| border_width | float | 0 | 0..1 (frame-width fraction) | If positive, draws a colored border band centered on the shifted wipe edge. Clean-room NinoCut unit: fraction of frame width; 0 disables the border (docs default 0, range 0 or greater; NinoCut cap 1). |
| border_color | color | #bf0000 | color | Color of the wipe border (Sapphire documented default rgb [0.75, 0, 0] = #bf0000). No effect unless Border Width is positive. |
| border_opacity | float | 1 | 0..1 (normalized) | Opacity of the border overlay (docs default 1, range 0..1). |
| border_softness | float | 0 | 0..1 (frame-width fraction) | Softens both edges of the border band (docs default 0, range 0 or greater; NinoCut cap 1). |
| border_shift | float | 0 | -1..1 (frame-width fraction) | Shifts the border band along the signed edge coordinate s (positive moves the border ahead of the wipe front / toward the source side). Clean-room unit: frame-width fraction (docs default 0, range any; NinoCut -1..1). |
| border_glow | float | 0 | 0..4 (x) | Adds a glow along the border of the wipe; value determines glow brightness (docs default 0, range 0 or greater; NinoCut cap 4). |
| glow_width | float | 0.1 | 0..1 (frame-width fraction) | Width of the glowing border falloff (docs default 0.1, range 0 or greater; NinoCut cap 1). |
| width_red | float | 1 | 0..4 (x) | Scales the red glow width; equal RGB widths match Glow Color, unequal widths create colored fringes (docs default 1; NinoCut cap 4). |
| width_green | float | 1.2 | 0..4 (x) | Scales the green glow width (docs default 1.2; NinoCut cap 4). |
| width_blue | float | 1.4 | 0..4 (x) | Scales the blue glow width (docs default 1.4; NinoCut cap 4). |
| glow_color | color | #ffffff | color | Color of the glowing border (Sapphire documented default rgb [1, 1, 1] = #ffffff). |
| noise_amp | float | 1 | 0..4 (x) | Amount of time-varying noise added to the glowing border (docs default 1, range 0 or greater; NinoCut cap 4; 0 disables noise sampling). |
| noise_freq | float | 16 | 0.1..20 (cycles/frame-width) | Spatial frequency of the glow noise (docs default 16, range 0.1..20). |
| noise_speed | float | 2 | -20..20 (cycles/second) | Speed at which the glow noise boils over time (docs default 2, range any; NinoCut cap -20..20). |
| opacity | enum | Normal | All Opaque, Normal, As Premult | All Opaque ignores input alpha and outputs alpha 1 (border/glow added to straight RGB); Normal outputs premultiplied RGBA (border composited over the wiped image, glow added and alpha raised to cover it); As Premult processes stored premultiplied RGBA (same premultiplied composite, RGB kept <= alpha). |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Second/background clip revealed by the wipe (`--effect-input to=<image>`). |

## Presets

| Preset | Description |
| --- | --- |
| start | 0%: source only (Wipe Off to Bg). |
| quarter | 25% with soft flux cell edges. |
| half | 50% classic round-cell flux wipe with soft edges. |
| bubble_cells | 50% larger 3-octave round bubbles (Frequency 5, Bubble Amount 1.3). |
| inverted_bubbles | 50% negative Bubble Amount with 45-degree rotated warp direction. |
| flux_warp | 50% anisotropic 4-octave flux with 90-degree warp rotation and morphing. |
| grad_sweep_glow | 50% with 45-degree timing gradient, soft red border and white noisy glow. |
| reverse_glow | Reverse direction at 30% progress (effective 70%) with glowing border. |
| full | 100%: to only. |

## Documented approximations and limits

- Sapphire documents controls and defaults but not the internal flux algorithm. NinoCut's clean-room model is domain-warped fractal value noise with billowed round-cell shaping; exact bubble placement, warping curvature and timing differ from the commercial plug-in.
- Bubble Smooth scales the warp-noise frequency as `0.5/(0.25 + Bubble Smooth)` and multiplies displacement by `Bubble Smooth`, so larger values give smoother, broader warping. Bubble Amount is clamped to -10..10 (docs: any).
- Vortex/bubble appearance is a static pattern field except for Morph; Bubble Amount and Rotate Warp Dir do not rotate the threshold itself.
- Ranges documented only as "0 or greater" or "any" are capped for NinoCut: edge_softness/border_width/border_softness/glow_width 0..1, frequency 0.1..50, freq_rel_x 0.1..100, seed 0..1000, bubble_amount -10..10, bubble_smooth 0.008..10, rotate_warp_dir -360..360, morph_speed -20..20, grad_add -10..10, grad_angle -360..360, border_shift -1..1, border_glow 0..4, width_* 0..4, noise_amp 0..4, noise_speed -20..20. Noise Freq keeps the documented 0.1..20.
- The AE-only on-screen widget toggles Show Wipe (default on) and Show Glow Width (default off) and the shared Sapphire Load/Save Preset, Mocha, motion blur and OCIO framework controls are host features and are not exposed.
- Single direct shader pass, no spatial sampling loops. Bounded work per pixel during the transition: 2 warp noise2 calls + Octaves (1..10) flux noise2 calls + 1 noise3 call when glow/noise are active; at most 8 nearest input reads (plus 2 to reads for opacity compositing). Exact 0/1 early-outs skip all field work.

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
