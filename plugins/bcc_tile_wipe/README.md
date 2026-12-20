# BCC Tile Wipe

NinoCut MainFX effect `com.themikudev.mainfx.bcc_tile_wipe` - a clean-room remake of the Boris FX Continuum 2027 **BCC Tile Wipe** (BCC Transitions), implemented only from public control descriptions in `research/parts/third_continuum.md`. No Boris FX source code, binaries or presets were used. Boris FX and Continuum are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.

Source is the outgoing clip; the required input **`to`** is the incoming/revealed clip (`--effect-input to=shot2.png`). Output is premultiplied RGBA8 at source dimensions.

## Behavior

1. **Exact endpoints.** `completion <= 0` returns source unchanged; `completion >= 100` returns nearest `to` unchanged. All tile, transform and shadow work is bypassed at both ends.
2. **Eased ramp.** `t = completion/100`; Ease In blends toward `t^2`, then Ease Out blends toward `1-(1-u)^2`.
3. **Tile grid.** Columns x Rows cells of size `width/columns` x `height/rows`. Each pixel belongs to one cell with cell-local coordinates in `[-1,1]`.
4. **Tile order and stagger.** Each tile gets an order value 0..1: Random (hash of cell and Random Seed), Left to Right, Top to Bottom, Diagonal, or Center Out (distance from frame center normalized by the corner distance). Tile start time is `order * stagger * 0.85`; the local animation length is `1 - stagger * 0.85`, so all tiles always finish by `t = 1`.
5. **Two-phase tile motion.** For local progress `pi < 0.5` the outgoing tile rotates by `+rotation * (pi*2) * sign` and shrinks from 1 to `1 - scale/100`; the backdrop behind it is `to`. For `pi >= 0.5` the incoming `to` tile rotates in from the opposite angle back to 0 and scales from `1 - scale/100` to 1 over the `to` backdrop. `sign` is a deterministic per-tile hash (+1/-1). Tile content is sampled nearest-clamped at the inverse-rotated/scaled position; the card edge is anti-aliased over roughly 1.5 pixels.
6. **Drop shadow.** When Drop Shadow On is active and the card does not fully cover the pixel, a 5-tap average of the card coverage mask (at the pixel shifted by `-shadow_offset`, plus four offsets at +/- shadow_softness) gives the shadow. It darkens the `to` backdrop toward shadow_color by `Shadow Strength`. The card is composited over that backdrop.
7. At the handoff (`pi = 0.5`) both cards are at maximum shrink; the tile content switches from source to `to`.

### Clean-room approximations and limits

- The public research confirms control names/groups (Drop Shadow Group: On, Color, Strength, Direction, Distance, Softness; Animation Tuning: Ease In, Ease Out, View Ease Curve) and the purpose ("splits the footage into tiles and animates the scale and rotation of the individual tiles"), but publishes no formulas, defaults or ranges. The two-phase handoff, 2D rotation (no 3D perspective tilt), scale/shrink curve, stagger math, tile-order modes, Random Seed and numeric defaults are original clean-room choices.
- Drop shadow is a bounded 5-tap mask average, not a large Gaussian; large Shadow Softness values produce five discrete taps rather than a continuous blur.
- HUD-only View Ease Curve and shared host controls (Mix with Original, Preserve Alpha, Mocha/Pixel Chooser, Compare Mode, GPU Rendering) are omitted.
- **Taps / fuel:** single shader, no passes; each pixel samples one card texel, and 5 shadow coverage taps only while the card is partially covering and shadows are on. Constant bounded work per pixel; well inside the host fuel budget (200M + 1024 per pixel, capped at 2B).

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| completion | float | 0 | 0..100 | Main | Transition progress; exact 0/1 early-out to source/to. |
| tile_columns | int | 6 | 1..24 | Tile Grid | Tile columns. |
| tile_rows | int | 4 | 1..24 | Tile Grid | Tile rows. |
| tile_order | enum | Random | Random, Left to Right, Top to Bottom, Diagonal, Center Out | Tile Grid | Stagger order. |
| stagger | float | 50 | 0..100 | Tile Grid | Tile start-time spread (0 = simultaneous). |
| random_seed | int | 1 | 0..9999 | Tile Grid | Seed for Random order and spin signs. |
| rotation | float | 180 | 0..360 deg | Tile Motion | Tile rotation amount before handoff. |
| scale | float | 30 | 0..100 % | Tile Motion | Shrink amount at handoff. |
| drop_shadow_on | bool | true | bool | Drop Shadow Group | Enable shadow. |
| shadow_color | color | #000000 | color | Drop Shadow Group | Shadow color. |
| shadow_strength | float | 55 | 0..100 % | Drop Shadow Group | Shadow opacity. |
| shadow_direction | float | 135 | -180..180 deg | Drop Shadow Group | Shadow angle (0 = right, 90 = down). |
| shadow_distance | float | 16 | 0..100 px | Drop Shadow Group | Shadow offset. |
| shadow_softness | float | 10 | 0..100 px | Drop Shadow Group | 5-tap shadow spread radius. |
| ease_in | float | 20 | 0..100 % | Animation Tuning | Quadratic ease-in blend. |
| ease_out | float | 20 | 0..100 % | Animation Tuning | Quadratic ease-out blend. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Incoming clip revealed behind and inside the tiles. |

## Presets

`quarter_twist`, `half_random`, `row_wave`, `diagonal_shadow`, `center_burst`, `full`.

## Build and test

```pwsh
Build.exe --dir plugins/bcc_tile_wipe --check --json
Build.exe --dir plugins/bcc_tile_wipe --out dist/bcc_tile_wipe.wasm --no-package --json
```

Example: `--effect-plugin com.themikudev.mainfx.bcc_tile_wipe --effect-preset row_wave --effect-params '{"completion":50}' --effect-input to=shot2.png`. MIT license.
