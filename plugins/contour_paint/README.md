# Contour Paint

NinoCut MainFX effect `com.themikudev.mainfx.contour_paint`, a clean-room 1:1 remake of the documented After Effects 27.0.1 Stylize -> Contour Paint effect (research entry `native_n21-stylize.md`).

Contour Paint smears footage along its edges (contours) and reduces colors to flat, hand-drawn-looking fills. Each frame is processed in documented stages: detect contours (flow direction and strength at edges), modify contours (Offset Flow Angles, Quantize Flow Angles, Edge Strength Adjustment, Freehand Flow Adjustments), smear pixels along the contour flow (Stylization, Cleanliness, Smear Iterations, Apply to Alpha) and paint flat color fills along the same flows with a reduced palette (Color Reduction: Draw Color Fills, Reduction Method, Posterization Level, Custom Color Set; Fill Rendering: Feathering, Opacity; Limit Fills by Edge Strength: Low/High Strength). An optional external edge layer can supply the edges used for smearing while Color Reduction always uses the effect layer's own edges. The Edge Map view visualizes the detected edges and flow as cyan arrows whose direction and opacity show flow direction and magnitude.

After Effects does not publish internal formulas, ranges, palette algorithms, or defaults for Contour Paint. Everything below marked *clean-room* is a deterministic NinoCut choice reproducing the documented behavior; it does not use Adobe's proprietary code.

## Documented controls implemented

