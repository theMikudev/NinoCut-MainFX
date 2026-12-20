# WipeBlobs

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_wipeblobs` (clean-room remake of Boris FX Sapphire 2027 **WipeBlobs**, `S_WipeBlobs`, category Wipe Transitions). Output is `rgba8`, same dimensions, premultiplied RGBA. Source is the foreground/first clip; required input **`to`** is the background/second clip (`--effect-input to=shot2.png`).

Animate `progress` from 0 to 1 to let a field of blobs grow and merge until `to` fills the frame.

## Wipe math and blob pattern

- **Progress** runs **0..1** (Sapphire's documented *Wipe Percent* range). **Wipe Off to Bg** (default) maps progress to the transition ratio; **Wipe On from Bg** reverses it. **Auto Trans** uses `frame/(duration_frames-1)` instead of manual Progress. The effective ratio is `pe`.
- **Blob field**: fractal value noise over frame-width-normalized coordinates. With base coordinate `nx0 = (x/width)*frequency/rel_width + shift.x`, `ny0 = (y/width)*frequency + shift.y`, octave `k` (0-based, up to `octaves` 1..10) samples `noise2(nx0*2^k, ny0*2^k, seed*97.31+3.7 + k*13.7)` with amplitude `0.5^k`; the field `v = sum(amp*noise) / sum(amp)` lies in `[0,1]`. Rel Width > 1 divides horizontal frequency, giving wider blobs; Shift translates the pattern in cells.
- **Timing gradient** (only evaluated when Grad Add is non-zero): `g = Grad Add * (t - 0.5)` where `t` is the 0..1 projection of `(x,y)` along `grad_angle` (0 = left-to-right, 90 = top-to-bottom) normalized across the frame corners; negative Grad Add reverses the sweep.
- **Threshold**: `q = v + g`, `th = mix(-|Grad Add|/2, 1 + |Grad Add|/2, pe)`. Signed edge distance in frame-width units is `s = (q - th) / max(frequency*1.5, 0.05)`: negative `s` is wiped (`to`), positive `s` is source side. `m_to = 1 - smoothstep(-h, h, s)` with `h = 0.5*Edge Softness`; at Edge Softness 0 it is the hard test `s <= 0`.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| progress | float | 0 | 0..1 | Wipe ratio 0..1 (Sapphire's documented Wipe Percent range is 0..1). Off to Bg: 0 shows source, 1 shows to. Ignored when Auto Trans is on. |
| transition_dir | enum | "Wipe Off to Bg" | Wipe Off to Bg, Wipe On from Bg | Wipe Off to Bg: transition from foreground/source to background/to. Wipe On from Bg: reverse direction. |
| auto_trans | bool | false | bool | Off: drive the wipe with Progress. On: compute progress from frame/(duration_frames-1) across the rendered sequence (Sapphire YES-NO popup documented default No). |
| edge_softness | float | 0 | 0..1 (frame-width fraction) | Width of the soft transition edge around blob boundaries (docs default 0, range 0 or greater; NinoCut cap 1). 0 gives a hard threshold. |
| frequency | float | 6 | 0.1..50 (cycles/frame-width) | Frequency of the blobs pattern; increase for more and smaller blobs, decrease for fewer and larger (docs default 6, range 0.1 or greater; NinoCut cap 50). |
| rel_width | float | 1 | 0.01..100 (x) | Relative horizontal size of the blobs; increase for wider blobs, decrease for taller ones (docs default 1, range 0.01 or greater; NinoCut cap 100). Implemented as horizontal frequency divided by Rel Width. |
| octaves | int | 1 | 1..10 (layers) | Number of summed noise layers; each octave doubles frequency and halves amplitude (docs int default 1, range 1..10). Implemented with explicit noise2 octave loop. |
| seed | float | 0.432 | 0..1000 (seed) | Random seed for the blob noise; same seed gives repeatable results (docs default 0.432, range 0 or greater; NinoCut cap 1000). |
| shift | vec2 | [0, 0] | normalized offset (frame-width units) | Translation of the blobs pattern in pattern cells, added to the noise coordinates (docs X & Y default [0 0], range any). |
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
| quarter | 25% with soft blob edges. |
| half | 50% classic blob wipe with soft edges. |
| three_quarter | 75% with soft blob edges. |
| soft_blobs | 50% large blobs with wide softness and 3 octaves. |
| fine_fractal | 50% fine 5-octave fractal blobs, wider than tall. |
| grad_sweep | 50% with a 45-degree timing gradient sweeping the pattern. |
| border_glow | 50% with soft red border and white noisy glow. |
| reverse_glow | Reverse direction at 30% progress (effective 70%) with glowing border. |
| full | 100%: to only. |

## Documented approximations and limits

- Sapphire documents controls, defaults and ranges but not the internal blob generator. NinoCut uses the explicit fractal value-noise field, signed timing gradient, linear threshold sweep and frame-width-normalized edge distance described above; exact blob shapes differ from Sapphire.
- Ranges documented only as "0 or greater" or "any" are capped for NinoCut: edge_softness/border_width/border_softness/glow_width 0..1, frequency 0.1..50, rel_width 0.01..100, seed 0..1000, grad_angle -360..360, border_shift -1..1, border_glow 0..4, width_* 0..4, noise_amp 0..4, noise_speed -20..20. Octaves keeps the documented 1..10 (explicit noise2 loop, not the 8-octave fbm2 cap). Noise Freq keeps the documented 0.1..20.
- Sapphire says Grad Add must be positive to show the Wipe on-screen widget; NinoCut has no widgets and applies the gradient with its sign (negative reverses the sweep) across the full documented -10..10 range.
- The AE-only on-screen widget toggles "Show Wipe" (default on) and "Show Glow Width" (default off) and the shared Sapphire Load/Save Preset, Mocha, motion blur and OCIO framework controls are host features and are not exposed.
- Single direct shader pass: per pixel one noise2 call per octave (1..10) plus one noise3 call only when Border Glow > 0 and Noise Amp > 0; at most 8 nearest input reads for border/glow/opacity plus the early-out path.

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
