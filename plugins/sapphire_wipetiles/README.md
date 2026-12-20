# WipeTiles

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_wipetiles` (clean-room remake of Boris FX Sapphire 2027 **WipeTiles**, `S_WipeTiles`, category Wipe Transitions). Output is `rgba8`, same dimensions, premultiplied RGBA. Source is the foreground/first clip; required input **`to`** is the background/second clip (`--effect-input to=shot2.png`).

## Transition model

- **Progress** runs **0..1** (Sapphire's documented *Wipe Percent* range). **Wipe Off to Bg** (default) maps progress to the transition ratio; **Wipe On from Bg** reverses it. **Auto Trans** uses `frame/(duration_frames-1)` instead of manual Progress. The effective ratio is `pe`.
- **Early-outs**: `pe <= 0.000001` returns the source unchanged; `pe >= 0.999999` returns `to` unchanged (nearest samples). Border, glow and pattern masks are therefore evaluated only during the open interval `0 < pe < 1`.
- **Opacity**: All Opaque unpremultiplies both inputs, ignores alpha and outputs alpha 1; Normal and As Premult composite in premultiplied RGBA and clamp RGB into alpha.

## Pattern math

- **Pattern coordinates**: centered frame-width coordinates `u = (x - (width-1)/2)/width`, `v = (y - (height-1)/2)/width`. Shift is subtracted, x is divided by **Rel Wid Pre Rot**, the point is rotated by **Angle** (`prx = p0x*cos + qy*sin`, `pry = -p0x*sin + qy*cos`), then x is divided by **Rel Width** and both axes are multiplied by **Frequency** (cycles per frame width). At Angle 0, Rel Wid Pre Rot has the same effect as Rel Width.
- **Hexagonal lattice**: the transformed point `(px, py)` is mapped to axial/cube coordinates `hx = 2px/3`, `hz = -px/3 + py/sqrt(3)`, `hy = -hx - hz`, rounded to the nearest lattice cell with cube-coordinate correction. The local offset from that cell center is scaled by `2/sqrt(3)` so the cell apothem is 1; `rho = hypot(lx, ly)` and `theta = atan2(ly, lx)`.
- **Tile shapes and morph**: each family is a polar boundary radius `R(theta)` in apothem units: hexagon `1/max(cos(mod(theta, 60°) - 30°), 0.2)`; triangle `0.55/max(cos(mod(theta, 120°) - 60°), 0.2)`; diamond `0.80/(|cos(theta)| + |sin(theta)|)`; six-pointed star `0.42 + 0.66*|cos(2.5*theta)|^1.2`. **Morph Shapes** advances the shape index by `morph_shapes/90`: `m4 = mod(shapeIndex + morph_shapes/90, 4)`, and `R` is linearly interpolated between adjacent families in the cycle Hexagons(0) -> Triangles(1) -> Diamonds(2) -> Stars(3) -> Hexagons(4). The enum **Tile Shapes** supplies `shapeIndex` 0..3.
- **Growth and completion envelope**: let `rp = pl` for **Grow** (default; tiles reveal `to` inside the growing shape) and `rp = 1 - pl` for **Shrink** (tiles hold the source inside a shrinking shape; `to` is outside). The family boundary `R0(theta)` is blended toward the hex-cell envelope `R_hex(theta)` as `finish = smoothstep(0.6, 1.0, rp)`: `R(theta) = mix(R0, R_hex, finish)`. The radial radius is `rad = rp * R(theta)` in apothem units. At small/mid sizes (`rp <= 0.6`) tiles are pure triangles/diamonds/stars with their selected shape; as Grow approaches completion (`rp -> 1`) the boundary closes smoothly into the hex cell so every family fills the plane with no endpoint gap or pop. Shrink is the mirror image: source tiles start as full hex cells at `rp = 1` and resolve into pure family shapes as they shrink toward `rp = 0`.
- **Signed edge distance**: `s = (rho - rad) / frequency` in frame-width units (negative inside the shape, positive outside).
- **Edge Softness**: `soft` in 0..1 gives half-width `h = 0.5*soft`; Grow mask amount of `to` is `1 - smoothstep(-h, h, s)`; Shrink is `smoothstep(-h, h, s)`. With `soft = 0` (or `<= 1e-6`) the boundary is a hard cutoff `s <= 0` / `s >= 0`.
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
| tile_shapes | enum | Hexagons | "Hexagons", "Triangles", "Diamonds", "Stars" | Tile shape family used for the pattern. Hexagons: honeycomb of hexagons. Triangles: triangular shapes on the hex lattice. Diamonds: diamond shapes. Stars: six-pointed stars. Morph Shapes can transform continuously away from this base shape (docs default Hexagons). |
| shapes_dir | enum | Grow | "Grow", "Shrink" | Direction of change of tile sizes. Grow: tiles start small and grow outwards (the tile shape reveals the 'to' clip). Shrink: tiles start large and shrink inwards (the tile shape holds the source clip). Docs default Grow. |
| angle | float | 0 | -360..360 | Rotation of the overall tiles pattern in degrees (docs default 0, range any; NinoCut -360..360). |
| frequency | float | 4 | 0.1..64 | Frequency of the tiles pattern in cycles across the frame width; increase for more and smaller tiles (docs default 4, range 0.1 or greater; NinoCut cap 64). |
| rel_width | float | 1 | 0.1..10 | Relative horizontal size of tiles after rotation; >1 widens tiles, <1 makes them taller (docs default 1, range 0.1 or greater; NinoCut cap 10). |
| rel_wid_pre_rot | float | 1 | 0.1..10 | Relative horizontal size applied before rotation; identical to Rel Width when Angle is 0 (docs default 1, range 0.1 or greater; NinoCut cap 10). |
| shift | vec2 | [0, 0] | frame-width fraction | Translation of the pattern in frame-width units relative to frame center ([0,0] = centered; positive x shifts the pattern right, positive y down; docs default [0 0], range any; NinoCut clamps to -100..100). |
| morph_shapes | float | 0 | -360..360 | Rotates the sides of the shapes, morphing continuously between the four shape families. Clean-room mapping: 0 = selected Tile Shapes, each 90 degrees advances to the next family (Hexagons -> Triangles -> Diamonds -> Stars -> Hexagons; negative values wrap) (docs default 0, range any; NinoCut -360..360). |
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
| to | image | yes | Second/background clip (Sapphire Background) revealed by the hexagons, triangles, diamonds, or stars wipe. |

## Presets

| Preset | Description |
| --- | --- |
| start | 0%: source only (Wipe Off to Bg). |
| hex_grow_half | Grow hexagons at 50%, frequency 4, angle 0. |
| triangle_grow_half | Grow triangles on the hex lattice at 50%. |
| diamond_shrink_half | Shrink source diamonds at 50% to reveal to. |
| star_gradient | Rotated six-pointed stars with diagonal timing gradient. |
| morphed_hex | Hexagons morphed halfway toward triangles (Morph Shapes 45). |
| glowing_tiles | Rotated wide hex tiles with gold border and cyan noisy glow. |
| full | 100%: to only (Wipe Off to Bg). |

## Documented approximations and limits

- Sapphire documents controls and defaults but not internal formulas, lattice layout, polar shape boundaries, Morph Shapes mapping, shift units, or Grad Add mapping. This clean-room version uses a hex-lattice polar boundary field; Morph Shapes is approximated as a continuous four-family cycle (90 degrees per family step starting at the selected Tile Shapes), not a literal rotation of straight edges. A clean-room completion envelope blends the polar boundary toward the hex-cell envelope over radial progress 0.6..1.0, so triangles, diamonds and stars close their cells smoothly by the endpoint instead of leaving gaps before the early-out.
- Ranges documented as "0 or greater" or "any" are capped for NinoCut: edge_softness/border_width/border_softness/glow_width 0..1, angle -360..360, frequency 0.1..64, rel_width/rel_wid_pre_rot 0.1..10, shift clamped to -100..100, morph_shapes -360..360, grad_add -10..10, grad_angle -360..360, border_shift -1..1, border_glow 0..4, width_* 0..4, noise_amp 0..4, noise_speed -20..20. AE-only host widget controls are not exposed.
- The AE-only on-screen widget toggles "Show Wipe" (default on) and "Show Glow Width" (default off) are host UI features and are not exposed as parameters. Shared Sapphire Load/Save Preset, Mocha mask/tracking, motion blur and OCIO framework controls are also not exposed.
- Single direct shader pass with no spatial image-sampling loops; per pixel at most 4 nearest samples of `to` (source `r/g/b/a` is already loaded), plus one `noise3` call only when glow and noise are active.

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