| AE control / group | NinoCut parameter(s) | Notes |
| --- | --- | --- |
| View (Final Result, Edge Map) | `view` | Edge Map group. |
| Take Edges from Layer | `take_edges_from_layer` + optional input `edge_map` | `External Edge Layer` reads the extra edge map input; falls back to the current layer when the map has no gradient. |
| Edge Layer Behavior (Center Map, Stretch Map to Fit, Tile Map) | `edge_layer_behavior` | Clean-room mapping; see caps. |
| Offset Flow Angles | `offset_flow_angles` (deg) | Rotates all flow angles. |
| Quantize Flow Angles | `quantize_flow_angles` (deg) | 0 = off; 15/30/45/60/90 or any custom increment. |
| Edge Strength Adjustment | `edge_strength_adjustment` (%) | Multiplies edge strength by `2^(v/50)`; feeds Limit Fills. |
| Freehand Flow Adjustments / Tools (Change Contour Flow, Remove Contour Flow, Delete Strokes) | `freehand_tool`, `freehand_path`, `freehand_angle` | Programmatic freehand stroke as a normalized polyline. |
| Brush Size / Brush Pressure | `brush_size` (px), `brush_pressure` (%) | Tool options. |
| Stylization | `stylization` (%) | Scales streamline step length. |
| Cleanliness | `cleanliness` (%) | Widens gradient analysis scale (smooths fine detail away). |
| Smear Iterations | `smear_iterations` (1..8) | Capped clean-room range. |
| Apply to Alpha | `apply_to_alpha` | Smears alpha with RGB. |
| Draw Color Fills (None, Over Smeared Image, Only) | `draw_color_fills` | Default None. |
| Reduction Method (K-Means, Median, Match to Nearest Custom Color) | `reduction_method` | See formulas. |
| Posterization Level | `posterization_level` (1..16) | AE example captions show level 9; clean-room default 8. |
| Custom Color Set | `custom_color_set` (gradient, up to 8 swatches) | Eyedropper palette. |
| Feathering | `feathering` (px) | 5-tap fill-buffer blur. |
| Opacity (fills) | `opacity` (%) | Fill opacity. |
| Low Strength / High Strength | `low_strength`, `high_strength` (%) | Limit Fills by Edge Strength (own-layer adjusted edge strength). |

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| view | enum | "Final Result" | Final Result, Edge Map | Final Result shows the finished output; Edge Map shows detected contour edges and flow direction/magnitude as cyan arrows (green = Change Contour Flow freehand area, red = Remove Contour Flow). |
| take_edges_from_layer | enum | "Current Layer" | Current Layer, External Edge Layer | Current Layer analyses the effect layer; External Edge Layer uses the optional edge_map input to drive smearing (Color Reduction always uses own-layer edges). |
| edge_layer_behavior | enum | "Stretch Map to Fit" | Center Map, Stretch Map to Fit, Tile Map | How the external edge map is mapped: Center/Stretch sample at layer pixel coordinates with clamp (identical for same-size maps because the ABI exposes no input dimensions); Tile Map repeats the map with wrap. |
| offset_flow_angles | float | 0 | -180..180 (deg) | Rotates every flow angle in the edge map by this many degrees. |
| quantize_flow_angles | float | 0 | 0..180 (deg) | Snaps every flow angle to the nearest increment (0 = off; notches 0, 15, 30, 45, 60, 90 degrees plus custom values). |
| edge_strength_adjustment | float | 0 | -100..100 (%) | Boosts or reduces detected edge strength values by 2^(value/50) (0.25x..4x); also changes which edges Limit Fills by Edge Strength picks up. |
| freehand_tool | enum | "Change Contour Flow" | Change Contour Flow, Remove Contour Flow, Delete Strokes | Freehand brush applied along freehand_path: Change Contour Flow blends flow angles toward freehand_angle, Remove Contour Flow reduces flow magnitude, Delete Strokes ignores the path. |
| freehand_angle | float | 0 | -180..180 (deg) | New flow direction in degrees (0 = +x) for Change Contour Flow inside the brush. |
| brush_size | float | 24 | 1..256 (px) | Diameter of the active freehand brush in pixels. |
| brush_pressure | float | 100 | 0..100 (%) | Strength of the active freehand brush (blend amount for Change Contour Flow, removal amount for Remove Contour Flow). |
| stylization | float | 50 | 0..100 (%) | How exaggerated the smearing looks; scales streamline step length from 0.75 px to 5 px. |
| cleanliness | float | 30 | 0..100 (%) | How much fine detail is smoothed away; widens gradient analysis scale from 1 px to 7 px. |
| smear_iterations | int | 2 | 1..8 | Number of smearing iterations applied in a row along contour flow (clean-room cap 1..8 for the fuel budget). |
| apply_to_alpha | bool | false | bool | Smears the alpha channel along with RGB (for text/shape layers and matted objects). |
| draw_color_fills | enum | "None" | None, Over Smeared Image, Only | None shows the smeared image; Over Smeared Image layers fills on top; Only renders the fills alone. |
| reduction_method | enum | "Posterization (K-Means)" | Posterization (K-Means), Posterization (Median), Match to Nearest Custom Color | Frame-average 1D luminance K-Means with cluster mean colours, frame-average Median luma-quantile swatches, or nearest custom palette swatch. |
| posterization_level | int | 8 | 1..16 | Number of distinct fill colours for K-Means/Median posterization (clean-room cap 1..16). |
| custom_color_set | gradient | [{"position":0,"color":"#1a1c2c"},{"position":0.142857,"color":"#5d275d"},{"position":0.285714,"color":"#b13e53"},{"position":0.428571,"color":"#ef7d57"},{"position":0.571429,"color":"#ffcd75"},{"position":0.714286,"color":"#a7f070"},{"position":0.857143,"color":"#38b764"},{"position":1,"color":"#41a6f6"}] |  | Palette for Match to Nearest Custom Color: up to 8 swatches sampled at positions k/7 (place swatches at k/7 for exact colours); a swatch is used only when it is the nearest match. |
| feathering | float | 2 | 0..50 (px) | Softens the edges of each colour fill: 5-tap cross average of the fill buffer at this radius. |
| opacity | float | 100 | 0..100 (%) | Overall opacity/solidity of the colour fills. |
| low_strength | float | 0 | 0..100 (%) | Minimum own-layer edge strength needed for a fill to appear. |
| high_strength | float | 100 | 0..100 (%) | Maximum own-layer edge strength allowed before a fill stops appearing. |
| freehand_path | path | [] |  | Normalized (0..1) polyline of the freehand stroke; brush coverage applies within brush_size/2 pixels of the path. |

