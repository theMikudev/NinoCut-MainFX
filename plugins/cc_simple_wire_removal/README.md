# CC Simple Wire Removal

NinoCut MainFX effect `com.themikudev.mainfx.cc_simple_wire_removal` (After Effects 27.0.1 Keying, CycoreFX HD, catalog `fx-native-cc-simple-wire-removal`).

CC Simple Wire Removal removes a single unwanted wire or support rod along a two-point path from **Point A** to **Point B**. **Thickness** sets the width of the removal strip and **Slope** sets how abrupt its edge is. **Removal Style** picks how the covered pixels are replaced: **Fade** clears the path so the background shows through, **Frame Offset** copies from the previous or next frame, **Displace** replaces the strip with pixels sampled from outside the strip along the perpendicular, and **Displace Horizontal** does the same with horizontal-only sampling. **Mirror Blend** shifts blending between the primary and mirrored replacement samples for the two Displace styles.

## After Effects reference
After Effects 27.0.1 -> Keying -> CC Simple Wire Removal (CycoreFX HD 1.8.9; catalog `fx-native-cc-simple-wire-removal`). Adobe/Cycore document: Point A and Point B (endpoints of the removal path; Adobe's example defines a horizontal line), Removal Style (Fade; Frame Offset; Displace; Displace Horizontal), Thickness (width of the removal path; Adobe's example uses 100 and advises using only as wide a value as necessary), Slope (lower values give a gradual transition into the removal path, higher values make the edge abrupt), Mirror Blend (Supervised, default 25; used only by Displace and Displace Horizontal), and Frame Offset (Supervised; selects the previous or subsequent frame; used only by Frame Offset style). Adobe presents the effect for steady shots and one wire per instance; multiple wires need multiple instances. Defaults, numeric ranges and keyframability are not documented for most controls. Adobe's effect list marks 8/16/32-bpc and multi-frame rendering yes; Cycore's feature list grants 16-bpc to all plug-ins and does not list this effect among the 32-bpc-capable ones. Adobe's example uses Fade.

