# CC Line Sweep

NinoCut MainFX effect `com.themikudev.mainfx.cc_line_sweep`, ported from After Effects 27.0.1 Transition -> Cycore -> CC Line Sweep (catalog `fx-native-cc-line-sweep`). Two-input transition: **source** is outgoing, **`to`** (`--effect-input to=<path>`) is the revealed underlying image.

## Behavior and formulas

- **Sweep axis**: direction unit vector `(cos(Direction), sin(Direction))`. Projection of the pixel offset from frame center is mapped over the frame extent: `span = width*|cos| + height*|sin|` pixels, `p = clamp(((x-width/2)*cos + (y-height/2)*sin)/span + 0.5, 0, 1)`. With Flip Direction, `p = 1 - p`. Direction 0 sweeps left-to-right, 90 top-to-bottom.
- **Lines**: thickness `T = clamp(thickness, 1, 512)` px. Number of lines `n = max(round(span / T), 1)`; line index `i = min(floor(p*n), n-1)`, position inside the line `f = clamp(p*n - i, 0, 1)`.
- **Slant** `k = clamp(slant, 0, 99) / 99`:
  - Line `i` starts at completion `start_i = (1-k) * i / n`.
  - Line `i` takes `dur = k + (1-k)/n` to sweep its thickness; a pixel at `f` inside line `i` is crossed at `target = start_i + dur * f`.
  - At `k = 0` (Slant 0): `start_i = i/n`, `dur = 1/n`, lines are strictly sequential (target reduces to `(i+f)/n = p`, i.e. a linear sweep). At `k = 0.99...` (Slant 99): starts are nearly 0 and `dur ≈ 1`, so all lines start at almost the same time but each still wipes only its own strip.
- **Mask**: progress `c = clamp(completion, 0, 100)/100`; exact endpoints `c <= 1e-6 -> 0` (source), `c >= 1 - 1e-6 -> 1` (`to`). Otherwise `mask = clamp((c - target) / aa + 0.5, 0, 1)` with a roughly 1-pixel anti-aliased front `aa = min(0.15, dur / T)`.
- Output is the premultiplied RGBA mix `mix(source, to, mask)`.

## Inputs
| Name | Role | Required | Description |
| --- | --- | --- | --- |
| source | source | implicit | Outgoing image. |
| to | image | yes | Incoming image revealed by the line sweep. |

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| completion | float | 0 | 0..100 (percent) | Completion percentage of the transition; animate 0..100. |
| direction | float | 0 | -360..360 (degrees) | Angle in which the source layer is wiped (0 = left-to-right, 90 = top-to-bottom). Not animatable, per the Cycore manual. |
| thickness | float | 8 | 1..512 (pixels) | Thickness of each wiping line measured along the sweep direction. Not animatable, per the Cycore manual. |
| slant | float | 0 | 0..99 | Overlap of lines: 0 = a new line starts only after the previous one finished; 99 = all lines start at the same time. |
| flip_direction | bool | false | bool | Flips the transition direction (e.g. right-to-left instead of left-to-right). |

## Presets
- **sequential**: 50% sequential left-to-right line sweep (Slant 0), 12 px lines.
- **diagonal_overlap**: 50% 45-degree diagonal sweep with heavy line overlap.
- **vertical_reverse**: 75% top-to-bottom sweep running from the opposite side.
- **all_at_once**: 60% nearly simultaneous line starts (Slant 90).
- **full**: Fully on the to image.

## Notes and limits
The CycoreFX HD 1.8.9 manual documents Completion, Direction (not animatable), Thickness (not animatable), Slant (0 = no overlap / a new line waits for the previous one, 99 = all lines start at once), Flip Direction; it gives no defaults, full Slant range or wipe algorithm. NinoCut uses defaults Completion 0, Direction 0 deg, Thickness 8 px, Slant 0, Flip Direction off. Slant range is 0..99 as documented. Direction is -360..360 deg; Thickness is 1..512 px; `span` is at least 1 px. The start/duration interpolation and anti-aliased front formula are NinoCut choices. One bilinear tap per channel on `to`; closed form per pixel.