## Extra inputs

- `edge_map` (role `map`, optional): external edge layer used when `take_edges_from_layer = "External Edge Layer"`. Supply it with `--effect-input edge_map=<path>`. Its luminance gradient (not its raw values) supplies contour flow direction and strength. Color Reduction and Limit Fills always keep using the own-layer edge strength.

## Presets

- **classic_smear**: Contour smearing only, no fills.
- **poster_fills**: K-Means frame-average fills layered over the smeared image.
- **median_print**: Median frame-average palette renders only the fills for a print-like graphic.
- **custom_palette_only**: Fills mapped to the custom palette and rendered alone.
- **edge_map_arrows**: Internal Edge Map view with cyan flow arrows.
- **external_edges_tiled**: Uses the external edge_map input with tiled wrap, smears and custom-colour fills.
- **limited_fills**: Fills only where own-layer edge strength lies between Low and High Strength, with soft feathering.
- **freehand_flow_override**: A freehand rectangular stroke forces flow toward 0 degrees inside the brush.
- **alpha_smear**: Smears alpha along with RGB and layers K-Means fills.

## Formulas (clean-room, deterministic)

Let `L(c) = 0.2126*r + 0.7152*g + 0.0722*b` (Rec. 709 luma) on premultiplied values unless noted. All pixels are normalized 0..1; angles are in radians internally.

- **Pass `cp_flow` (contour detection + modifications):** analysis scale `sc = 1 + 6 * (cleanliness/100)` pixels (1..7 px). Central differences at ±sc give gradient `(gx, gy) = 0.5*(L(x+sc,y) - L(x-sc,y), L(x,y+sc) - L(x,y-sc))` and edge magnitude `em = hypot(gx, gy)`. Larger Cleanliness widens the sampling distance, smoothing away fine detail and texture. If `take_edges_from_layer = "External Edge Layer"`, the same gradient is computed on the `edge_map` input with wrap = repeat for `Tile Map` and clamp for `Center Map`/`Stretch Map to Fit`; the external gradient replaces the own gradient when its magnitude exceeds 0.0001 (otherwise the own layer is used).
  - Contour flow direction is the tangent perpendicular to the gradient, `theta = atan2(gx, -gy)` (i.e. direction `(-gy, gx)/em`), zero when `em <= 1e-5`.
  - Map Modifications: `theta += radians(offset_flow_angles)`; if `quantize_flow_angles > 0.001`, `theta = round(theta / radians(q)) * radians(q)`. Edge strength adjustment: `gain = 2^(edge_strength_adjustment/50)` (clamped input ±100 -> 0.25x..4x); chosen strength `str = clamp(em_selected * gain, 0, 1)`, own-layer strength `own = clamp(em_own * gain, 0, 1)` (stored in buffer channel a for Limit Fills and Color Reduction).
  - Freehand edits: the minimum distance from the pixel to the polyline `freehand_path` (path points mapped to pixels via `(width-1, height-1)`) gives brush coverage `cov = (1 - smoothstep(0, brush_size/2, dist)) * brush_pressure/100`. With `Change Contour Flow`, `theta` blends toward `radians(freehand_angle)` by `cov` (shortest angular difference) and the direction becomes active; with `Remove Contour Flow`, `str *= (1 - cov)`; with `Delete Strokes` or an empty path, no edits apply.
  - Output buffer: r,g = tangent direction `(cos theta, sin theta) * gate`, gate = `smoothstep(0, 0.012, str)` (zero where there is no contour); b = `str + flag` (flag 4 = Change stroke, 2 = Remove stroke, 0 = none; decoded with floor); a = `own`.