## NinoCut implementation and formulas
- **Input/output**: premultiplied RGBA8 source in/out, same dimensions. Optional inputs `previous` (role previous_frame) and `next` (role next_frame) are filled automatically from the render sequence for Frame Offset style. Single shader, no passes; at most 12 bilinear taps plus 4 source taps per pixel.
- **Wire path**: Point A and Point B are normalized layer coordinates (0..1) converted to pixels with `(x*width, y*height)`. For each pixel, the closest point on the clamped segment A-B is computed (`t = clamp(dot(p-A, B-A)/|B-A|^2, 0, 1)`); `dist` is the pixel distance to that closest point. For a zero-length segment the closest point is A and the perpendicular falls back to the radial direction from A.
- **Strip weight**: `hw = thickness/2`, `soft = (1 - slope/100) * hw`. Weight = 0 when thickness = 0; 1 for `dist <= hw`; inside the falloff zone `clamp(1 - (dist - hw)/soft, 0, 1)` when `soft > 0`; slope 100 gives a hard cut at `hw`. Slope 0 spreads the falloff over a full extra `hw` (total reach = thickness).
- **Fade**: premultiplied RGB and alpha are multiplied by `1 - weight`: the strip becomes transparent so the underlying layer/background shows through (RGB is scaled too, keeping straight color).
- **Frame Offset**: replacement = previous frame when `frame_offset = -1`, next frame when `+1`, source when 0; output = `mix(source, replacement, weight)`. **Cap**: NinoCut declares `frame_offset` as int -1..+1 because the host provides only the immediate previous and next frames; offsets beyond one frame are not available. Unavailable boundary frames (for example frame 0 or a single-frame render) sample as 0 (transparent black), so the strip clears to transparent black there.
- **Displace**: outward perpendicular unit vector `n` points from the closest point to the pixel (segment normal `(-ab_y, ab_x)/|ab|` when the pixel lies on the line). `reach = max(hw + soft, 1)`. Primary sample = `closest + n*reach` (outside the strip on the pixel's side), mirror sample = `closest - n*reach` (outside the strip on the opposite side). Replacement = `mix(primary, mirror, mirror_blend/100)`, sampled bilinearly with clamped edges. Covered pixels = `mix(source, replacement, weight)`.
- **Displace Horizontal**: samples are constrained to the horizontal line through the pixel: primary = `(x - reach, y)`, mirror = `(x + reach, y)`, replacement = `mix(primary, mirror, mirror_blend/100)` (bilinear, clamped). For vertical wires this pulls pixels from both sides; for horizontal wires the horizontal samples stay inside the wire band, which matches the horizontal-only limitation of the style.
- **Mirror Blend**: 0..100 (Adobe default 25, used only by Displace / Displace Horizontal). 0 uses only the primary sample, 100 only the mirror sample.
- **Defaults (NinoCut choices; most AE defaults are unpublished)**: Point A [0.25, 0.5], Point B [0.75, 0.5], Removal Style Fade (Adobe's example style), Thickness 20 px, Slope 50, Mirror Blend 25 (documented), Frame Offset 0. Caps: thickness 0..500 px, slope 0..100, mirror_blend 0..100, frame_offset -1..+1.
- **Limits**: one wire segment per instance (chain instances for several wires); the Displace replacement is a geometric perpendicular/horizontal sample, not a content-aware fill; Frame Offset cannot reach frames further than +/-1; alpha is handled as premultiplied RGBA8 throughout.

## Inputs
| Name | Role | Required | Description |
| --- | --- | --- | --- |
| previous | previous_frame | false | Previous frame for Frame Offset -1; supplied automatically during sequence renders, 0 when unavailable. |
| next | next_frame | false | Next frame for Frame Offset +1; supplied automatically during sequence renders, 0 when unavailable. |

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| point_a | vec2 | [0.25,0.5] | normalized vec2 (0..1 = layer) | Start point of the wire-removal path in normalized layer coordinates (0..1 across width/height). NinoCut default [0.25, 0.5]; Adobe does not publish a default. |
| point_b | vec2 | [0.75,0.5] | normalized vec2 (0..1 = layer) | End point of the wire-removal path in normalized layer coordinates (0..1). NinoCut default [0.75, 0.5]; Adobe does not publish a default. |
| removal_style | enum | "Fade" | Fade, Frame Offset, Displace, Displace Horizontal | Fade clears the path (premultiplied RGB and alpha multiplied by 1 - weight) so the background shows through; Frame Offset replaces the path with pixels from the previous/next frame; Displace replaces it with pixels sampled outside the strip along the perpendicular; Displace Horizontal uses Displace sampling restricted to horizontal offsets. |
| thickness | float | 20 | 0..500 (pixels) | Width of the removal path in pixels: the core removal weight is 1 within thickness/2 of the segment. NinoCut default 20 and cap 0..500 px (Adobe example uses 100, no documented default/range). |
| slope | float | 50 | 0..100 (percent (higher = more abrupt)) | Softness of the removal path edge. Lower values give a gradual transition, higher values make the edge abrupt: the linear falloff zone is (1 - slope/100) * thickness/2 pixels beyond the core; 100 gives a hard edge. NinoCut default 50. |
| mirror_blend | float | 25 | 0..100 (percent) | Used only by Displace and Displace Horizontal. Shifts blending toward the mirrored replacement sample: replacement = mix(primary, mirror, mirror_blend/100). Adobe documents default 25; NinoCut uses 25 and caps 0..100. |
| frame_offset | int | 0 | -1..1 (frames) | Used only by Frame Offset style. -1 takes the previous frame, +1 the next frame, 0 keeps the source. NinoCut caps the offset to -1..+1 (only immediate previous/next frames are supplied); unavailable boundary frames sample as 0. |

## Presets

| Preset | Description |
| --- | --- |
| fade_horizontal_wire | Fade a horizontal wire from (0.1, 0.5) to (0.9, 0.5), 12 px thick, slope 50. |
| fade_diagonal_wire | Fade a diagonal wire from (0.15, 0.2) to (0.85, 0.8) with a gradual edge (slope 30). |
| fade_soft_wide | Wide 24 px vertical fade with very gradual edge (slope 15). |
| frame_offset_previous | Frame Offset style using the previous frame (offset -1) on a horizontal wire. |
| frame_offset_next | Frame Offset style using the next frame (offset +1) on a horizontal wire. |
| displace_vertical_wire | Displace a vertical rigging wire from outside the strip along the perpendicular (mirror blend 25). |
| displace_diagonal_wire | Displace a diagonal wire with stronger mirror blend (60). |
| displace_horizontal_vertical_wire | Displace Horizontal on a vertical wire: purely horizontal sampling from both sides. |
| displace_horizontal_hard_edge | Displace Horizontal with hard edge (slope 100) and 75% mirrored sample on a diagonal wire. |

## Build

```pwsh
& 'D:/fx/ninocut-sdk-v1.5.1/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/cc_simple_wire_removal' --check --json
& 'D:/fx/ninocut-sdk-v1.5.1/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/cc_simple_wire_removal' --json
```

License MIT. Original NinoCut DSL v3 implementation.
