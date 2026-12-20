# WipeCells

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_wipecells` (clean-room remake of Boris FX Sapphire 2027 **WipeCells**, `S_WipeCells`, category Wipe Transitions). Output is `rgba8`, same dimensions, premultiplied RGBA. Source is the foreground/first clip; required input **`to`** is the background/second clip (`--effect-input to=shot2.png`).

## Transition model

- **Progress** runs **0..1** (Sapphire's documented *Wipe Percent* range). **Wipe Off to Bg** (default) maps progress to the transition ratio; **Wipe On from Bg** reverses it. **Auto Trans** uses `frame/(duration_frames-1)` instead of manual Progress. The effective ratio is `pe`.
- **Early-outs**: `pe <= 0.000001` returns the source unchanged; `pe >= 0.999999` returns `to` unchanged (nearest samples). Border, glow and pattern masks are therefore evaluated only during the open interval `0 < pe < 1`.
- **Opacity**: All Opaque unpremultiplies both inputs, ignores alpha and outputs alpha 1; Normal and As Premult composite in premultiplied RGBA and clamp RGB into alpha.

## Pattern math

- **Pattern coordinates**: centered frame-width coordinates `u = (x - (width-1)/2)/width`, `v = (y - (height-1)/2)/width`. Shift is subtracted, x is divided by **Rel Width** (wider cells for >1), and both axes are multiplied by **Frequency** (cells per frame width).
- **Cellular field**: a 3x3 search over the integer lattice cell containing the pixel and its 8 neighbors. Each cell `(i, j)` has one feature point at its center plus a deterministic jitter of up to ±0.32 cell in each axis, derived from two `hash2` calls seeded by **Seed**. The nearest feature-point distance `F1` (in cell units) is found by squared-distance comparison and one `sqrt` at the end. `d = F1 / 1.2`, where 1.2 cell units is a safe upper bound for the maximum nearest-site distance under ±0.32 jitter (so cells cover the frame before the endpoint).
- **Growth curve**: let `rp = pl` for **Grow** (default; `to` cells are discs around the feature points) and `rp = 1 - pl` for **Shrink** (`to` is outside shrinking source discs). The disc radius is `rad = rp^1.5` in normalized `d = F1/1.2` units, i.e. `1.2 * rp^1.5` cell units. The 1.5 exponent keeps early cells small, gives roughly half-frame coverage near mid-transition, and reaches the 1.2-cell full-coverage radius at `rp = 1`. As Grow proceeds, neighboring organic cells merge; Shrink is its mirror image, leaving shrinking source islands around the seeds.
- **Signed edge distance**: `s = (d - rad) * 1.2 / frequency` in frame-width units (negative inside the shape, positive outside). **Edge Softness** `soft` in 0..1 gives half-width `h = 0.5*soft`: Grow mask amount of `to` is `1 - smoothstep(-h, h, s)`; Shrink is `smoothstep(-h, h, s)`. With `soft = 0` (or `<= 1e-6`) the boundary is a hard cutoff `s <= 0` / `s >= 0`.
- **Grad Add / Grad Angle**: `gt` is the normalized frame projection along Grad Angle in [-0.5, 0.5] (`0 = left-to-right`, `90 = top-to-bottom`), and local progress is `pl = clamp(pe + GradAdd * gt * 4*pe*(1-pe), 0, 1)`. The envelope peaks at mid-transition and is zero at both endpoints; Grad Add = 0 is uniform.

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
| cells | enum | Grow | "Grow", "Shrink" | Direction of the cells transition. Grow: cell shapes start small and grow outwards around their seed points (the shape reveals the 'to' clip). Shrink: cells start large and shrink inwards toward their seed points (the shape holds the source clip). Docs default Grow. |
| frequency | float | 6 | 0.01..64 | Frequency of the cells pattern in cycles across the frame width; increase for more and smaller cells (docs default 6, range 0.01 or greater; NinoCut cap 64). |
| rel_width | float | 1 | 0.1..10 | Relative horizontal size of the cells; >1 widens cells, <1 makes them taller (docs default 1, range 0.1 or greater; NinoCut cap 10). |
| seed | float | 0.432 | 0..1000 | Random seed used to initialize the cellular pattern (docs default 0.432, range 0 or greater; NinoCut 0..1000). Different seeds give different but deterministic cell layouts. |
| shift | vec2 | [0, 0] | frame-width fraction | Translation of the pattern in frame-width units relative to frame center ([0,0] = centered; positive x shifts the pattern right, positive y down; docs default [0 0], range any; NinoCut clamps to -100..100). |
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
| to | image | yes | Second/background clip (Sapphire Background) revealed by the procedurally generated cellular shapes wipe. |

## Presets

| Preset | Description |
| --- | --- |
| start | 0%: source only (Wipe Off to Bg). |
| grow_quarter | Grow at 25%: small soft-edged cellular blobs. |
| grow_half | Grow at 50%: organic cells merge across the frame. |
| shrink_half | Shrink at 50%: source islands recede around seed points. |
| fine_cells | Dense wide cells with a different seed and shifted field. |
| gradient_wave | Timing gradient sweeps the cell field left-to-right. |
| organic_border | Cells with gold border and cyan RGB-fringed noisy glow. |
| full | 100%: to only (Wipe Off to Bg). |

## Documented approximations and limits

- Sapphire documents controls and defaults but not internal formulas, cell topology, seed behavior, shift units, or Grad Add mapping. This clean-room version uses a jittered square-lattice Voronoi F1 field (9-cell search, no spatial texture sampling) with circular cell boundaries rather than exact polygonal Voronoi walls; radii are normalized by 1.2 cell units and use the clean-room nonlinear growth curve `rad = rp^1.5` to balance mid-transition coverage. The pattern is scaled before Rel Width so anisotropic `rel_width` stretches the cellular field.
- Ranges documented as "0 or greater" or "any" are capped for NinoCut: edge_softness/border_width/border_softness/glow_width 0..1, frequency 0.01..64, rel_width 0.1..10, seed 0..1000, shift clamped to -100..100, grad_add -10..10, grad_angle -360..360, border_shift -1..1, border_glow 0..4, width_* 0..4, noise_amp 0..4, noise_speed -20..20. AE-only host widget controls are not exposed.
- The AE-only on-screen widget toggles "Show Wipe" (default on) and "Show Glow Width" (default off) are host UI features and are not exposed as parameters. Shared Sapphire Load/Save Preset, Mocha mask/tracking, motion blur and OCIO framework controls are also not exposed.
- Single direct shader pass with no spatial image-sampling loops; per pixel at most 4 nearest samples of `to` (source `r/g/b/a` is already loaded), plus one `noise3` call only when glow and noise are active; WipeCells performs a 3x3 lattice search with two `hash2` calls per neighbor and one `sqrt`.

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
