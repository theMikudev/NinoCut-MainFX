# DissolveDiffuse

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_dissolvediffuse` (clean-room remake of Boris FX Sapphire 2027 **DissolveDiffuse**, `S_DissolveDiffuse`, category Dissolve Transitions). Output is `rgba8`, same dimensions, premultiplied RGBA. Source is the foreground/first clip; the required input **`to`** is the background/second clip (`--effect-input to=shot2.png`).

## Behavior

- **Progress** runs **0..1**. **Dissolve Off to Bg** (default) maps 0 to source and 1 to `to`; **Dissolve On from Bg** reverses. **Auto Trans** uses `frame/(duration_frames-1)` instead of Progress.
- Early-outs: `p <= 1e-6` returns source; `p >= 1-1e-6` returns `to`.
- Between the endpoints the frame is divided into cells of size `Cx = Max Amount * 0.25 * min(w,h) * Rel Amount X` and `Cy = Max Amount * 0.25 * min(w,h) * Rel Amount Y` pixels (cell index `floor(x/max(Cx,1))`, `floor(y/max(Cy,1))`). Each cell hashes two random 2D offsets in `[-Cx, Cx] x [-Cy, Cy]` (one for the outgoing source, one for the incoming `to`).
- The outgoing source is sampled at `(x + dx1 * p, y + dy1 * p)` - it diffuses away as it fades out. The incoming `to` clip is sampled at `(x + dx2 * (1-p), y + dy2 * (1-p))` - it starts fully scrambled and diffuses into position as p approaches 1. The two samples are cross-faded by `p` (premultiplied RGBA).
- **Wrap X** / **Wrap Y** (default Reflect) select No (clamped sampling plus zero/transparent outside image bounds), Tile (repeat) or Reflect (mirror). Sampling is always nearest (`filter=0`), so the pixel-scrambled appearance depends on the image resolution, as documented by Sapphire.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| progress | float | 0 | 0..1 | Progress (Dissolve Percent) - Transition ratio 0..1 (Sapphire's documented Dissolve Percent range). Dissolve Off to Bg: 0 = source, 1 = to. Ignored when Auto Trans is on. |
| transition_dir | enum | Dissolve Off to Bg | Dissolve Off to Bg, Dissolve On from Bg | Transition Dir - Dissolve Off to Bg: transition from source (foreground) to to (background). Dissolve On from Bg: reverse direction, from to to source. |
| auto_trans | bool | false | bool | Auto Trans - Off: drive the transition with Progress. On: compute progress automatically from frame/(duration_frames-1) across the rendered sequence. |
| max_amount | float | 0.2 | 0..1 | Max Amount - Scales the magnitudes of the diffusion distances. Clean-room cell size is max_amount x 25% of the min frame dimension; pixel offsets span +/- one cell. |
| rel_amount | vec2 | [1, 1] |  | Rel Amount - Relative horizontal and vertical amounts of diffusion (components clamped 0..4 in the shader). |
| wrap_x | enum | Reflect | No, Tile, Reflect | Wrap X - Horizontal out-of-bounds access: No = transparent/zero beyond the border, Tile = repeat, Reflect = mirrored repeat. |
| wrap_y | enum | Reflect | No, Tile, Reflect | Wrap Y - Vertical out-of-bounds access: No = transparent/zero beyond the border, Tile = repeat, Reflect = mirrored repeat. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Second/background clip (--effect-input to=<image>) that is diffused into position as Progress advances. |

## Presets

| Preset | Description |
| --- | --- |
| start | 0%: source only. |
| quarter | 25% diffusion with default settings. |
| half_defaults | 50% diffusion with documented defaults (Max Amount 0.2, Rel Amount [1,1]). |
| half_large | 50% with larger diffusion cells (Max Amount 0.5). |
| half_wide | 50% horizontally stretched diffusion (Rel Amount [2,1]). |
| half_tall | 50% vertically stretched diffusion (Rel Amount [1,2]). |
| half_tile | 50% diffusion with Tile wrapping on both axes. |
| three_quarter | 75% with default diffusion. |
| reverse_half | Reverse direction at 50%. |
| full | 100%: to only. |

## Caps, approximations and limits

- Single pass, no loops or buffers: 8 nearest channel reads and 4 `hash3` calls per pixel inside the transition; exact endpoints do zero work. Suitable for NinoCut 1.8.0 fuel limits.
- Clean-room approximation: Sapphire does not publish the diffusion algorithm; NinoCut uses per-cell hashed pixel scrambling (cell size 25% of min frame dimension per Max Amount unit) rather than Sapphire's exact diffusion distribution. Max Amount is clamped 0..1 (docs: 0 or greater), Rel Amount components 0..4.
- When a Rel Amount component is 0 the corresponding offset is zero (the cell index uses a 1 px divisor), giving no scrambling along that axis. For very large cell sizes the pattern becomes visibly blocky/random single-pixel swaps, as with any cell-scramble diffusion.
- Not implemented: Crop Input Parameters, Show Max Amount (host UI widget only), and shared Sapphire framework controls (Load/Save Preset, Mocha mask/tracking, motion blur, OCIO). The `to` input is required. Deterministic f32 arithmetic.

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
