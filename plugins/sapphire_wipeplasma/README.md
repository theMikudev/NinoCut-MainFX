# WipePlasma

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_wipeplasma` (clean-room remake of Boris FX Sapphire 2027 **WipePlasma**, `S_WipePlasma`, category Wipe Transitions). Output is `rgba8`, same dimensions, premultiplied RGBA. Source is the foreground/first clip; required input **`to`** is the background/second clip (`--effect-input to=shot2.png`).

Animate `progress` from 0 to 1 to grow a moving plasma texture with tendrils until `to` fills the frame.

## Wipe math and plasma field

- **Progress** runs **0..1** (Sapphire's documented *Wipe Percent* range). **Wipe Off to Bg** (default) maps progress to the transition ratio; **Wipe On from Bg** reverses it. **Auto Trans** uses `frame/(duration_frames-1)` instead of manual Progress. The effective ratio is `pe`. Exact early-outs: `pe <= 1e-6` returns the raw source, `pe >= 1-1e-6` returns raw `to`.
- **Pattern coordinates**: `px = (x/width)*Frequency/Freq Rel X + Shift.x`, `py = (y/width)*Frequency + Shift.y`. **Phase**: `p = Phase Start + time*Phase Speed`.
- **Fractal warp field**: an explicit octave loop sums `noise3(px*2^o + 5.3*o, py*2^o - 2.1*o, 0.31*p + 1.7*o, seed + 13.7*o)` with amplitude 1, 0.5, 0.25, ... and normalizes to `n` in 0..1. The phase term in z makes the warp field evolve over time.
- **Tendrils**: `L = Layers` phase-shifted sine lines are summed with weights `wj = 1/(1+0.15*j)`, `fj = 1+0.618*j`, `j = 0..L-1`:
  `arg_j = p + 2.399963*j + 2*pi*n*(1+0.22*j) + 1.1*fj*r + 2.2*fj*Plasma Grad*gx`
  where `r = hypot(px, py)` and `gx = px*cos(Plasma Grad Angle) + py*sin(Plasma Grad Angle)`. The normalized line sum `0.5 + 0.5*sum/tw` is blended `v = 0.3*n + 0.7*lines`. With `Layers = 0` the lines are skipped and `v = n`. `Plasma Grad > 0` adds more closely spaced, angle-aligned line cycles along `gx` (zebra-like stripes).
- **Timing gradient**: with `Grad Add` non-zero, a corner-normalized projection `gt` along `Grad Angle` adds `Grad Add*(gt - 0.5)` to the field. Threshold `th = mix(-|Grad Add|/2, 1 + |Grad Add|/2, pe)` (default Grad Add is 0.5).
- **Signed edge distance**: `s = (v + grad - th) / max(1.5*Frequency, 0.05)` in frame-width units. Negative `s` is wiped (`to`), positive `s` is source side. Edge Softness `e`: `m_to = 1 - smoothstep(-e/2, e/2, s)` when `e > 0`, else the hard test `s <= 0`.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| progress | float | 0 | 0..1 (normalized) | Wipe ratio 0..1 (Sapphire's documented Wipe Percent range is 0..1). Wipe Off to Bg: 0 shows source, 1 shows to. Ignored when Auto Trans is on. |
| transition_dir | enum | Wipe Off to Bg | Wipe Off to Bg, Wipe On from Bg | Wipe Off to Bg: transition from foreground/source to background/to. Wipe On from Bg: reverse direction. |
| auto_trans | bool | false | bool | Off: drive the wipe with Progress. On: compute progress from frame/(duration_frames-1) across the rendered sequence (Sapphire YES-NO popup documented default No). |
| edge_softness | float | 0 | 0..1 (frame-width fraction) | Width of the soft transition edge around the wipe boundaries (docs default 0, range 0 or greater; NinoCut cap 1). 0 gives a hard threshold. |
| frequency | float | 4 | 0.05..50 (cycles/frame-width) | Frequency of the plasma pattern; increase for more and smaller elements, decrease for fewer and larger (docs default 4, range 0.05 or greater; NinoCut cap 50). |
| freq_rel_x | float | 1 | 0.01..100 (x) | Relative horizontal frequency of the texture; increase to stretch it vertically, decrease to stretch it horizontally. Implemented as horizontal frequency divided by Freq Rel X (docs default 1, range 0.01 or greater; NinoCut cap 100). |
| octaves | int | 4 | 1..10 (layers) | Number of summed fractal noise layers shaping the tendril warp; each octave doubles frequency and halves amplitude (docs int default 4, range 1..10). |
| seed | float | 0.12 | 0..1000 (seed) | Random seed for the plasma noise; same seed gives repeatable results (docs default 0.12, range 0 or greater; NinoCut cap 1000). |
| plasma_grad | float | 0 | 0..10 (x) | Amplitude of a gradient which aligns the plasma tendrils along Plasma Grad Angle; increase for a more zebra-like striped effect. 0 disables the aligning gradient term (docs default 0, range 0 or greater; NinoCut cap 10). |
| plasma_grad_angle | float | 0 | -360..360 (degrees) | Orients the gradient of the plasma lines; only has an effect when Plasma Grad is positive (docs default 0, range any; NinoCut -360..360). |
| layers | int | 8 | 0..16 (lines) | Number of summed layers of plasma lines; increase for a thinner, more striped tendril texture. 0 disables the line sum and uses the fractal warp field alone (docs default 8, range 0 or greater; NinoCut cap 16). |
| shift | vec2 | [0, 0] | vec2 | Translation of the plasma pattern in pattern cells, added to the noise coordinates (docs default [0 0], range any). |
| phase_start | float | 0 | -100..100 (radians) | Phase offset of the plasma lines (docs default 0, range any; NinoCut -100..100). |
| phase_speed | float | 2 | -50..50 (radians/second) | Phase speed of the plasma lines; if non-zero the lines automatically undulate over time (docs default 2, range any; NinoCut -50..50). |
| grad_add | float | 0.5 | -10..10 (x) | Adds a linear timing gradient across the frame during the wipe so the pattern sweeps across the screen. Positive values shift timing along Grad Angle; negative values reverse it (docs default 0.5, range -10..10). |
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
| quarter | 25% with soft plasma tendril edges. |
| half | 50% default layered plasma wipe with soft edges. |
| zebra | 50% zebra-like aligned stripes (Plasma Grad 3 at 30 degrees, 10 layers). |
| few_layers | 50% coarse plasma with only 3 layers and 2 octaves (Frequency 3). |
| smooth_tendrils | 50% low-frequency 5-octave warp with 6 layers (Frequency 2.5, Seed 2.4). |
| moving_phase | 50% phase-shifted plasma (Phase Start 1.5, Phase Speed 4, shifted pattern). |
| grad_sweep_glow | 50% with 45-degree timing gradient, soft red border and white noisy glow. |
| reverse_glow | Reverse direction at 30% progress (effective 70%) with glowing border. |
| full | 100%: to only. |

## Documented approximations and limits

- Sapphire documents controls and defaults but not the internal plasma algorithm. NinoCut's clean-room model is a noise3 fractal warp field driving an explicitly summed layered sine tendril field with phase animation; exact tendril shapes, motion and timing differ from the commercial plug-in.
- Plasma Grad is a non-negative gradient term (0..10, docs 0 or greater) added along Plasma Grad Angle to the line coordinate; larger values align and multiply the stripes. Plasma Grad Angle has no effect when Plasma Grad is 0.
- Layers is modelled as an integer 0..16 (summed sine layers) and clamped in the shader so fuel stays bounded; Octaves keeps the documented int range 1..10. Phase Start/Phase Speed are in radians / radians per second, capped at -100..100 and -50..50 (docs: any).
- Ranges documented only as "0 or greater" or "any" are capped for NinoCut: edge_softness/border_width/border_softness/glow_width 0..1, frequency 0.05..50, freq_rel_x 0.01..100, seed 0..1000, grad_add -10..10, grad_angle -360..360, border_shift -1..1, border_glow 0..4, width_* 0..4, noise_amp 0..4, noise_speed -20..20. Noise Freq keeps the documented 0.1..20.
- The AE-only on-screen widget toggles Show Wipe (default on) and Show Glow Width (default off) and the shared Sapphire Load/Save Preset, Mocha, motion blur and OCIO framework controls are host features and are not exposed.
- Single direct shader pass, no spatial sampling loops. Bounded work per pixel during the transition: Octaves (1..10) noise3 calls + Layers (0..16) sin calls + 1 noise3 call when glow/noise are active; at most 8 nearest input reads (plus 2 to reads for opacity compositing). Exact 0/1 early-outs skip all field work.

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
