# CC Split

NinoCut MainFX effect `com.themikudev.mainfx.cc_split` (After Effects 27.0.1 Distort, Cycore CC Split, catalog `fx-native-cc-split`).

CC Split opens a split or crack in the layer between two user-definable points, Point A and Point B. Split sets the signed separation in pixels: positive values move the two sides apart by half the Split each, opening a mouth/zipper-shaped transparent gap between the points; negative values move the halves toward each other. Output is `rgba8`, same dimensions, premultiplied RGBA sampled bilinearly.

## Formula (explicit NinoCut definition)

Normalized points are converted to pixels: `A = (point_a.x*(W-1), point_a.y*(H-1))`, `B = (point_b.x*(W-1), point_b.y*(H-1))`. Let `L = |B-A|`, `t = (B-A)/L`, and `n = (-t.y, t.x)`. If `L <= 0.0001` (Point A = Point B) the map is exact identity.

For each output pixel `p`:

- **Local split coordinates:** `a = (p-A)·t` (distance along Point A to Point B) and `b = (p-A)·n` (signed distance from the split line).
- **Segment profile:** `s = clamp(a / L, 0, 1)`, `g = sin(pi*s)`. Thus `g=0` at and outside both endpoints and `g=1` at the midpoint; the split exists only between Point A and Point B and closes in a smooth lens/mouth taper at both ends.
- **Half displacement:** `h = 0.5 * clamp(Split, -500, 500) * g` pixels.
- **Piecewise inverse:**
  - For the `b >= 0` side: `b_src = b - h`.
  - For the `b < 0` side: `b_src = b + h`.
  - When `Split > 0` and `|b| < h`, the pixel lies in the opened gap and is transparent `(0,0,0,0)`.
  - When `Split < 0`, no gap is produced: both branches move their samples inward by `|h|`, so source content from farther out on each side is pulled toward the cut line and the two halves overlap/crop near the line (the single same-side branch is sampled).
- **Source coordinate:** `q = A + t*a + n*b_src`. Axis position `a` is unchanged, so the inverse is closed form with no iteration.

If `q` is inside `[0, W-1] x [0, H-1]` (0.0005 px tolerance, clamped to layer bounds before sampling) the source is sampled bilinearly with clamped addressing and premultiplied RGBA; otherwise the output pixel is transparent. Positive Split moves the `+n` half toward `+n` and the `-n` half toward `-n`, so the total gap at the midpoint is `Split` pixels.

## Defaults and limits (NinoCut choices)

Adobe/Cycore documents Point A, Point B, and Split, but not numeric defaults, units/ranges, profile shape, or alpha handling. NinoCut defaults: Point A `[0.3, 0.5]`, Point B `[0.7, 0.5]`, Split `0` pixels. Ranges: Split `-500..500` pixels (clamped), normalized vec2 points (all keyframeable). Only the Split control from CC Split is exposed; the manual does not document a percent control for CC Split (CC Split 2's separate Split 1/Split 2/Profile controls are a different effect and are not included). Limits: one pass, one bilinear tap per pixel, single smooth `sin(pi*s)` profile, no iteration, no gap anti-aliasing beyond sampling, no edge-softness/angle options.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| point_a | vec2 | [0.3,0.5] | normalized vec2 (0..1 = layer) | Start point of the split segment in normalized layer coordinates (0..1). The split opening fades to zero at this endpoint. |
| point_b | vec2 | [0.7,0.5] | normalized vec2 (0..1 = layer) | End point of the split segment in normalized layer coordinates (0..1). The split opening fades to zero at this endpoint. |
| split | float | 0 | -500..500 (pixels) | Signed total separation in pixels. Positive opens a transparent crack between Point A and Point B (widest at the midpoint); negative moves both halves inward for overlap/crop; 0 is identity. |

## Presets

| Preset | Description |
| --- | --- |
| identity | Split 0: no displacement. |
| mouth_open | Horizontal 70%-wide segment, Split 16 px: opens a mouth-shaped transparent gap widest at the middle. |
| crack_diagonal | Diagonal segment, Split 20 px: diagonal crack widest at its midpoint. |
| vertical_crack | Vertical segment, Split 14 px: vertical lens-shaped crack. |
| large_split | Long horizontal segment, Split 28 px: strongly opened split. |
| overlap_negative | Split -10 px: halves move inward toward the cut line, overlapping/cropping content there instead of opening a gap. |
| small_mouth | Short tilted segment, Split 6 px: small subtle opening. |

## Notes and limitations

- **Gap behavior:** for positive Split the opened region has zero alpha (a true hole in the layer). Because NinoCut runs the effect on the layer only, anything behind the layer shows through that gap in a composition.
- **Negative Split:** halves are pulled inward; because a single output pixel cannot show both crossed source halves, the same-side inverse branch is used, hiding/replacing content near the cut line rather than blending the two sides.
- **Outside the segment:** `g=0` for `a <= 0` and `a >= L`, so content beyond Point A or Point B is completely unchanged; moving the points closer shrinks the split region.
- **Orientation:** `n` is the left-hand 90-degree perpendicular of A-to-B (`(-t.y, t.x)`). Positive Split separates the two sides symmetrically by half each; the gap is widest at the segment midpoint.
- **Clipping and alpha:** displaced content sampling outside the source rectangle becomes transparent; premultiplied RGB and alpha are warped together; degenerate Point A = Point B is exact identity.
