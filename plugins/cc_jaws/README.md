# CC Jaws

NinoCut MainFX effect `com.themikudev.mainfx.cc_jaws`, ported from After Effects 27.0.1 -> Transition -> CC Jaws (CycoreFX HD, catalog `fx-native-cc-jaws`). Requires the extra image input **to** (`--effect-input to=shot2.png`); the implicit `source` input is the outgoing image.

## Behavior
CC Jaws is a two-input transition that eats the outgoing image with a repeating tooth-shaped split to reveal the incoming `to` image.

### Closed-form geometry
1. **Local frame**: let `(dx, dy) = (x, y) - Center * (width, height)` and `theta = radians(Direction)`. Direction vector `(ux, uy) = (cos theta, sin theta)`. If **Reverse Transition** is on, both components are negated, so the wipe travels in the opposite direction. Along-cut coordinate `u = dx*ux + dy*uy` (wipe travel axis) and across-cut coordinate `v = -dx*uy + dy*ux` (tooth pattern axis). At Direction 0 the cut line runs vertically and sweeps left to right; at 90° it runs horizontally and sweeps top to bottom.
2. **Travel**: project the four layer corners relative to Center onto `(ux, uy)` and take `pmin`/`pmax`. With `H = clamp(Height, 0, 2000)`, margin `m = 2 + H/2`, and completion `c = clamp(Completion, 0, 100)/100`, the base line position is `base(c) = mix(pmin - m, pmax + m, c)`. At `c = 0` the most advanced tooth is still before the frame (only source); at `c = 1` the least advanced tooth has passed the whole frame (only `to`). For any pixel, `base(c)` sweeps along Direction and the line rotates around Center.
3. **Tooth profile**: with period `W = max(Width, 1)` and `p = fract(v / W)` in [0, 1), `tri = 1 - |2p - 1|`:
   - **Spikes**: `profile = tri` (triangular shark-like teeth, valleys at `p = 0`, peaks at `p = 0.5`).
   - **Robo Jaw**: `profile = clamp((tri - 0.25) * 2, 0, 1)` (symmetric trapezoidal teeth: flat valley, sloped sides, flat peak, mechanically like a doorway).
   - **Block**: `profile = (p >= 0.25 && p < 0.75) ? 1 : 0` (rectangular 50%-duty block teeth).
   - **Waves**: `profile = 0.5 - 0.5 * cos(2*pi*p)` (smooth round sinusoidal teeth).

   The signed tooth offset around the base line is `(profile - 0.5) * H`, spanning ±H/2 (full peak-to-valley height H).
4. **Signed distance and coverage**: `edge = base + (profile - 0.5) * H`; `sd = edge - u` (positive where the tooth edge has passed, i.e. `to` is revealed). Interior pixels use linear one-pixel anti-aliasing `m = clamp(sd + 0.5, 0, 1)`; at `Completion <= 0` `m = 0` and at `Completion >= 100` `m = 1`, guaranteeing exact endpoints.
5. **Composite**: premultiplied output is `mix(source, to, m)` for RGBA (alpha included), clamped 0..1. `to` is sampled with bilinear filtering, clamped addressing.

The formula is evaluated per pixel with a single shader, no passes, no tables and no loops: closed-form SDF math with constant cost per pixel.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| completion | float | 0 | 0..100 (percent) | Transition progress 0..100. 0 shows only the source image, 100 reveals only the to image. Keyframe this control to animate the bite wipe. |
| center | vec2 | [0.5,0.5] | normalized vec2 (0..1 = layer) | Point of origin for the wipe and pivot point for Direction, in normalized layer coordinates (0..1 across width/height). |
| direction | float | 0 | -360..360 (degrees) | Rotation angle of the break/cut line and direction of wipe travel: 0 sweeps left to right with a vertical toothed edge; 90 sweeps top to bottom with a horizontal edge. |
| height | float | 32 | 0..2000 (pixels) | Peak-to-valley height of the teeth in pixels (0 gives a straight edge). |
| width | float | 32 | 1..2000 (pixels) | Horizontal period (tooth width) of the repeating tooth pattern in pixels. |
| shape | enum | "Spikes" | Spikes, Robo Jaw, Block, Waves | Tooth profile: Spikes (triangular shark teeth), Robo Jaw (trapezoidal mechanical teeth), Block (rectangular teeth), Waves (smooth round sinusoidal teeth). |
| reverse_transition | bool | false | bool | Reverses the wipe travel: the toothed edge enters from the opposite side and moves against Direction, while completion 0 still shows source and 100 shows to. |

## Notes, defaults and limits
- Adobe/Cycore's manual and parts entry document the controls **Completion**, **Center**, **Direction**, **Height**, **Width**, **Shape** (Spikes, Robo Jaw, Block, Waves) and **Reverse Transition**, but not numeric defaults, ranges, units or the exact tooth geometry. NinoCut defaults: Completion 0, Center [0.5, 0.5], Direction 0°, Height 32 px, Width 32 px, Shape `Spikes`, Reverse Transition off. Height/Width are interpreted in pixels; ranges are 0..2000 px and 1..2000 px.
- Direction sets the cut-line rotation and travel axis; the wipe base line passes through `Center` at the completion where `base(c) = 0` (50% for a centered pivot on a symmetric frame). Reverse Transition runs the wipe in the opposite direction along the same axis while preserving Completion 0 = source, 100 = `to`.
- Anti-aliasing is a 1-pixel ramp measured along the travel axis; steeply sloped tooth flanks therefore get slightly wider perpendicular coverage than one pixel. Endpoints (0% and 100%) bypass the ramp for exact source/to frames.
- Shape names are exact After Effects option labels; the manual introduction mentions "three tooth shapes" while listing four, and all four listed shapes are implemented.
- Cost is O(1) per pixel (one shader pass) and well inside the 200M fuel budget. Output is premultiplied RGBA8.

## Presets
| Preset | Completion | Center | Direction | Height | Width | Shape | Reverse |
| --- | --- | --- | --- | --- | --- | --- | --- |
| spikes_quarter | 25 | [0.5, 0.5] | 0 | 32 | 32 | Spikes | off |
| robo_half | 50 | [0.5, 0.5] | 45 | 40 | 48 | Robo Jaw | off |
| block_three_quarter | 75 | [0.5, 0.5] | 90 | 28 | 40 | Block | off |
| waves_half | 50 | [0.5, 0.5] | 0 | 36 | 56 | Waves | off |
| spikes_reverse | 50 | [0.5, 0.5] | 0 | 32 | 32 | Spikes | on |
| off_center_origin | 50 | [0.25, 0.5] | 0 | 24 | 24 | Spikes | off |
| full | 100 | [0.5, 0.5] | 0 | 32 | 32 | Spikes | off |

## Build
`Build.exe --dir plugins\cc_jaws --check --json` ; `Build.exe --dir plugins\cc_jaws --json`.

License MIT. Original NinoCut DSL v3 implementation.
