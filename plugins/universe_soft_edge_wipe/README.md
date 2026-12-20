# Soft Edge Wipe (Universe)

NinoCut MainFX effect `com.themikudev.mainfx.universe_soft_edge_wipe`, a clean-room remake of the Maxon / Red Giant **Universe** transition **Soft Edge Wipe** (catalog `fx-rg-universe-soft-edge-wipe`; vendor help page: <https://help.maxon.net/rg/en-us/Content/html/Transitions_soft-edge-wipe.html>). Not affiliated with or endorsed by Maxon / Red Giant. Implemented only from the public help-page description in `research/parts/redgiant_u08.md`; no third-party code was used. **source** is the outgoing clip A; the required image input **`to`** is the incoming clip B.

## Behavior

- **Mix (0..100%, default 0):** animatable progress. `Mix <= 0` is an exact source passthrough (early-out); `Mix >= 100` is an exact `to` passthrough (early-out). In between, the value is first eased by **Animation** and then used as the progress of the straight swipe boundary.
- **Animation:** Linear `t`; Ease In Quad `t^2`; Ease Out Quad `1-(1-t)^2`; Ease In Out Quad `t^2(3-2t)`; Ease In Out Cubic `t^3(t(6t-15)+10)` (documented default). The vendor calls this an interpolation style for pacing; the full tween list is unpublished, so these five common curves are clean-room choices.
- **Edge Start (8 positions, default Top Middle):** Edge/Middle starts enter perpendicular to their face and move inward: Top Middle `dir=(0,1)`, Bottom Middle `(0,-1)`, Middle Left `(1,0)`, Middle Right `(-1,0)`. Corner starts (Top Left, Top Right, Bottom Left, Bottom Right) enter along **Edge Angle**: `Diagonal` sets `dir=(±(width-1), ±(height-1))` (from the starting corner toward the opposite frame corner, so the boundary is the frame diagonal); `45 Degree` sets `dir=(±1, ±1)` (a fixed 45-degree boundary regardless of frame aspect). Edge Angle is ignored for edge starts.
- **Boundary:** the pixel projection `p = x*dx + y*dy` is normalized by the minimum and maximum corner projections to `t` in 0..1 (`t=0` at the starting side/corner, `t=1` opposite). Signed boundary distance in projection pixels is `edge = (easedMix - t) * span`. Region `t <= easedMix` reveals `to`; the result is the premultiplied mix of both inputs.
- **Edge Softness (0..100%, default 25):** feather half-width = `softness/100 * 0.5 * span` with a symmetric smoothstep centered on the boundary (`smoothstep(-hw, +hw, edge)`); at 0 the boundary is a 1-px anti-aliased step. Documented example values are 10 and 50 (the page calls 10 minimum and 50 maximum; NinoCut allows the wider 0..100% range).
- **Stroke Border (default off) / Border Width (default 30 px, 0..500) / Border Color (default #ffffff):** draws an opaque colored band of total width Border Width centered on the moving boundary with 1-px anti-aliasing, composited over the mixed footage. Border Width 0 disables the visible stroke even when Stroke Border is on, as documented.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| mix | float | 0 | 0..100 % | Transition | Transition progress; keyframe 0..100. |
| animation | enum | Ease In Out Cubic | Linear, Ease In Quad, Ease Out Quad, Ease In Out Quad, Ease In Out Cubic | Modify the Transition | Internal easing curve. |
| edge_start | enum | Top Middle | Top Left, Top Middle, Top Right, Middle Left, Middle Right, Bottom Left, Bottom Middle, Bottom Right | Modify the Transition | Side or corner the wipe enters from. |
| edge_angle | enum | Diagonal | Diagonal, 45 Degree | Modify the Transition | Corner entry direction. |
| edge_softness | float | 25 | 0..100 % | Modify the Transition | Feather width of the boundary. |
| stroke_border | bool | false | bool | Border | Enable colored border stroke. |
| border_width | float | 30 | 0..500 px | Border | Border thickness (0 disables). |
| border_color | color | #ffffff | color | Border | Border color. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Incoming clip B revealed by the wipe (`--effect-input to=<image>`). |

## Presets

| Preset | Description | Key values |
| --- | --- | --- |
| top_middle_soft | Soft top-down wipe with default Ease In Out Cubic pacing. | mix=50, edge_start="Top Middle", edge_softness=25 |
| top_left_diagonal_border | Diagonal top-left corner wipe with warm 30 px border. | mix=50, edge_start="Top Left", edge_angle="Diagonal", edge_softness=10, stroke_border=true, border_color="#ffe08a" |
| bottom_right_45_soft | Bottom-right 45-degree corner wipe with maximum softness. | mix=60, animation="Linear", edge_start="Bottom Right", edge_angle="45 Degree", edge_softness=50 |
| middle_left_border | Ease-Out left-to-right wipe with cyan 18 px border. | mix=35, animation="Ease Out Quad", edge_start="Middle Left", edge_softness=10, stroke_border=true, border_width=18, border_color="#00d4ff" |
| full | Fully on the incoming image. | mix=100 |

## Defaults, clean-room approximations and fuel

The vendor page documents the controls and qualitative behavior but leaves defaults, ranges, the tween list and the exact boundary math mostly unpublished. Clean-room choices made here:

- Defaults: Mix 0, Animation Ease In Out Cubic (documented default), Edge Start Top Middle, Edge Angle Diagonal, Edge Softness 25% (documented examples 10..50), Stroke Border off, Border Width 30 px (documented example 30), Border Color white.
- Ranges: Edge Softness 0..100%, Border Width 0..500 px. The vendor's "10 (minimum) and 50 (maximum)" appear as example values, so the range is widened to 0..100%.
- Edge Start lists the eight compass sides/corners (the page gives Top Left, Top Middle and Bottom Right as examples). Diagonal for a corner start is modeled as the frame diagonal toward the opposite corner; 45 Degree is a fixed 45-degree pixel-space angle. Edge Softness is a smoothstep feather scaled to the wipe span.
- Animation eases Mix itself and is not keyframable in the manifest; the five curves above stand in for the vendor's unpublished tween list. Border is a plain opaque over-composite centered on the boundary (the vendor documents no blend modes for this effect).
- **Fuel:** single closed-form shader, no loops, passes, buffers or extra inputs beyond `to`. 1 bilinear tap of `to` per pixel in the transition region and 1 nearest tap at the Mix 100 early-out; Mix 0 reads nothing extra. Constant fuel independent of parameter values.

## Usage

```pwsh
ninocut render start project.json --output out.mp4 --frames 0:60 `
  --effect-plugin com.themikudev.mainfx.universe_soft_edge_wipe `
  --effect-input to=./shot_b.png --effect-preset top_left_diagonal_border `
  --effect-params '{"mix":{"keyframes":[{"frame":0,"value":0},{"frame":59,"value":100}],"interpolation":"linear"}}' `
  --session-id <ID> --json
```
