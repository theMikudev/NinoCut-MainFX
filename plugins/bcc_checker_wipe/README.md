# BCC Checker Wipe

NinoCut MainFX effect `com.themikudev.mainfx.bcc_checker_wipe` - a clean-room, single-pass remake of the documented Boris FX Continuum 2027 effect **BCC Checker Wipe** (BCC Transitions). It was implemented only from public research notes and published control descriptions. No Boris FX source code, binaries or presets were used. Boris FX and Continuum are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.

## Behavior

BCC Checker Wipe is documented as transitioning between two layers by animating transparency in a checkerboard pattern; as transparent areas increase, the underlying layer is revealed progressively. The public control list names Gradient On/Amount/Angle, output/extras, borders, influence, post-process, composite and animation groups.

### Clean-room model

1. **Inputs / output**: source is the outgoing clip (premultiplied RGBA); required input `to` is the revealed clip. Output is premultiplied RGBA8 at source dimensions.
2. **Early-outs**: completion 0 returns the source untouched; completion 100 returns `to` untouched. Mix is bypassed at both endpoints.
3. **Checker grid**: the frame offset from Center (normalized frame coordinates times width/height) is rotated by Rotation. Grid coordinates use cell size `max(width,height)/tiles` with a half-cell origin offset so Center lies at a cell corner. Cell indices are `floor` of grid coordinates; local coordinates `fx, fy` run -1..1 inside each cell.
4. **Cell field**: `d = max(|fx|, |fy|)` is the Chebyshev radius (0 at cell center, 1 at the cell border). Parity is `(ix + iy) mod 2`. With stagger `s` in 0..1:
   - even cells: threshold `th = (1 - s) * d` (transparency opens from the cell center outward, forming growing squares);
   - odd cells: threshold `th = s + (1 - s) * (1 - d)` (transparency opens from the cell border inward, forming shrinking frames).
   At `s = 0` both families grow simultaneously in complementary shapes; at `s = 1` all even cells reveal for any c > 0 while odd cells wait until c approaches 1, producing a pure checkerboard at midpoint.
5. **Gradient On**: a linear ramp along Gradient Angle shifts `th` by `-amount * 0.5 * (g01 - 0.5)` (range +/-0.25 at full amount), so the ramp's high end reveals earlier. `g01` is normalized over the projection range of the frame.
6. **Softness**: half-width `sw = softness/100 * 0.25` (0 = hard step). Mask is `smoothstep(th - sw, th + sw, c)`.
7. **Mix with Original**: scales the mask by `(1 - mix/100)` without extra source fetches. Premultiplied RGBA is mixed with `to` using the resulting mask; pixels with mask 1 read only `to`, pixels with mask 0 keep source without sampling `to`.

### Clean-room approximations and omitted controls

- The research notes describe the checkerboard transparency behavior and enumerate mostly secondary groups, but give no checker formulas, ranges, defaults or main geometry control names. Tiles, Center, Rotation, Softness, Stagger and Completion are clean-room parameterizations; numerical defaults are chosen by MainFX.
- Only the Gradient group (On/Amount/Angle) and Mix with Original from the documented secondary controls are implemented. Borders, influence-layer controls, post-process gamma/alpha offset/blur/choke, texture/randomization, output modes (View Matte, Replace Alpha, Zoom, etc.), blend brightness/contrast and animation ease curves are not implemented; shared Continuum host framework controls are omitted.
- The checker mask is a closed-form cell field: even cells open center-out, odd cells open border-in. This is a clean-room approximation of "transparent areas increase in thickness" and is not a pixel-identical clone.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| `completion` | float | 0 | 0..100 percent | Transition progress from 0 (source only) to 100 (to only); animate to grow the checker transparency. |
| `tiles` | int | 8 | 2..64 tiles | Number of square checker cells along the longer frame dimension. |
| `center` | vec2 | [0.5,0.5] | vec2 | Normalized center of the checker grid in frame coordinates (0..1). |
| `rotation` | float | 0 | -360..360 degrees | Rotates the whole checker grid around Center in degrees. |
| `softness` | float | 15 | 0..100 percent | Half-width of the smooth reveal transition in normalized threshold units; 0 gives hard edges. |
| `stagger` | float | 25 | 0..100 percent | Adds checker-phase asymmetry between alternating cells; 100 reveals whole alternating cells first like a classic checkerboard. |
| `gradient_on` | bool | false | true / false | Modulates the wipe with a linear gradient so progress advances earlier on one side of the ramp. |
| `gradient_amount` | float | 50 | 0..100 percent | Strength of the linear-gradient threshold bias when Gradient On is active. |
| `gradient_angle` | float | 0 | -360..360 degrees | Direction of the linear gradient ramp in degrees; 0 runs left to right. |
| `mix_with_original` | float | 0 | 0..100 percent | 0 applies the full wipe; 100 keeps the original source throughout the active transition. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| `to` | image | yes | Incoming shot B / revealed image, supplied with `--effect-input to=<image>`. |

## Presets

| Preset | Description | Key settings |
| --- | --- | --- |
| `classic_checker` | Halfway pure checkerboard: alternating cells fully revealed and fully hidden. | completion=50, tiles=8, center=[0.5,0.5], rotation=0, softness=15, stagger=100 |
| `half_staggered` | Default-style staggered midpoint with soft anti-aliased checker edges. | completion=50, tiles=8, center=[0.5,0.5], rotation=0, softness=15, stagger=25 |
| `soft_diag` | Rotated, wide-edged diagonal checker with gradient bias. | completion=60, tiles=6, rotation=25, softness=40, stagger=20, gradient_on=true, gradient_amount=60, gradient_angle=30 |
| `fine_checker` | Dense 24-tile checker at 45% with crisp edges and stronger stagger. | completion=45, tiles=24, softness=5, stagger=50 |
| `quarter_center` | 25% symmetric center-out/edge-in checker growth with broad soft edges. | completion=25, tiles=8, stagger=0, softness=20 |
| `full` | 100%: output is the to image only. | completion=100 |

## Fuel budget and verification

The SDK 1.8.0 per-call budget is `min(2,000,000,000, 200,000,000 + width*height*1024)`. Completion-0 early-out uses no `to` sampling. The active path is direct arithmetic (floor/fract/trig) with no noise, loops, passes or extra inputs; four nearest `to` taps are fetched only on pixels whose mask is nonzero. Fuel is deterministic and constant per pixel.

License MIT. Built and validated with SDK 1.8.0 `Build.exe --check` and `--out ... --no-package`; render validation is performed by the suite harness.
