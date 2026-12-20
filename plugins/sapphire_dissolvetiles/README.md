# DissolveTiles

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_dissolvetiles` (clean-room remake of Boris FX Sapphire 2027 **DissolveTiles**, `S_DissolveTiles`, category Dissolve Transitions). Output is `rgba8`, same dimensions, premultiplied RGBA. Source is the outgoing foreground clip; the required input **`to`** is the incoming second clip (`--effect-input to=shot2.png`).

## Behavior

- **Progress** (Sapphire *Dissolve Percent*) runs **0..1** (default 0). **Dissolve Off to Bg** (default): 0 shows source, 1 shows `to`; **Dissolve On from Bg** reverses. **Auto Trans** (default off) ramps by `frame/(duration_frames-1)`.
- **Exact early-outs**: effective progress `p <= 1e-6` returns source unchanged; `p >= 1 - 1e-6` returns `to` unchanged.
- **Slow In / Slow Out** (defaults 0.2 each) reshape directional progress into a cubic Hermite ratio `q` with endpoint slopes `1 - slow_in` and `1 - slow_out`. Endpoints stay exactly 0 and 1.
- **Tile grid**: `tiles = round(Tiles)` clamped 1..64; `tw = width / (tiles * Tile Rel Width)`, `th = height / (tiles * Tile Rel Height)`. Pixel coordinates centered on the frame are rotated by **Rotate Warp Dir**; the grid cell is `(floor(rx/tw), floor(ry/th))`.
- **Per-tile shuffle**: two `hash3` values (seeded by **Seed**) give a random vector which is blended 0.6 outward-radial (from the tile's rotated center) + 0.8 random jitter. **Scramble Rel** (x,y) scales horizontal/vertical displacement in tile units.
  - Outgoing source amount `sf = Scramble Speed * Scramble Rel From * q`: at q=0 it is undisplaced; toward q=1 its tiles are sampled from increasingly displaced positions, so content spreads outward/breaks apart.
  - Incoming `to` amount `st = Scramble Speed * Scramble Rel To * (1 - q)`: scrambled at the start and re-forming to zero displacement as q reaches 1. With default Rel To = -1 the incoming displacement runs opposite to the outgoing one; 0 disables incoming scrambling.
  - Each displacement component is clamped to +/-8 tile units and rotated back to frame axes. The shader takes exactly **one nearest sample per clip** at `(x - dx, y - dy)`; samples outside the image are transparent (zero), exposing the layer beneath.
- **Dissolve Delay** (default 0.6): layer cross-fade weight `m = clamp((q - delay) / max(1 - delay, 1e-6), 0, 1)`. At 0 the clips dissolve smoothly throughout (`m = q`); at 1 the outgoing clip holds full weight until the endpoint; at 0.6 the layers hold until 60% then cross-fade over the final 40%.
- **Combine**: **From Over To** (default) puts outgoing source over incoming `to` with top weight `1 - m` (source opacity); **To Over From** puts incoming `to` over outgoing source with top weight `m`.
- **Opacity**: **Normal** (default) unpremultiplies/processes straight RGBA and outputs premultiplied RGBA; for pure over-compositing this is algebraically the same as the stored premultiplied over formula, so both use it. **All Opaque** unpremultiplies, ignores alpha and outputs alpha 1. **As Premult** composites stored premultiplied RGBA directly and clamps RGB to alpha.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| progress | float | 0 | 0..1 | Manual dissolve ratio (Sapphire Dissolve Percent, documented 0..1). Ignored when Auto Trans is on. |
| transition_dir | enum | Dissolve Off to Bg | Dissolve Off to Bg, Dissolve On from Bg | Direction of the transition. |
| auto_trans | bool | false | bool | Automatically ramp by layer frame position instead of Progress. |
| scramble_speed | float | 2 | -8..8 | Scramble displacement in tile units at the edges; 0 disables tiling displacement. |
| scramble_rel | vec2 | [1, 1] | 0..4 per axis | Relative horizontal/vertical scramble strength. |
| scramble_rel_from | float | 1 | -4..4 | Relative scramble amount for outgoing source; 0 = unscrambled, negative reverses direction. |
| scramble_rel_to | float | -1 | -4..4 | Relative scramble amount for incoming `to`; 0 = unscrambled, -1 = opposite-direction re-form. |
| slow_in | float | 0.2 | 0..1 | Hermite ease-in slope = 1 - Slow In. |
| slow_out | float | 0.2 | 0..1 | Hermite ease-out slope = 1 - Slow Out. |
| tiles | float | 10 | 1..64 | Tile cells across the frame width and height (rounded). |
| tile_rel_width | float | 1 | 0.01..8 | Scales tile width. |
| tile_rel_height | float | 1 | 0.01..8 | Scales tile height. |
| dissolve_delay | float | 0.6 | 0..1 | Delay before cross-dissolving the layers; 0 = smooth throughout, 1 = hold outgoing until the end. |
| combine | enum | From Over To | From Over To, To Over From | Layer order for the tile composite. |
| rotate_warp_dir | float | 0 | -360..360 | Rotates tile grid and displacement directions in degrees. |
| seed | float | 0.5 | 0..1000 | Deterministic tile shuffle seed. |
| opacity | enum | Normal | All Opaque, Normal, As Premult | Alpha handling mode. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Incoming second/background clip that starts scrambled and re-forms behind source. |

## Presets

| Preset | Description |
| --- | --- |
| start | 0%: source only. |
| quarter | 25% with default tile scramble. |
| half_defaults | 50% with documented defaults. |
| half_no_delay | 50% smooth cross-dissolve (Dissolve Delay 0). |
| half_to_over_from | 50% incoming tiles scrambling in over source. |
| half_big_tiles | 50% four large tiles with stronger scramble. |
| half_vertical | 50% vertical-only scramble (Scramble Rel 0.15 / 1). |
| half_rotated | 50% rotated tile warp (45 degrees, 8 tiles). |
| three_quarter | 75% tile shuffle. |
| reverse_half | Reverse direction at 50%. |
| full | 100%: `to` only. |

## Caps, approximations and limits

- Single pass, no loops, no passes/buffers. Inside the transition each pixel performs 2 tile hashes and exactly one nearest RGBA lookup per clip (8 channel reads max); exact endpoints do zero lookups. Suitable for NinoCut 1.8.0 fuel limits.
- Clean-room approximation: Sapphire documents controls/defaults but not the shuffle formula. This implementation uses a centered rotated grid, hash3 radial+jitter tile vectors, inverse-displaced nearest sampling with transparent out-of-bounds, and a linear hold-then-fade delay. Clamps: Tiles 1..64 (doc says 1 or greater), Scramble Speed -8..8, Scramble Rel 0..4, Rel From/To -4..4, Tile Rel 0.01..8, Rotate -360..360, Seed 0..1000. Displacement components are clamped to +/-8 tiles.
- **Tile Rel Width / Tile Rel Height** follow their names (width scales tile width, height scales tile height); the public research table's short descriptions appear swapped. There is no motion blur, so tile edges are hard and sample points snap to nearest pixels.
- Not implemented: shared Sapphire framework controls (Load/Save Preset, Mocha mask/tracking, OCIO color management). Background input is required, so the documented optional-transparent-background case is represented by supplying a transparent `to` image.

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
