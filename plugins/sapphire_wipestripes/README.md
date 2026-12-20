# WipeStripes

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_wipestripes` (clean-room remake of Boris FX Sapphire 2027 **WipeStripes**, `S_WipeStripes`, category Wipe Transitions). Output is `rgba8`, same dimensions, premultiplied RGBA. Source is the foreground/first clip; required input **`to`** is the background/second clip (`--effect-input to=shot2.png`).

## Transition model

- **Progress** runs **0..1** (Sapphire's documented *Wipe Percent* range). **Wipe Off to Bg** (default) maps progress to the transition ratio; **Wipe On from Bg** reverses it. **Auto Trans** uses `frame/(duration_frames-1)` instead of manual Progress. The effective ratio is `pe`.
- **Early-outs**: `pe <= 0.000001` returns the source unchanged; `pe >= 0.999999` returns `to` unchanged (nearest samples). Border, glow and pattern masks are therefore evaluated only during the open interval `0 < pe < 1`.
- **Opacity**: All Opaque unpremultiplies both inputs, ignores alpha and outputs alpha 1; Normal and As Premult composite in premultiplied RGBA and clamp RGB into alpha.

## Pattern math

- **Pattern coordinates**: centered frame-width coordinates `u = (x - (width-1)/2)/width`, `v = (y - (height-1)/2)/width`. The stripe normal is `proj = u*cos(Angle) + v*sin(Angle)`; Angle 0 therefore produces vertical stripes (bands varying left-to-right) and Angle 45 produces diagonal stripes. **Frequency** is the number of stripe periods across the frame width. The pattern phase is `phase = proj*frequency - ShiftStripes`; **Shift Stripes** translates the stripes along their normal in stripe periods (1.0 = one full period).
- **Stripe growth**: within each period, `fq = fract(phase) - 0.5` is the offset from the stripe centerline. The normalized distance from the centerline is `d = 2*|fq|` (0 at the centerline, 1 at the period boundary). Each stripe reveals `to` as a centered band whose radius in `d` units is `rad = pl`. At `pl = 0` stripes have zero width (source); at `pl = 1` they fill each period (to). Stripes therefore grow in parallel from their centerlines.
- **Signed edge distance**: `s = (d - pl) * 0.5 / frequency` in frame-width units (negative inside each growing `to` stripe, positive in the remaining source gap). **Edge Softness** `soft` in 0..1 gives half-width `h = 0.5*soft`; the mask amount of `to` is `1 - smoothstep(-h, h, s)`. With `soft = 0` (or `<= 1e-6`) the boundary is a hard cutoff `s <= 0`.
- **Grad Add / Grad Angle**: `gt` is the normalized frame projection along Grad Angle in [-0.5, 0.5] (`0 = left-to-right`, `90 = top-to-bottom`), and local progress is `pl = clamp(pe + GradAdd * gt * 4*pe*(1-pe), 0, 1)`. The envelope peaks at mid-transition and is zero at both endpoints, so stripe timing advances on one side of the frame and lags on the other; Grad Add = 0 is uniform.

## Border, glow and noise

- Signed edge coordinate is `s` from the pattern math above (negative inside the pattern shape, positive outside). **Border Shift** `sh` shifts the border to `s - sh`; `q = |s - sh|`. **Border Width** `bw` (frame-width fraction, 0..1) gives half-width `bhalf = 0.5*bw`.
- **Border Color** default #bf0000 (Sapphire rgb [0.75, 0, 0]), **Border Opacity** 0..1 (default 1), **Border Softness** `bs` 0..1: with `bw > 0`, the hard band is `q <= bhalf` when `bs = 0`, otherwise `border_mask = 1 - smoothstep(bhalf - 0.5*bs, bhalf + 0.5*bs, q)`; effective border alpha `ba = border_mask * border_opacity`. The border is composited over the wiped image: `rgb = rgb_base*(1-ba) + border_color*ba`, `alpha = alpha_base*(1-ba) + ba` (straight RGB for All Opaque).
- **Border Glow** (0..4, default 0) adds light along the border band. Distance outside the band is `g = max(q - bhalf, 0)`. Per-channel width `w_R = GlowWidth * WidthRed`, `w_G = GlowWidth * WidthGreen`, `w_B = GlowWidth * WidthBlue` (defaults 0.1, 1, 1.2, 1.4). Channel falloff is `exp(-3*(g/w_c)^2)` (1 when `w_c = 0` and `g = 0`, otherwise 0). **Glow Color** default #ffffff.
- **Noise** (sampled only when Border Glow > 0 and Noise Amp > 0): `n = noise3((x/width)*NoiseFreq, (y/width)*NoiseFreq, time*NoiseSpeed + 17.3, 4.2)`, modulation `clamp(1 + NoiseAmp*(n - 0.5), 0, 2)` (Noise Amp default 1 gives roughly 0.5..1.5). Added emission per channel is `BorderGlow * falloff_c * modulation * GlowColor_c`.
- Glow emission is added to RGB; in Normal/As Premult alpha is raised to `max(alpha, max(R,G,B))` so premultiplied RGB stays <= alpha. In All Opaque RGB is clamped and alpha stays 1.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| progress | float | 0 | 0..1 | Wipe ratio 0..1 (Sapphire's documented Wipe Percent range is 0..1). Wipe Off to Bg: 0 shows source, 1 shows to. Ignored when Auto Trans is on. |
| transition_dir | enum | Wipe Off to Bg | "Wipe Off to Bg", "Wipe On from Bg" | Wipe Off to Bg: transition from foreground/source to background/to. Wipe On from Bg: reverse direction. |
| auto_trans | bool | false | bool | Off: drive the wipe with Progress. On: compute progress from frame/(duration_frames-1) across the rendered sequence (Sapphire YES-NO popup documented default No). |
| angle | float | 45 | -360..360 | Rotation of the overall stripes pattern in degrees; 0 gives vertical stripes, 45 diagonal stripes (docs default 45, range any; NinoCut -360..360). |
| frequency | float | 6 | 0.1..64 | Number of stripe periods across the frame width; increase for more, narrower stripes (docs default 6, range 0.1 or greater; NinoCut cap 64). |
| shift_stripes | float | 0 | -100..100 | Translation of the stripe pattern along its normal in stripe periods (adds phase; docs default 0, range any; NinoCut -100..100). |
| edge_softness | float | 0 | 0..1 | Width of the soft transition edge around each pattern boundary in frame-width units (docs default 0, range 0 or greater; NinoCut 0..1). |
| grad_add | float | 0 | -10..10 | Adds a signed gradient to per-pixel pattern timing so the wipe sweep moves across the screen during the transition; 0 disables it (docs default 0, range -10..10). No effect at exact progress 0 or 1. |
| grad_angle | float | 0 | -360..360 | Direction of the wipe timing gradient in degrees; 0 = left-to-right, 90 = top-to-bottom. No effect unless Grad Add is nonzero (docs default 0, range any; NinoCut -360..360). |
| border_width | float | 0 | 0..1 | If positive, draws a colored border band centered on the shifted pattern edge. Clean-room NinoCut unit: fraction of frame width; 0 disables the border (docs default 0, range 0 or greater; NinoCut cap 1). |
| border_color | color | #bf0000 | color | Color of the wipe border (Sapphire documented default rgb [0.75, 0, 0] = #bf0000). No effect unless Border Width is positive. |
| border_opacity | float | 1 | 0..1 | Opacity of the border overlay (docs default 1, range 0..1). |
| border_softness | float | 0 | 0..1 | Softens both edges of the border band (docs default 0, range 0 or greater; NinoCut cap 1). |
| border_shift | float | 0 | -1..1 | Shifts the border along the pattern's signed edge coordinate (+ = toward the outside of the growing shape; docs default 0, range any; NinoCut -1..1). |
| border_glow | float | 0 | 0..4 | Adds a glow along the border of the wipe; value determines glow brightness (docs default 0, range 0 or greater; NinoCut cap 4). |
| glow_width | float | 0.1 | 0..1 | Width of the glowing border falloff (docs default 0.1, range 0 or greater; NinoCut cap 1). |
| width_red | float | 1 | 0..4 | Scales the red glow width; equal RGB widths match Glow Color, unequal widths create colored fringes (docs default 1). |
| width_green | float | 1.2 | 0..4 | Scales the green glow width (docs default 1.2). |
| width_blue | float | 1.4 | 0..4 | Scales the blue glow width (docs default 1.4). |
| glow_color | color | #ffffff | color | Color of the glowing border (Sapphire documented default rgb [1, 1, 1] = #ffffff). |
| noise_amp | float | 1 | 0..4 | Amount of noise modulating the glowing border; only evaluated when Border Glow > 0 and Noise Amp > 0 (docs default 1, range 0 or greater; NinoCut cap 4). |
| noise_freq | float | 16 | 0.1..20 | Spatial frequency of the glow noise (docs default 16, range 0.1..20). |
| noise_speed | float | 2 | -20..20 | Speed with which the glow noise changes or boils over time (docs default 2, range any; NinoCut -20..20). |
| opacity | enum | Normal | "All Opaque", "Normal", "As Premult" | Opacity/alpha handling. All Opaque: unpremultiplies both clips, ignores alpha and outputs alpha 1. Normal: composites in premultiplied RGBA. As Premult: treats input as premultiplied (same premultiplied compositing path, slightly cheaper conceptually). |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Second/background clip (Sapphire Background) revealed by the series of stripes wipe. |

## Presets

| Preset | Description |
| --- | --- |
| start | 0%: source only (Wipe Off to Bg). |
| quarter | Diagonal stripes at 25% with soft edges. |
| half | Diagonal stripes at 50%, frequency 6. |
| vertical_bars | Axis-aligned vertical bars at 50%. |
| dense_diagonals | Denser diagonal stripes with a shifted phase. |
| gradient_sweep | Left-to-right timing gradient sweeps stripe growth across the frame. |
| glowing_stripes | Mid-wipe stripes with gold border and cyan RGB-fringed noisy glow. |
| full | 100%: to only (Wipe Off to Bg). |

## Documented approximations and limits

- Sapphire documents controls and defaults but not internal formulas, stripe growth profile, shift units, or Grad Add mapping. This clean-room version grows one centered band per stripe period; Shift Stripes is measured in stripe periods; Shift Stripes, Angle and Frequency are clamped as listed.
- Ranges documented as "0 or greater" or "any" are capped for NinoCut: edge_softness/border_width/border_softness/glow_width 0..1, angle -360..360, frequency 0.1..64, shift_stripes -100..100, grad_add -10..10, grad_angle -360..360, border_shift -1..1, border_glow 0..4, width_* 0..4, noise_amp 0..4, noise_speed -20..20. AE-only host widget controls are not exposed.
- The AE-only on-screen widget toggles "Show Wipe" (default on) and "Show Glow Width" (default off) are host UI features and are not exposed as parameters. Shared Sapphire Load/Save Preset, Mocha mask/tracking, motion blur and OCIO framework controls are also not exposed.
- Single direct shader pass with no spatial image-sampling loops; per pixel at most 4 nearest samples of `to` (source `r/g/b/a` is already loaded), plus one `noise3` call only when glow and noise are active.

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
