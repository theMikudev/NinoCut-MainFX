# CC Split 2

NinoCut MainFX effect `com.themikudev.mainfx.cc_split_2` (After Effects 27.0.1 Distort, Cycore CC Split 2, catalog `fx-native-cc-split-2`).

CC Split 2 opens a split or crack in the source layer between Point A and Point B. Split 1 and Split 2 independently control how far each side of the line separates (like a mouth or zipper opening and closing), Split % limits how much of the A -> B segment splits, and the Profile curve shapes the opening along the split, with the two sides reading the curve in opposite directions for asymmetric splits. Output is `rgba8`, same dimensions, premultiplied RGBA.

## Formula (explicit NinoCut definition)

Adobe documents Point A / Point B, Split 1 / Split 2 ("amount of splitting on each side between the Point A and Point B points") and the Profile (Options) curve but not the mapping. NinoCut uses this closed-form piecewise inverse displacement (pixel centers at integer coordinates, y down):

- **Line:** `A = (Point A.x * W, Point A.y * H)`, `B = (Point B.x * W, Point B.y * H)`, `D = B - A`, `L = hypot(D)`. Unit tangent `t = D / L` (or (1, 0) if `L <= 0.001`), unit normal `n = (-t.y, t.x)` (a 90-degree clockwise rotation in screen coordinates: for a left-to-right line, +n points downward/screen-below).
- **Coordinates:** for pixel `p = (x, y)`: along coordinate `u = dot(p - A, t)`, normalized position `tau = u / L`, signed normal distance `v = dot(p - A, n)`. Side + is `v >= 0`, side - is `v < 0`.
- **Span and weights:** `span = Split % / 100`. A pixel is inside the split window when `0 <= tau <= 1` and `q = (tau - 0.5) / span + 0.5` lies in `[0, 1]` (span 0 disables the split). Inside the window:
  - `w+ = Profile(q) * e(tau)` for side + (curve read from A to B),
  - `w- = Profile(1 - q) * e(tau)` for side - (curve read from B to A, i.e. mirrored along the segment, so asymmetric curves open the two sides differently),
  - `e(tau) = smoothstep(0, 0.03, tau) * smoothstep(0, 0.03, 1 - tau)` is a 3% end fade that guarantees the split closes smoothly at A and B even if the curve is non-zero at its endpoints. Outside the window `w+ = w- = 0`.
- **Piecewise displacement:** displacement is purely along `n` and its weight depends only on `u`, so the two sides never mix along the line and the inverse is exact:
  - Side + forward: `v_out = v_src + Split 1 * w+` for `v_src >= 0`.
  - Side - forward: `v_out = v_src - Split 2 * w-` for `v_src < 0`.
- **Inverse (per output pixel):**
  - Candidate +: `v+ = v - Split 1 * w+`, valid when `v+ >= 0`; source `q+ = p - Split 1 * w+ * n`.
  - Candidate -: `v- = v + Split 2 * w-`, valid when `v- < 0`; source `q- = p + Split 2 * w- * n`.
  - If the + candidate is valid it is used (so the + side wins in overlap/fold cases); else if the - candidate is valid it is used; else the pixel is in the opened gap and becomes transparent `(0, 0, 0, 0)`.
- **Result:** with positive Split 1 and Split 2, a transparent gap opens between `v = -Split 2 * w-` and `v = +Split 1 * w+`, with the two sides displaced outward by their own amounts. Negative split values move a side across the line, folding/overlapping it (the + side is drawn on top in the overlap). Source samples are bilinearly filtered and clamped when `q` lies inside `[0, W-1] x [0, H-1]`; samples outside the layer become transparent. With Split 1 = Split 2 = 0 (or outside the split window) the mapping is the identity.

## Defaults and NinoCut choices

Adobe does not document numeric defaults or ranges. NinoCut defaults: Point A [0.25, 0.5], Point B [0.75, 0.5] (horizontal split line left-to-right across the middle), Split 1 = 16 px, Split 2 = 16 px, Split % = 100, Profile = arched opening `[[0,0],[0.2,0.75],[0.5,1],[0.8,0.75],[1,0]]`. Ranges: split amounts -500..500 px, Split % 0..100.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| point_a | vec2 | [0.25,0.5] | normalized vec2 (0..1 = layer) | Start point of the split line in normalized layer coordinates (0..1 = layer extents). |
| point_b | vec2 | [0.75,0.5] | normalized vec2 (0..1 = layer) | End point of the split line in normalized layer coordinates. The directed line from Point A to Point B defines the split axis; its 90-degree normal separates the two sides. |
| split1 | float | 16 | -500..500 (pixels) | Separation amount on the + normal side of the directed line A -> B (below a horizontal left-to-right line in screen coordinates). Positive values move that side outward along +normal, negative values pull it across the line (fold/overlap). |
| split2 | float | 16 | -500..500 (pixels) | Separation amount on the - normal side of the directed line A -> B (above a horizontal left-to-right line). Positive values move that side outward along -normal, negative values pull it across the line (fold/overlap). |
| split_percent | float | 100 | 0..100 (percent) | Portion of the Point A -> Point B segment over which the split opens, centered on the segment midpoint. 100 opens along the whole segment; 50 opens only in the middle half; 0 keeps the split closed (identity). |
| profile | curve | [[0,0],[0.2,0.75],[0.5,1],[0.8,0.75],[1,0]] |  | Split profile curve (2..16 [x, y] pairs, x in 0..1 non-decreasing, y = opening weight). Sampled along the active split span: the + side reads Profile(t) from A to B, the - side reads the mirrored Profile(1 - t) from A to B, so an asymmetric curve opens the two sides differently. Endpoints should be 0 for a closed mouth shape. |

## Limits and edge cases

- Closed form, no loops: each pixel evaluates the line coordinates, at most two curve samples and one bilinear source lookup.
- Degenerate Point A = Point B falls back to a horizontal tangent (1, 0) and uses `L = 0.001`, so tau is effectively infinite and the split window is not entered (identity).
- With Split % < 100 the gap opens only over the centered portion of the segment; beyond it the layer is untouched.
- Positive splits larger than the layer height can push entire rows outside the layer bounds; those rows become transparent like any out-of-bounds source sample.
- Alpha is displaced together with premultiplied RGB.

## Presets

- **closed**: Zero splits: identity layer.
- **mouth_open**: Symmetric mouth opening: 22 px split on each side with the default arched profile.
- **wide_gap**: Large 40 px separation on both sides along a center line.
- **zipper**: Asymmetric profile with Split 1 = 28 and Split 2 = 10: the two sides open with different shapes.
- **double_lobes**: Two-lobe profile producing a wavy split opening on both sides.
- **half_span**: Split opens only across the middle 55% of the segment between A and B.
- **diagonal**: Diagonal split line from upper-left to lower-right.
- **overlap_fold**: Negative splits pull both sides across the line, folding the two halves over each other (+ side wins where they overlap).
