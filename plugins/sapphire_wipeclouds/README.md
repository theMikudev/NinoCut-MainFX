# WipeClouds

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_wipeclouds` (clean-room remake of Boris FX Sapphire 2027 **WipeClouds**, `S_WipeClouds`, category Wipe Transitions). Output is `rgba8`, same dimensions, premultiplied RGBA. Source is the foreground/first clip; required input **`to`** is the background/second clip (`--effect-input to=shot2.png`).

Animate `progress` from 0 to 1 to dissolve through drifting procedural cloud banks until `to` fills the frame.

## Wipe math and cloud texture

- **Progress** runs **0..1** (Sapphire's documented *Wipe Percent* range). **Wipe Off to Bg** (default) maps progress to the transition ratio; **Wipe On from Bg** reverses it. **Auto Trans** uses `frame/(duration_frames-1)` instead of manual Progress. The effective ratio is `pe`.
- **Cloud field**: fractal value noise over frame-width-normalized coordinates. Applied shift is `shift = Shift Start + Shift Speed * time` (seconds, so Shift Speed is in pattern cells per second). With base coordinate `nx0 = (x/width)*frequency*frequency_rel_x + shift.x`, `ny0 = (y/width)*frequency + shift.y`, octave `k` (0-based, up to `octaves` 1..10) samples `noise2(nx0*2^k, ny0*2^k, seed*97.31+5.1 + k*11.3)` with amplitude `0.5^k`; the field `v = sum(amp*noise)/sum(amp)` lies in `[0,1]`. Frequency Rel X multiplies horizontal frequency: lower values stretch the texture horizontally, higher values stretch it vertically.
- **Timing gradient** (only evaluated when Grad Add is non-zero): `g = Grad Add * (t - 0.5)` where `t` is the 0..1 projection of `(x,y)` along `grad_angle` (0 = left-to-right, 90 = top-to-bottom) normalized across the frame corners; negative Grad Add reverses the sweep.
- **Threshold**: `q = v + g`, `th = mix(-|Grad Add|/2, 1 + |Grad Add|/2, pe)`. Cloud pixels with `q <= th` reveal `to`; the mask `m_to = 1 - smoothstep(-0.003, 0.003, q - th)` adds a tiny value-space feather to avoid hard aliasing (WipeClouds documents no edge softness control).
- **Opacity**: All Opaque unpremultiplies both inputs, ignores alpha and outputs alpha 1; Normal and As Premult mix in premultiplied RGBA (alpha mixed between source and `to`).

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| progress | float | 0 | 0..1 | Wipe ratio 0..1 (Sapphire's documented Wipe Percent range is 0..1). Off to Bg: 0 shows source, 1 shows to. Ignored when Auto Trans is on. |
| transition_dir | enum | "Wipe Off to Bg" | Wipe Off to Bg, Wipe On from Bg | Wipe Off to Bg: transition from foreground/source to background/to. Wipe On from Bg: reverse direction. |
| auto_trans | bool | false | bool | Off: drive the wipe with Progress. On: compute progress from frame/(duration_frames-1) across the rendered sequence (Sapphire YES-NO popup documented default No). |
| frequency | float | 2 | 0.1..50 (cycles/frame-width) | Frequency of the clouds pattern; increase for more and smaller elements, or decrease for fewer and larger (docs default 2, range 0.1 or greater; NinoCut cap 50). |
| frequency_rel_x | float | 0.4 | 0.01..100 (x) | Relative horizontal frequency of the texture; increase to stretch it vertically or decrease to stretch it horizontally (docs default 0.4, range 0.01 or greater; NinoCut cap 100). |
| octaves | int | 8 | 1..10 (layers) | Number of summed noise layers; each octave doubles frequency and halves amplitude (docs int default 8, range 1..10). Implemented with explicit noise2 octave loop. |
| seed | float | 0.23 | 0..1000 (seed) | Random seed for the cloud noise; same seed gives repeatable results (docs default 0.23, range 0 or greater; NinoCut cap 1000). |
| shift_start | vec2 | [0, 0] | normalized offset (frame-width units) | Translation offset of the procedural cloud texture in pattern cells (docs X & Y default [0 0], range any). |
| shift_speed | vec2 | [2, 0] | normalized offset (frame-width units) | Translation speed of the texture in pattern cells per second; the applied shift is Shift Start + Shift Speed * time (docs X & Y default [2 0], range any). Set [0,0] and animate Shift Start for variable speed. |
| grad_add | float | 0 | -10..10 (x) | Adds a linear timing gradient across the frame during the wipe so the pattern sweeps across the screen. Positive values shift timing along Grad Angle; negative values reverse it (docs default 0, range -10..10; docs say positive values show the Wipe widget). Clean-room: signed gradient. |
| grad_angle | float | 0 | -360..360 (degrees) | Direction of the timing gradient in degrees: 0 = left-to-right, 90 = top-to-bottom. No effect unless Grad Add is non-zero (docs default 0, range any; NinoCut -360..360). |
| opacity | enum | "Normal" | All Opaque, Normal, As Premult | All Opaque ignores input alpha and outputs alpha 1 (straight RGB wipe); Normal outputs premultiplied RGBA mix; As Premult processes stored premultiplied RGBA with the same premultiplied mix (RGB kept <= alpha). |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Second/background clip revealed by the wipe. |

## Presets

| Preset | Description |
| --- | --- |
| start | 0%: source only (Wipe Off to Bg). |
| quarter | 25% cloud wipe with default drifting texture. |
| half | 50% cloud wipe with default drifting texture. |
| three_quarter | 75% cloud wipe. |
| fine_clouds | 50% finer 4x-frequency clouds with 8 octaves. |
| large_clouds | 50% broad soft clouds with 5 octaves and static texture. |
| diagonal_grad | 50% with a 45-degree timing gradient sweeping the cloud bank. |
| drifting | 50% with faster diagonal drift and an offset start. |
| reverse | Reverse direction at 25% progress (effective 75%). |
| full | 100%: to only. |

## Documented approximations and limits

- Sapphire documents controls/defaults but not the cloud generator, noise normalization or threshold curve. NinoCut uses the explicit fractal value-noise field with linear threshold sweep described above; exact cloud shapes differ from Sapphire.
- Shift Speed is applied as Shift Start + Shift Speed * time (pattern cells per second); Sapphire does not state the exact unit of its translation speed.
- Ranges documented only as "0 or greater" or "any" are capped for NinoCut: frequency 0.1..50, frequency_rel_x 0.01..100, seed 0..1000, grad_add -10..10, grad_angle -360..360. Octaves keeps the documented 1..10 (explicit noise2 loop, not the 8-octave fbm2 cap).
- Sapphire says Grad Add must be positive to show the Wipe widget; NinoCut has no widgets and applies the gradient with its sign across the documented -10..10 range.
- The AE-only on-screen widget toggle "Show Wipe" (default on) and the shared Sapphire Load/Save Preset, Mocha, motion blur and OCIO framework controls are host features and are not exposed.
- Single direct shader pass: per pixel one noise2 call per octave (1..10) and at most 4 nearest input reads for the opacity composite, plus the early-out path.

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
