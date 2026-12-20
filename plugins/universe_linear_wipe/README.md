# Linear Wipe (Universe)

NinoCut MainFX effect `com.themikudev.mainfx.universe_linear_wipe`, a clean-room remake of the Maxon / Red Giant **Universe** transition **Linear Wipe** (catalog `fx-rg-universe-linear-wipe`; vendor help page: <https://help.maxon.net/rg/en-us/Content/html/Transitions_linear-wipe.html>). Not affiliated with or endorsed by Maxon / Red Giant. Implemented only from the public help-page description in `research/parts/redgiant_u07.md`; no third-party code was used. **source** is the outgoing clip A; the required image input **`to`** is the incoming clip B (supply with `--effect-input to=shot2.png`).

## Behavior

- **Mix (0..100%, default 0):** animatable transition progress. `Mix <= 0` is an exact passthrough of the source (early-out); `Mix >= 100` is an exact passthrough of `to` (early-out). In between, the projection `p = x*cos(PathAngle) + y*sin(PathAngle)` is normalized between the minimum and maximum corner projections; region `coord <= Mix` reveals `to`. Output is the premultiplied mix of both inputs.
- **Path Angle (-360..360 deg, default 0):** 0 wipes left-to-right, 90 top-to-bottom, 270 bottom-to-top (documented Line Up preset value).
- **Mirror (default off):** replaces the across-frame coordinate with `|p - center| / (span/2)` so the reveal starts at the frame center and grows outward as two opposing wipes. **Reverse** flips the direction: without Mirror it runs right-to-left along the angle; with Mirror it starts at the edges and closes toward the center (documented behavior).
- **Edge Softness (0..100%, default 0):** feather half-width = `softness/100 * 0.5 * span` (in projection pixels) with a symmetric smoothstep centered on the transition line; at 0 the edge is a 1-pixel anti-aliased step. Documented preset examples use 0% and 34%.
- **Stroke (Enable Stroke, default off):** overlays a colored line at the boundary while `0 < Mix < 100`. Both bands are centered on the central transition line: **Outer Stroke Width** spans `|d| <= width/2` from the line and **Inner Stroke Width** spans `|d| <= width/2`; the inner stroke is drawn over the outer, so an outer stroke narrower than the inner is buried (matching the vendor note that the outer is measured from the central line, not the inner edge). Widths are total widths in pixels (0 disables that band) with 1-px anti-aliasing.
- **Stroke Blend Mode:** Normal, Add, Screen, Multiply, Overlay, Darken, Lighten, Soft Light blended against the current mixed footage in straight color and recombined with alpha.
- **Stroke Glow (default off):** fuzzy glow outward from the stroke coverage, `exp(-max(|d| - strokeHalf, 0) / GlowRadius) * GlowIntensity / 12`, clamped to 0..1; **Glow Noise** multiplies the glow by deterministic per-pixel hash dither `1 + noise/100 * 2*(rand-0.5)`. Glow color follows the inner stroke color inside the inner band and the outer stroke color outside it. Defaults follow the documented Phaser preset values: intensity 6, radius 6, noise 3 (the page also shows 18 for all three).

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| mix | float | 0 | 0..100 % | Transition | Transition progress; keyframe 0..100. |
| path_angle | float | 0 | -360..360 degrees | Transition | Wipe boundary direction. |
| edge_softness | float | 0 | 0..100 % | Transition | Feather width of the edge. |
| mirror | bool | false | bool | Transition | Mirrored opposing wipes. |
| reverse | bool | false | bool | Transition | Flip wipe direction. |
| enable_stroke | bool | false | bool | Stroke | Enable the two-part stroke. |
| inner_stroke_color | color | #ffffff | color | Stroke | Inner stroke color. |
| inner_stroke_width | float | 12 | 0..500 px | Stroke | Inner band total width. |
| outer_stroke_color | color | #3b82f6 | color | Stroke | Outer stroke color. |
| outer_stroke_width | float | 24 | 0..500 px | Stroke | Outer band total width. |
| stroke_blend_mode | enum | Normal | Normal, Add, Screen, Multiply, Overlay, Darken, Lighten, Soft Light | Stroke | Stroke blend mode. |
| stroke_glow | bool | false | bool | Stroke Glow | Enable fuzzy stroke glow. |
| glow_intensity | float | 6 | 0..30 | Stroke Glow | Glow brightness. |
| glow_radius | float | 6 | 0..200 px | Stroke Glow | Glow taper distance. |
| glow_noise | float | 3 | 0..100 | Stroke Glow | Deterministic glow dither. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Incoming clip B revealed by the wipe (`--effect-input to=<image>`). |

## Presets

| Preset | Description | Key values |
| --- | --- | --- |
| line_up | Vertical bottom-to-top wipe (Line Up style). | mix=50, path_angle=270, edge_softness=0 |
| soft_diagonal_close | Soft diagonal wipe. | mix=50, path_angle=225, edge_softness=34 |
| phaser_stroke_glow | Cyan screen-blended outer stroke, white inner line, bright noisy glow. | mix=50, enable_stroke=true, stroke_blend_mode="Screen", glow_intensity=18, glow_radius=18, glow_noise=18 |
| mirror_center_out | Mirrored wipe opening from the center outward. | mix=40, mirror=true, path_angle=0, edge_softness=12 |
| mirror_edges_in | Mirrored wipe closing from edges to center with warm glow. | mix=60, mirror=true, reverse=true, path_angle=90, stroke_glow=true |
| full | Fully on the incoming image. | mix=100 |

## Defaults, clean-room approximations and fuel

The vendor page states qualitative control behavior but leaves most defaults, ranges, the blend-mode list and the exact stroke/glow math undocumented. Clean-room choices made here:

- Default Mix 0, Path Angle 0, Edge Softness 0, Mirror/Reverse off, stroke off, glow defaults 6 / 6 px / 3 (the documented Phaser preset values).
- Ranges: Edge Softness 0..100% (documented examples 0% and 34%), stroke widths 0..500 px (documented examples 12 and 24), glow intensity 0..30, glow radius 0..200 px, glow noise 0..100. Stroke colors default to white inner and blue outer (the docs mention a blue outer example).
- The vendor exposes the stroke as a narrow rectangle with an inner area and an outer edge; here both are alpha-blended bands centered on the boundary with 1-px anti-aliasing, and the inner is composited on top. The vendor's standard blend-mode drop-down is modeled with the eight common modes above.
- Glow is modeled as an exponential falloff over distance from the stroke footprint with deterministic hash dither; the vendor's glow equation is unpublished. Glow is drawn beneath the stroke and only while a stroke or glow band is non-zero.
- **Fuel:** single closed-form shader, no loops, passes, buffers or additional texture taps. Sampling is 1 bilinear tap of `to` per pixel in the transition region and 1 nearest tap at the Mix 100 early-out; Mix 0 reads nothing extra. Fuel cost is constant and independent of parameter values.

## Usage

```pwsh
ninocut render start project.json --output out.mp4 --frames 0:60 `
  --effect-plugin com.themikudev.mainfx.universe_linear_wipe `
  --effect-input to=./shot_b.png --effect-preset phaser_stroke_glow `
  --effect-params '{"mix":{"keyframes":[{"frame":0,"value":0},{"frame":59,"value":100}],"interpolation":"linear"}}' `
  --session-id <ID> --json
```
