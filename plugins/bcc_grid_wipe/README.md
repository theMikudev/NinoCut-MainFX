# BCC Grid Wipe

NinoCut MainFX effect `com.themikudev.mainfx.bcc_grid_wipe` - a clean-room, single-pass remake of the documented Boris FX Continuum 2027 effect **BCC Grid Wipe** (BCC Transitions). It was implemented only from public research notes and published control descriptions. No Boris FX source code, binaries or presets were used. Boris FX and Continuum are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.

## Behavior

BCC Grid Wipe is documented as belonging to BCC Transitions and employing a cross-hatched pattern that grows outward from a central point, progressively removing the image from the screen. The public control table enumerates the Drop Shadow Group (Drop Shadow On, Color, Strength, Direction, Distance, Softness) and Animation Tuning (Ease In, Ease Out, View Ease Curve).

### Clean-room model

1. **Inputs / output**: source is the outgoing clip (premultiplied RGBA); required input `to` is the revealed clip. Output is premultiplied RGBA8 at source dimensions.
2. **Completion and ease**: `completion` 0..100 becomes `craw`. Ease In blends toward `craw^2`; Ease Out then blends toward `1-(1-c)^2`, producing `c`. Exact 0 returns the source untouched and exact 100 returns `to` untouched (drop shadow is bypassed at both endpoints).
3. **Rotated grid**: pixel offset from Center is rotated by Rotation. Grid cell size is `max(width,height)/tiles`, with the grid origin at Center. Cell indices are floors of rotated grid coordinates; local coords `fx, fy` run -1..1 per cell.
4. **Cross field**: `q = min(|fx|, |fy|)` is 0 along both cell centerlines (the cross spine) and 1 at cell corners. The reveal grows as a cross inside each cell: transparency first opens along the cell's horizontal/vertical centerlines, then widens to fill corners.
5. **Outward ordering**: cell-center radial distance from the wipe center is `rcc = hypot((ix+0.5)*cell, (iy+0.5)*cell)`, normalized by the frame's corner radius from Center and clamped to 0..1. Threshold is `th = (q + r * spread) / (1 + spread)` with `spread` in 0..1. At spread 0 all crosses open synchronously; at spread 1 center cells open first and outer cells begin only in the second half. Pixels reveal when `c >= th`; at c = 1 all thresholds are <= 1.
6. **Softness**: half-width `sw = softness/100 * 0.25` (0 = hard step); reveal mask is `smoothstep(th - sw, th + sw, c)`. Center-to-cell radial ordering makes cell-by-cell steps crisp unless an outer threshold is softened.
7. **Drop shadow**: active only when Drop Shadow On, Strength > 0 and the pixel is at least partly revealed. The shadow cast point is `(x - cos(dir)*distance, y - sin(dir)*distance)` (direction 0 = right, 90 = down as y grows downward). The same cross-hatch coverage is evaluated analytically at that offset to find how much source remains there. Shadow falloff half-width is `max(sw + shadow_softness_px / cell / (1 + spread), 0.002)`. Shadow alpha = `strength * shifted_source_coverage * reveal_mask`, composited source-over in premultiplied space with Drop Shadow Color.
8. **Sampling**: pixels with mask 1 read only `to`; mask 0 keep source without fetching `to`; intermediate pixels mix four nearest `to` taps.

### Clean-room approximations and omitted controls