- **Pass `cp_smear` (contour smearing):** one streamline trace with `it = clamp(round(smear_iterations), 1, 8)` iterations and step length `step = 0.75 + 4.25 * (stylization/100)` pixels. Starting at the pixel center, the forward and backward traces each advance one Euler step per iteration using the `cp_flow` direction at the current trace position (bilinearly sampled), sampling the source bilinearly (clamp). Sample weights are `w_i = (it + 1 - i)/(it + 1)` (centre weight 1; further samples fade). Each source tap is un-premultiplied to straight RGB. If `apply_to_alpha` is on, RGB and alpha are averaged with weights `w_i` and the smeared alpha is stored; if off, RGB taps are weighted by `w_i * alpha_tap` and alpha is the unsmeared centre alpha (keeps mattes crisp). Output straight RGB in r,g,b and alpha in a. Higher Stylization lengthens steps, higher Smear Iterations adds further forward/backward steps; together they produce bolder, more abstract smears.
- **Pass `cp_stats` (frame-average palettes, only when fills are active and method is K-Means or Median):** at pixel (0,0) an 8x8 grid of the smeared frame (64 bilinear samples at cell centres) is stored in buffers. **Posterization (K-Means):** 1D K-Means on the 64 sample luminances with K = `posterization_level`; centroids initialise evenly at `(k+0.5)/K` and run 4 Lloyd iterations (empty clusters keep their centroid). Each final cluster's palette colour is the mean straight RGB of the frame samples assigned to it (empty: gray of centroid). **Posterization (Median):** the 64 frame samples are insertion-sorted by luminance and split into K equal-count quantile bins; each bin's median sample (index `floor((k+0.5)*64/K)`) becomes a palette colour. Both palettes therefore come from frame-average sampling and can shift from frame to frame when frame colours change enough, matching the documented note.
- **Pass `cp_fill` (color reduction):** when `draw_color_fills != "None"`, each pixel's smeared straight RGB is mapped to the nearest palette colour (squared RGB distance): nearest of the K K-Means colours, nearest of the K Median colours, or for `Match to Nearest Custom Color` nearest of 8 colours sampled from the `custom_color_set` gradient at `t = k/7` (k = 0..7). A swatch that is never the nearest match anywhere is never used, which satisfies the documented "only if it is the closest match somewhere in the frame" rule. Output straight RGB in r,g,b.
- **Final `shader`:**
  - **Final Result:** smear straight RGB `S`, alpha `sa`. If fills are off: premultiplied output = `S*sa`, alpha `sa`. With fills on: fill colour `F` is read from `cp_fill`; if `feathering > 0.05` px it is the weighted 5-tap cross average (centre 0.4, four taps at ±feathering 0.15 each, bilinear) else the exact centre fill. Fill alpha `fa = clamp((opacity/100) * mask_low * mask_high * sa, 0, 1)` where `mask_low = 1` if `low_strength <= 0` else `smoothstep(low-0.04, low+0.04, own)` and `mask_high = 1` if `high_strength >= 100` else `1 - smoothstep(high-0.04, high+0.04, own)` (own = own-layer adjusted edge strength from `cp_flow.a`; Low/High in 0..100 map to strength 0..1). `Over Smeared Image`: `rgb = F*fa + S*sa*(1-fa)`, `a = fa + sa*(1-fa)`. `Only`: `rgb = F*fa`, `a = fa`. Output is premultiplied RGBA8.
  - **Edge Map:** black background with a faint cyan glow (`g = 0.10*strength, b = 0.12*strength`) plus one procedural arrow per 8x8 px grid cell, rotated to the flow direction `(ux,uy)` (unit flow vector, +x when no flow). Arrow shape = shaft (|across| < 0.55..1.05 for along -2.4..1.3) plus triangular head (along 1.0..3.3); arrow opacity = `clamp(strength*2, 0, 1) * shape`. Colour cyan (0, 0.85, 1); green (0.25, 1, 0.25) where a Change Contour Flow stroke applies (flag 4); red (1, 0.25, 0.2) where a Remove Contour Flow stroke applies (flag 2). Alpha = 1.

## Alpha, colour and defaults

