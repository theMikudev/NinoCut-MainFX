# Shape Wipe (Universe)

NinoCut MainFX effect `com.themikudev.mainfx.universe_shape_wipe`, a clean-room remake of the Maxon / Red Giant **Universe** transition **Shape Wipe** (catalog `fx-rg-universe-shape-wipe`; vendor help page: <https://help.maxon.net/rg/en-us/Content/html/Transitions_shape-wipe.html>). Not affiliated with or endorsed by Maxon / Red Giant. Implemented only from the public help-page description in `research/parts/redgiant_u08.md`; no third-party code was used. **source** is the outgoing clip A; the required image input **`to`** is the incoming clip B.

## Behavior

- **Mix (0..100%, default 0)** drives both the transition and the shape size. `Mix <= 0` is an exact source passthrough (early-out); `Mix >= 100` is an exact `to` passthrough (early-out). In between, the shape grows from nothing toward full-frame coverage and its interior shows `to` while the exterior shows the source, blended with a premultiplied mix.
- **Shape geometry** (evaluated in a frame rotated around Position by `Start Angle + Rotation Speed * Mix`, with signed inside distance `sd` in pixels, positive inside):
  - **Circle:** `sd = r - dist` where `r = Mix * maxCornerDistance` from Position.
  - **Square / Rectangle:** rounded-box signed distance with half extents `(hw, hh)` scaled by `Mix * maxCornerChebyshev`; Rectangle Width is the clean-room width-to-height ratio (percent of height, 100 = square, default 200 = 2:1). **Rectangle Rounding** 0..100% sets corner radius `r = rounding/100 * min(hw, hh)`; growth is conservatively enlarged by up to 1.45x when rounding is on so rounded shapes still reach the frame corners near Mix 100.
  - **Star:** radial star polygon with `star_points` outer points, inner-to-outer radius ratio **Star Inset** (0.4..1.0), and boundary radius `R * inset * sin(pi/n) / (inset * sin(pi/n - t) + sin(t))` on each folded sector; `sd = Rmax * Mix * boundary(theta) - dist`. Inset 0.5 gives a classic five-pointed star; 1.0 degenerates to a regular polygon.
- **Reverse (default off):** evaluates the shape with growth `(1 - Mix)` and inverts the inside mask: at Mix 0 the shape covers the frame and shows source A; as Mix advances the shape (still holding A) shrinks away to reveal `to` outside it.
- **Edge Softness (0..500 px, default 0):** smoothstep across the contour from `-softness/2` to `+softness/2`; the effective width is floored at 1 px so the contour is always anti-aliased.
- **Stroke (Enable Stroke, default off):** the inner stroke is centered on the contour (`|sd| <= inner_stroke_width/2`) and the outer stroke is a ring outside it (`innerWidth/2 < |sd| <= innerWidth/2 + outer_stroke_width`). Both share the same contour center; increasing Inner Stroke Width therefore pushes the outer stroke farther outward, as documented. The outer ring is drawn first, the inner stroke on top, both with 1-px anti-aliasing. **Stroke Blend Mode** offers Normal, Add, Screen, Multiply, Overlay, Darken, Lighten and Soft Light blended in straight color against the footage and recombined with alpha.
- **Stroke Glow (default off):** exponential falloff outward from the stroke footprint, `exp(-max(|sd| - innerHalf, 0) / GlowRadius) * GlowIntensity / 6`, clamped 0..1 with deterministic hash dither from **Glow Noise**. Glow color follows the inner stroke inside the inner band and the outer stroke outside it (outer color only when outer width > 0). Documented defaults: Glow Intensity 2, Glow Radius 4 px.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| mix | float | 0 | 0..100 % | Transition | Progress and shape size; keyframe 0..100. |
| shape | enum | Circle | Star, Circle, Square, Rectangle | Shape | Wipe shape. |
| rectangle_width | float | 200 | 10..1000 % of height | Shape Options | Rectangle width/height ratio (100 = square). |
| rectangle_rounding | float | 0 | 0..100 % | Shape Options | Corner rounding for Square/Rectangle. |
| star_inset | float | 0.5 | 0.4..1.0 | Shape Options | Star inner/outer radius ratio. |
| star_points | int | 5 | 3..24 | Shape Options | Star point count. |
| position | vec2 | [0.5, 0.5] | normalized | Transform | Shape center. |
| start_angle | float | 0 | -360..360 degrees | Transform | Starting shape orientation. |
| rotation_speed | float | 0 | -720..720 degrees | Transform | Rotation accumulated over Mix 0..100. |
| reverse | bool | false | bool | Transition | Swap inside/outside and shrink the shape. |
| edge_softness | float | 0 | 0..500 px | Transition | Contour feathering. |
| enable_stroke | bool | false | bool | Stroke | Enable the two-part contour stroke. |
| inner_stroke_color | color | #ffffff | color | Stroke | Inner stroke color. |
| outer_stroke_color | color | #3b82f6 | color | Stroke | Outer stroke color. |
| inner_stroke_width | float | 6 | 0..500 px | Stroke | Inner stroke width (centered on contour). |
| outer_stroke_width | float | 12 | 0..500 px | Stroke | Outer ring width outside the inner stroke. |
| stroke_blend_mode | enum | Normal | Normal, Add, Screen, Multiply, Overlay, Darken, Lighten, Soft Light | Stroke | Stroke blend mode. |
| stroke_glow | bool | false | bool | Stroke Glow | Enable inner/outer stroke glow. |
| glow_intensity | float | 2 | 0..20 | Stroke Glow | Glow brightness. |
| glow_radius | float | 4 | 0..200 px | Stroke Glow | Glow taper distance. |
| glow_noise | float | 0 | 0..100 % | Stroke Glow | Deterministic glow fuzziness. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Incoming clip B revealed inside the shape (`--effect-input to=<image>`). |

## Presets

| Preset | Description | Key values |
| --- | --- | --- |
| circle_center | Clean circular iris from the frame center. | mix=50, shape="Circle", edge_softness=0 |
| soft_circle_glow | Soft circle, white/cyan stroke, Screen blend, noisy glow. | mix=45, shape="Circle", edge_softness=30, enable_stroke=true, stroke_blend_mode="Screen", glow_intensity=4, glow_radius=16, glow_noise=10 |
| star_spin | Rotating five-pointed star with warm stroke and glow. | mix=55, shape="Star", rotation_speed=180, star_inset=0.45, enable_stroke=true, stroke_glow=true |
| rounded_square_reverse | Reverse shrinking rounded square with white/blue stroke. | mix=50, shape="Square", rectangle_rounding=60, reverse=true, enable_stroke=true |
| wide_rectangle_slide | Wide 3:1 rounded rectangle off-center. | mix=40, shape="Rectangle", rectangle_width=300, rectangle_rounding=15, position=[0.35,0.5], edge_softness=8 |
| full | Fully on the incoming image. | mix=100 |

## Defaults, clean-room approximations and fuel

The vendor help page documents the control names and qualitative behavior but publishes almost no defaults, ranges, units or internal formulas. Clean-room choices made here:

- Defaults: Mix 0, Shape Circle, Rectangle Width 200% of height, Rectangle Rounding 0, Star Inset 0.5, Star Points 5, Position [0.5, 0.5], Start Angle 0, Rotation Speed 0, Reverse off, Edge Softness 0 px, stroke off (white inner / blue outer, widths 6 and 12 px, Normal blend), glow off with the documented defaults Glow Intensity 2 and Glow Radius 4 px, Glow Noise 0.
- Ranges: Star Inset 0.4..1.0 (documented), Rectangle Rounding 0..100% (documented maximum 100), Rectangle Width 10..1000, Star Points 3..24, Edge Softness 0..500 px, stroke widths 0..500 px, Rotation Speed -720..720 degrees over the full Mix range, glow intensity 0..20, glow radius 0..200 px.
- Because only Rectangle Width (no Rectangle Height) is documented, Rectangle Width is modeled as the rectangle's width-to-height percentage (100 = square) and the shape is always normalized to cover the frame at Mix 100; the parameter therefore controls the visible aspect of the growing rectangle mid-transition. Rounded shapes use a conservative growth radius so heavy rounding still covers the frame corners before completion.
- The Star boundary is a polar radial threshold and the box shapes use exact rounded-box distance fields; the contour softness is a smoothstep across the signed distance. Growth uses an exact corner-radius normalization for Circle/Square/Rectangle/Star.
- Stroke is modeled with the inner band centered on the contour and the outer band as a ring starting at the inner band's outer edge, matching the documented "share a center / inner pushes outer outward" description. Blend Mode options not listed by the vendor are clean-room standard modes (Screen and Normal are documented examples).
- Glow is an exponential falloff with deterministic hash dither; the vendor glow equation is unpublished. **Fuel:** single closed-form shader, no loops, passes, buffers or extra inputs beyond `to`. 1 bilinear tap of `to` per pixel in the transition region and 1 nearest tap at the Mix 100 early-out; Mix 0 reads nothing extra. Cost is constant and independent of parameter values.

## Usage

```pwsh
ninocut render start project.json --output out.mp4 --frames 0:60 `
  --effect-plugin com.themikudev.mainfx.universe_shape_wipe `
  --effect-input to=./shot_b.png --effect-preset star_spin `
  --effect-params '{"mix":{"keyframes":[{"frame":0,"value":0},{"frame":59,"value":100}],"interpolation":"linear"}}' `
  --session-id <ID> --json
```