- The research table only enumerates drop-shadow and animation-tuning controls; core grid geometry controls are not listed. Completion, Center, Tiles, Rotation, Spread and Softness are clean-room parameterizations; numerical defaults/ranges are chosen by MainFX. The cross `q = min(|fx|,|fy|)` plus radial cell ordering is an original interpretation of "cross-hatched pattern that grows outward from a central point", not a pixel-identical clone.
- Drop shadow is an analytic re-evaluation of the procedural source coverage, not a blurred image-space resampling. Its Softness is a threshold-band widening approximating pixel defocus; shadows are only composited onto already-revealed pixels and disappear at exact completion 0/100.
- `View Ease Curve` is UI-only and not exposed. Shared Continuum host framework controls are omitted.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| `completion` | float | 0 | 0..100 percent | Transition progress from 0 (source only) to 100 (to only); animate to grow the cross-hatched grid outward. |
| `center` | vec2 | [0.5,0.5] | vec2 | Normalized center of the cross-hatch grid and origin of the outward-growing wipe (0..1). |
| `tiles` | int | 10 | 2..64 tiles | Number of square cross-hatch grid cells along the longer frame dimension. |
| `rotation` | float | 0 | -360..360 degrees | Rotates the cross-hatch grid around Center in degrees. |
| `spread` | float | 80 | 0..100 percent | Outward radial ordering of grid cells; 0 opens every cross synchronously, 100 makes outer cells wait longest. |
| `softness` | float | 10 | 0..100 percent | Softness of the cross and wipe edges in normalized threshold units; 0 gives hard edges. |
| `ease_in` | float | 0 | 0..100 percent | Slows the start of the completion ramp by blending toward a quadratic ease-in. |
| `ease_out` | float | 0 | 0..100 percent | Slows the end of the completion ramp by blending toward a quadratic ease-out. |
| `drop_shadow_on` | bool | false | true / false | Adds a drop shadow from the still-opaque outgoing source onto the revealed to image during the active transition. |
| `drop_shadow_color` | color | "#000000" | color | Solid color of the drop shadow. |
| `drop_shadow_strength` | float | 50 | 0..100 percent | Effective opacity of the drop shadow in percent. |
| `drop_shadow_direction` | float | 45 | -360..360 degrees | Direction in which the shadow is offset from the source; 0 = right, 90 = down, 180 = left, 270 = up. |
| `drop_shadow_distance` | float | 8 | 0..500 pixels | Pixel offset between the source edge and its drop shadow. |
| `drop_shadow_softness` | float | 12 | 0..200 pixels | Defocus width of the drop shadow in pixels. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| `to` | image | yes | Incoming shot B / revealed image, supplied with `--effect-input to=<image>`. |

## Presets

| Preset | Description | Key settings |
| --- | --- | --- |
| `cross_hatch_half` | Default-style halfway cross-hatch grid growing outward from frame center. | completion=50, center=[0.5,0.5], tiles=10, rotation=0, spread=80, softness=10 |
| `fine_grid_quarter` | Dense 20-tile cross-hatch at 25% with strong outward ordering and crisp edges. | completion=25, tiles=20, spread=100, softness=5 |
| `rotated_cross` | 45-degree rotated grid at 60% with medium edge softness. | completion=60, tiles=8, rotation=45, spread=70, softness=15 |
| `shadowed_grid` | Halfway grid with a soft dark drop shadow cast down-right from the remaining source. | completion=55, tiles=10, spread=80, softness=10, drop_shadow_on=true, drop_shadow_color="#000000", drop_shadow_strength=60, drop_shadow_direction=45, drop_shadow_distance=14, drop_shadow_softness=12 |
| `eased_center` | Off-center grid with 40% ease-in and 30% ease-out around completion 45%. | completion=45, center=[0.35,0.4], tiles=12, spread=90, softness=10, ease_in=40, ease_out=30 |
| `full` | 100%: output is the to image only. | completion=100 |

## Fuel budget and verification

The SDK 1.8.0 per-call budget is `min(2,000,000,000, 200,000,000 + width*height*1024)`. Completion-0 early-out does no `to` fetching and no shadow math. The active path is direct arithmetic with no noise calls, loops, passes or extra inputs; Drop Shadow On adds only the duplicated closed-form threshold evaluation (no image taps). Four nearest `to` taps are fetched only on pixels whose reveal mask is nonzero; mask-1 pixels fetch only `to`. Fuel is deterministic and constant per pixel.

License MIT. Built and validated with SDK 1.8.0 `Build.exe --check` and `--out ... --no-package`; render validation is performed by the suite harness.