- Output is RGBA8 premultiplied, same dimensions (`formats: ["rgba8"]`, `dimensions: "same"`). With `apply_to_alpha` off, alpha is preserved (not smeared); with it on, alpha follows the same streamline average as RGB. Fills are multiplied by the smeared alpha so mattes/shape layers stay bounded. The Edge Map view is opaque (alpha 1).
- Inputs are treated as premultiplied RGBA8 as required by the host ABI; internal computations un-premultiply to straight RGB where colours are averaged/quantized and re-premultiply at the output. Palette colours are compared in the plugin's normalized working space without an extra linearization transform, consistent with the suite.
- Defaults/ranges are clean-room choices (AE documents no defaults/ranges for Contour Paint): View = Final Result, Take Edges from Layer = Current Layer, Edge Layer Behavior = Stretch Map to Fit, Offset Flow Angles = 0 deg, Quantize Flow Angles = 0 deg, Edge Strength Adjustment = 0%, Freehand tool = Change Contour Flow, freehand_angle = 0 deg, Brush Size = 24 px, Brush Pressure = 100%, Stylization = 50%, Cleanliness = 30%, Smear Iterations = 2, Apply to Alpha = off, Draw Color Fills = None, Reduction Method = Posterization (K-Means), Posterization Level = 8, Custom Color Set = 8-swatch default gradient, Feathering = 2 px, Opacity = 100%, Low Strength = 0%, High Strength = 100%, freehand_path = empty.

## Caps, approximations and performance

- **Smear Iterations** is capped at 1..8 (9 taps per direction maximum, i.e. at most 17 source samples per pixel for the streamline trace) to stay inside the 200M fuel/frame budget; AE allows larger counts. Extra iterations are approximated by longer weighted streamlines.
- **Freehand Flow Adjustments** in AE are interactive brush tools with multiple animatable strokes; the headless plugin exposes one freehand polyline (`freehand_path`) with tool choice, brush size, pressure and flow angle parameters. `Delete Strokes` disables the path edit. Green/red Edge Map outlines are shown as tinted arrows inside the brush coverage.
- **Take Edges from Layer / Edge Layer Behavior:** the plugin ABI exposes no dimensions for extra image inputs, so `Center Map` and `Stretch Map to Fit` both sample the external `edge_map` at layer pixel coordinates with clamp wrap (exact for same-size maps); `Tile Map` uses repeat wrap. Because the external layer is sampled through its luminance gradient, supplying another layer's image or an edge map both work; if the external map is flat/empty the own layer is used.
- **Reduction Method:** AE's K-Means and Median use a frame-average sampling technique over the frame; the clean-room version samples a fixed 8x8 grid of the smeared frame (64 samples) and runs 1D luminance K-Means (4 Lloyd iterations) with cluster mean colours, or luma-sorted quantile-bin median colours. Frame-average context is real (palette changes when frame colours change), but spatial clustering in full RGB and exact frame-wide iteration counts are approximated. Posterization Level is capped at 1..16 (AE shows examples such as 9).
- **Custom Color Set** is a v3 gradient with 2..8 swatches; the 8 palette candidates are sampled at t = k/7, so placing swatches at positions k/7 matches swatch colours exactly (the default palette does). The default 8-swatch palette spans dark navy, purple, red, orange, yellow, green, teal-green and blue.
- **Cleanliness** is implemented as a wider gradient sampling scale (1..7 px) instead of a separate detail-removal filter; **Stylization** scales streamline step length (0.75..5 px) and thus smear reach.
- Fuel budget: 4 passes + final shader. Typical cost at defaults: 4 bilinear taps (flow) + 1 streamline centre + 4 trace steps (default Smear Iterations 2; up to 17 steps at 8) + 9 fill-buffer feather taps when fills are enabled; the palette statistics run only at pixel (0,0). Well within the 200M fuel/frame budget. Every preset and the default render are verified at 64x64.

## Inputs / outputs

- Inputs: implicit `source`; optional `edge_map` (role `map`, not required).
- Output: `rgba8`, same dimensions as the source. Every rendered frame is deterministic (no clock, no per-frame randomness).
