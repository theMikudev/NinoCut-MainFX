# BCC Criss-Cross Wipe

NinoCut MainFX effect `com.themikudev.mainfx.bcc_criss_cross_wipe` - a clean-room, single-pass remake of the documented Boris FX Continuum 2027 effect **BCC Criss-Cross Wipe** (BCC Transitions). It was implemented only from public research notes and published control descriptions. No Boris FX source code, binaries or presets were used. Boris FX and Continuum are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.

## Behavior

BCC Criss-Cross Wipe is documented as joining two independent Multi-Stripe filters to produce wipes in assorted patterns; at default settings it resembles a grid wipe. Documented stripe controls include Stripe Width, Stripe Offset, Stripe Count, Manual Separation, Randomize Stripes (Off, Width, Position, Coherent Position, Position and Width, Coherent Pos and Width), Amount, Seed and Morph Rate, plus Gradient On/Amount/Angle, borders, influence, texture, post-process, composite and animation groups.

### Clean-room model

1. **Inputs / output**: source is the outgoing clip (premultiplied RGBA); required input `to` is the revealed clip. Output is premultiplied RGBA8 at source dimensions.
2. **Early-outs**: completion 0 returns the source untouched; completion 100 returns `to` untouched. Mix is bypassed at both endpoints.
3. **Crossed stripe fields**: frame coordinates relative to the frame center are rotated by Rotation and divided by the stripe period `max(width,height)/stripe_count`. Both axes add `stripe_offset/100`. The two sets are `v` (stripes perpendicular to the rotated y axis) and `u` (stripes perpendicular to the rotated x axis); their union forms a grid/lattice.
4. **Width and separation**: base width fraction `wf = stripe_width/100 * (1 - manual_separation/100)`, clamped to 0.02..0.98. Per-stripe randomization can offset each stripe phase by `amount * (hash - 0.5)` cells (Position) and/or scale its width by `1 + amount * (2*hash - 1) * 0.75` (Width), clamped to 0.02..0.98. Hashes use the stripe index, seed and a stepped morph state `seed + floor(time * morph_rate * 4) * 3.17`.
5. **Per-set threshold**: local distance from the stripe centerline is `l = |fract(coord) - 0.5| * 2` (0 at centerline, 1 at period boundary). Inside the stripe (`l <= w`) the threshold is `0.5 * l / w`, so transparency opens from the centerline and reaches the stripe edges at completion 0.5. Outside (`l > w`) the threshold is `0.5 + 0.5 * (l - w) / (1 - w)`, so gaps fill inward in the second half. The threshold is continuous at `l = w`.
6. **Combined field**: `th = min(thA, thB)`, which is the union of both stripe sets opening: at completion 0.5 all stripe areas are revealed and isolated source islands remain in the gaps, giving the default grid-like criss-cross wipe; completion 1 fills the frame.
7. **Gradient On**: shifts `th` by `-amount * 0.5 * (g01 - 0.5)`, advancing the reveal earlier at the ramp's high end.
8. **Edge Softness**: half-width `sw = edge_softness/100 * 0.15` (0 = hard step). Mask is `smoothstep(th - sw, th + sw, c)`.
9. **Mix with Original**: scales the mask by `1 - mix/100` without extra source fetches. Pixels with mask 1 read only `to`; mask 0 keeps source.

### Clean-room approximations and omitted controls

- The official notes do not provide Multi-Stripe internals, numerical defaults/ranges or the exact join rule. This plugin uses two orthogonal stripe fields combined by `min` threshold; widths/thresholds/stripe orientation and all defaults are clean-room choices.
- Randomize Stripes implements only Off, Position, Width and Position and Width. The documented Coherent Position and Coherent Pos and Width modes are approximated by the non-coherent modes (no per-stripe prefix accumulation loop). Morph Rate steps the random state at `4 * morph_rate` changes per second rather than continuous evolution.
- Borders, influence layers, texture/fractal-noise groups, post-process and blend controls, output modes (Zoom, View Matte, etc.) and animation ease curves are not implemented; shared Continuum host framework controls are omitted.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| `completion` | float | 0 | 0..100 percent | Transition progress from 0 (source only) to 100 (to only); animate to drive the criss-cross stripe wipe. |
| `stripe_count` | int | 8 | 1..64 stripes | Number of stripe periods per axis along the longer frame dimension. |
| `stripe_width` | float | 50 | 1..100 percent | Stripe width as a percent of each stripe period before Manual Separation is applied. |
| `stripe_offset` | float | 0 | -100..100 percent | Shifts both perpendicular stripe sets along their stripe-normal axes as a percent of one stripe period. |
| `manual_separation` | float | 0 | 0..99 percent | Adds a gap by shrinking the effective stripe width by this percentage. |
| `rotation` | float | 0 | -360..360 degrees | Rotates the whole crossed stripe pattern around the frame center in degrees. |
| `edge_softness` | float | 8 | 0..100 percent | Softness of the wipe threshold in normalized field units; 0 gives hard stripe and gap edges. |
| `randomize` | enum | "Off" | Off / Position / Width / Position and Width | Randomizes stripe position, stripe width, both, or neither using deterministic per-stripe hashes. |
| `random_amount` | float | 25 | 0..100 percent | Strength of stripe position and/or width randomization when Randomize Stripes is not Off. |
| `seed` | int | 1 | 0..9999 seed | Seed for the deterministic stripe randomization hashes. |
| `morph_rate` | float | 0 | 0..10 x | Rate at which the randomized stripe pattern jumps to a new deterministic random state over time; 0 keeps it static. |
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
| `grid_half` | Default-style halfway criss-cross grid: stripe union revealed, source islands remain in the gaps. | completion=50, stripe_count=8, stripe_width=50, stripe_offset=0, manual_separation=0, rotation=0, edge_softness=8 |
| `diagonal_weave` | Rotated 45-degree lattice with wider separation and a soft edge. | completion=55, stripe_count=10, stripe_width=55, manual_separation=20, rotation=45, edge_softness=12 |
| `random_stripes` | Twelve randomized stripe widths and positions per axis with a bold gap. | completion=40, stripe_count=12, stripe_width=45, randomize="Position and Width", random_amount=60, seed=7, edge_softness=6 |
| `soft_gradient_cross` | Wide soft-edged lattice biased by a diagonal gradient. | completion=60, stripe_count=6, stripe_width=60, edge_softness=35, gradient_on=true, gradient_amount=60, gradient_angle=30 |
| `wide_cross` | Early wipe with five broad stripes and moderate separation. | completion=35, stripe_count=5, stripe_width=70, manual_separation=10, edge_softness=10 |
| `full` | 100%: output is the to image only. | completion=100 |

## Fuel budget and verification

The SDK 1.8.0 per-call budget is `min(2,000,000,000, 200,000,000 + width*height*1024)`. Completion-0 early-out uses no `to` sampling. The active path is direct arithmetic plus up to four `hash2` calls per pixel only when randomization is on; there are no loops, passes, noise samples or extra inputs. Four nearest `to` taps are fetched only on pixels whose mask is nonzero; mask-1 pixels fetch only `to`. Fuel is deterministic and constant per pixel.

License MIT. Built and validated with SDK 1.8.0 `Build.exe --check` and `--out ... --no-package`; render validation is performed by the suite harness.
