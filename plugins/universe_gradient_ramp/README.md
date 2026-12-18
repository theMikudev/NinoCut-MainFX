# Gradient Ramp

NinoCut MainFX effect `com.themikudev.mainfx.universe_gradient_ramp`, a clean-room remake of the Red Giant (Maxon) **Universe** generator **Gradient Ramp** (catalog `fx-rg-universe-gradient-ramp`; vendor docs: <https://help.maxon.net/rg/en-us/Content/html/Generators-gradient-ramp.html>). Not affiliated with or endorsed by Maxon / Red Giant. Implemented from the public help-page description only; no third-party code was used.

Universe documents Gradient Ramp as generating a two- or three-color RGB gradient with Linear or Radial shape, per-color alpha (Start Alpha / Middle Alpha / End Alpha), Smooth or Linear interpolation, Falloff, Radial Spread, Noise, a Blend Mode, and Preserve Alpha (on by default). The gradient is defined geometrically by Start Point and End Point; for Radial ramps the distance between them sets the radius. Keyframing the points produces wipes and moving glows, and Preserve Alpha keeps the effect inside the underlying layer's alpha (useful for gradient fills inside text or mattes).

## Behavior

- **Ramp coordinate `t` (0..1):** Start Point and End Point are normalized layer coordinates (0..1 = layer width/height) converted to pixels. **Linear:** `t = clamp(((p - Start) . (End - Start)) / |End - Start|^2, 0, 1)`, i.e. straight parallel bands perpendicular to the Start-to-End axis; pixels beyond either end clamp to the end colors. **Radial:** `r = clamp(|p - Start| / |End - Start|, 0, 1)` gives concentric circles around Start Point with outer radius = Start-to-End distance (corners may lie beyond radius 1 and clamp). Degenerate zero-length ramps fall back to `t = 0` (pure Start Color).
- **Radial Spread (0..1, default 0.5, Radial only):** the fraction of the radius used as the blending zone near the outer radius: `t = clamp((r - (1 - spread)) / spread, 0, 1)` for `spread > 0`, and `t = 0` for `spread = 0`. At 0.00 Start Color consumes the whole radial effect (documented); at 1.0 colors blend across the full center-to-edge radius. Default **0.5** is a clean-room choice.
- **Interpolation (Linear default / Smooth):** `u = t` for Linear; `u = t*t*(3 - 2*t)` (smoothstep) for Smooth. Linear spreads the blend linearly across the full ramp (wider blend), while Smooth concentrates the transition toward the middle with flatter ends, matching the documented "Linear spreads the gradient in a wider blend than Smooth".
- **Falloff (-100..100 percent, default 0):** shifts where the color transition boundary sits. With `f = falloff / 100` the boundary is `P = clamp(0.5 + 0.45*f, 0.05, 0.95)` and the normalized blend weight is `w = u < P ? 0.5*u/P : 0.5 + 0.5*(u - P)/(1 - P)`. At 0 this is the identity (boundary at the ramp center); positive Falloff moves the steepest blend toward the End Point (Start/Middle colors dominate more of the ramp), negative toward the Start Point.
- **Two Color (default):** `k = w`; RGB = mix(Start RGB, End RGB, k) per channel, alpha = mix(Start Alpha, End Alpha, k).
- **Three Color:** Middle Color / Middle Alpha sit at `w = 0.5`. For `w <= 0.5`, `k = 2w` and color/alpha mix from Start to Middle; for `w > 0.5`, `k = 2(w - 0.5)` and they mix from Middle to End. Middle Color is ignored in Two Color mode.
- **Per-color alpha:** Start/Middle/End Alpha (0..100 percent, all default 100) are interpolated with the same weight as the colors, giving a straight RGBA gradient. Many Universe outer-glow presets use roughly 9% End Alpha; the `radial_outer_glow` preset follows that convention.
- **Reverse Colors (bool, default off):** swaps Start Color and End Color (straight RGB). Start/End Alpha, Start Point and End Point stay bound to their endpoints. Universe exposes this as a momentary button; NinoCut models it as a toggle so presets and keyframes can carry it.
- **Noise (0..500, default 0):** deterministic, static per-pixel grain added equally to the three straight gradient channels before compositing: `d = (hash3(x*0.917 + 1.3, y*0.731 + 5.9, 7.0) - 0.5) * 0.2 * (noise/500)`, clamped 0..1. At 0 it is off; at 500 the amplitude is about +/-0.1 normalized units (`noise = 50` already adds roughly +/-2.5/255 dither to hide banding). It does not vary over time, so it never flickers.
- **Blend Mode & Preserve Alpha (default on):** let `Cs`, `ga` be the gradient straight color and alpha (0..1) and `src`, `ab` the premultiplied source and its alpha, with backdrop straight color `Cb = src / max(ab, 1e-5)`. Channel blend `B(Cb, Cs)` is Normal `Cs`; Add `min(1, Cb+Cs)`; Screen `Cb+Cs-Cb*Cs`; Multiply `Cb*Cs`; Overlay `Cb<0.5 ? 2*Cb*Cs : 1-2*(1-Cb)*(1-Cs)`; Darken `min(Cb, Cs)`; Lighten `max(Cb, Cs)`; Soft Light `(1-2*Cs)*Cb*Cb + 2*Cs*Cb`.
  - **Preserve Alpha on:** the gradient is confined to the underlying layer's alpha and output alpha stays equal to source alpha: `rgb = src*(1-ga) + ab*ga*B(Cb, Cs)`, `a = ab`. On opaque footage this is `mix(src, B(Cb, Cs), ga)`; on transparent pixels the result stays transparent; on semi-transparent layers the gradient scales with the layer's alpha.
  - **Preserve Alpha off:** the gradient is a full-frame layer composited over the source with Source-Over: `rgb = Cs*ga*(1-ab) + src*(1-ga) + ga*ab*B(Cb, Cs)`, `a = ga + ab*(1-ga)`. Transparent source areas are filled by the gradient, which is how the effect fills a comp.
- **Output:** RGBA8, same dimensions as the source, premultiplied, clamped 0..1. Single closed-form shader: no loops, passes, buffers or texture taps beyond the one source read, so fuel use is trivial and independent of parameter values.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| start_point | vec2 | [0.5,0] | normalized vec2 (0..1 = layer) | Position of the gradient's strongest, most solid part (Start Color) in normalized layer coordinates (0..1 = layer width/height). For Linear ramps it is the origin of the ramp axis; for Radial ramps it is the center. Keyframe Start Point and End Point together to pan a radial glow or animate a wipe. |
| start_color | color | "#ffffff" | color | Dominant color at the Start Point. |
| start_alpha | float | 100 | 0..100 (percent) | Opacity of the Start Color (0..100 percent). |
| middle_color | color | "#808080" | color | Middle color of a three-color ramp; only used when Ramp Color is Three Color. |
| middle_alpha | float | 100 | 0..100 (percent) | Opacity of the Middle Color (0..100 percent); only used when Ramp Color is Three Color. |
| end_color | color | "#000000" | color | Far/edge color at the End Point. |
| end_alpha | float | 100 | 0..100 (percent) | Opacity of the End Color (0..100 percent). Many outer-glow presets use roughly 9 percent. |
| end_point | vec2 | [0.5,1] | normalized vec2 (0..1 = layer) | Position of the gradient's far/edge color (End Color) in normalized layer coordinates. For Linear ramps the gradient runs from Start Point to End Point and clamps to the end colors beyond either end; for Radial ramps the Start-to-End distance sets the outer radius. |
| reverse_colors | bool | false | bool | Swaps Start Color and End Color. Start, Middle and End Alpha remain bound to their endpoints. The official control is a momentary button; NinoCut models it as a toggle so it can be stored in presets. |
| ramp_color | enum | "Two Color" | Two Color, Three Color | Number of colors in the ramp. Three Color activates Middle Color and Middle Alpha. |
| ramp_shape | enum | "Linear" | Linear, Radial | Geometry of the gradient: Linear draws straight parallel bands along the Start-to-End axis; Radial draws concentric circles around the Start Point with radius = Start-to-End distance. |
| interpolation | enum | "Linear" | Smooth, Linear | Blending curve along the ramp. Linear blends linearly across the whole ramp (wider blend); Smooth applies a smoothstep S-curve so the blend is concentrated toward the middle with flatter ends. |
| falloff | float | 0 | -100..100 (percent) | Shifts where the color blend transitions occur. 0 is neutral (midpoint at the center of the ramp); positive values move the transition boundary toward the End Point (start/middle colors dominate more of the ramp) and negative values move it toward the Start Point. |
| radial_spread | float | 0.5 | 0..1 | Radius width for Radial ramps: the fraction of the radius over which colors blend toward End Color. 0 makes Start Color consume the whole radial effect; 1 gives a full center-to-edge ramp. Ignored for Linear ramps. |
| noise | float | 0 | 0..500 | Slight deterministic noise pattern added equally to the gradient RGB to give an organic look and mask gradient banding. 0 is off; 500 gives roughly +/-0.1 normalized amplitude. |
| blend_mode | enum | "Normal" | Normal, Add, Screen, Multiply, Overlay, Darken, Lighten, Soft Light | Blending mode used to composite the generated gradient over the underlying layer. Normal, Add, Screen, Multiply, Overlay, Darken, Lighten and Soft Light follow standard channel blend formulas (see README). The official help page does not list the available modes; this set is a clean-room choice. |
| preserve_alpha | bool | true | bool | When on (default), the gradient stays inside the underlying layer's alpha channel and the output alpha equals the source alpha. When off, the gradient acts as a full-frame layer composited over the source with Source-Over, so transparent source areas are filled by the gradient. |

## Presets

| Preset | Description | Key Values |
| --- | --- | --- |
| black_white_linear | Classic vertical white-to-black two-color linear ramp rendered alone. | start_point=[0.5,0], start_color="#ffffff", start_alpha=100, end_point=[0.5,1], end_color="#000000", end_alpha=100, ramp_color="Two Color", ramp_shape="Linear", interpolation="Linear", falloff=0, noise=0, blend_mode="Normal", preserve_alpha=true |
| warm_three_color | Three-color sunset ramp (pink, amber, deep purple) with smooth interpolation and light noise. | start_point=[0.5,0], end_point=[0.5,1], ramp_color="Three Color", start_color="#ff2e63", start_alpha=100, middle_color="#ffb86b", middle_alpha=100, end_color="#2b1055", end_alpha=100, ramp_shape="Linear", interpolation="Smooth", falloff=0, noise=50, blend_mode="Normal", preserve_alpha=true |
| radial_outer_glow | Radial outer glow: warm Start Color at 100% fading to orange at 9% End Alpha, screened over the source. | ramp_shape="Radial", ramp_color="Two Color", start_point=[0.5,0.5], end_point=[1,0.5], start_color="#ffe7a3", start_alpha=100, end_color="#ff6a00", end_alpha=9, radial_spread=0.85, interpolation="Linear", noise=80, blend_mode="Screen", preserve_alpha=true |
| radial_neon_burst | Three-color radial burst from cyan through violet to transparent magenta with noise. | ramp_shape="Radial", ramp_color="Three Color", start_point=[0.5,0.5], end_point=[1,0.5], start_color="#00f0ff", start_alpha=100, middle_color="#7b2ff7", middle_alpha=90, end_color="#ff2d95", end_alpha=0, radial_spread=0.8, interpolation="Smooth", falloff=15, noise=40, blend_mode="Normal", preserve_alpha=true |
| diagonal_screen_sweep | Diagonal white-to-transparent-blue sweep with Smooth interpolation and Screen blend. | start_point=[0.15,0], end_point=[0.85,1], ramp_shape="Linear", ramp_color="Two Color", start_color="#ffffff", start_alpha=85, end_color="#5aa9ff", end_alpha=0, interpolation="Smooth", falloff=20, noise=30, blend_mode="Screen", preserve_alpha=true |
| horizontal_wipe_panel | Horizontal deep-blue to cyan two-color panel with Falloff 30 and light noise. | start_point=[0,0.5], end_point=[1,0.5], ramp_shape="Linear", ramp_color="Two Color", start_color="#0b1e3d", start_alpha=100, end_color="#00d4ff", end_alpha=100, interpolation="Linear", falloff=30, noise=20, blend_mode="Normal", preserve_alpha=true |
| reversed_falloff_overlay | Reverse Colors swaps dark and paper tones; three-color diagonal overlay with Falloff 45. | reverse_colors=true, start_point=[0.2,0.1], end_point=[0.8,0.9], ramp_shape="Linear", ramp_color="Three Color", start_color="#101820", start_alpha=100, middle_color="#f2aa4c", middle_alpha=100, end_color="#f7f3e8", end_alpha=100, interpolation="Smooth", falloff=45, noise=60, blend_mode="Overlay", preserve_alpha=true |
| full_frame_fill_no_preserve | Radial warm-to-indigo backdrop with Preserve Alpha off so transparent source areas are filled. | preserve_alpha=false, ramp_shape="Radial", ramp_color="Two Color", start_point=[0.5,0.5], end_point=[1,0.5], start_color="#ffd6a5", end_alpha=100, end_color="#3d348b", radial_spread=0.6, interpolation="Linear", falloff=0, noise=25, blend_mode="Normal" |
| soft_radial_multiply | Tight Radial Spread 0.15 vignette (white to slate blue) multiplied over the source. | ramp_shape="Radial", ramp_color="Two Color", start_point=[0.5,0.5], end_point=[1,0.5], start_color="#ffffff", end_alpha=100, end_color="#305070", radial_spread=0.15, interpolation="Linear", falloff=0, noise=0, blend_mode="Multiply", preserve_alpha=true |

## Defaults, clean-room notes and approximations

The public help page documents the controls and their qualitative effects but publishes almost no numeric defaults, ranges, interpolation/falloff formulas, blend-mode list or internal algorithm. NinoCut therefore defines these clean-room choices, all documented above:

- Defaults: Start Point `[0.5, 0.0]`, End Point `[0.5, 1.0]`, Start Color `#ffffff`, Middle Color `#808080`, End Color `#000000`, Start/Middle/End Alpha `100`, Ramp Color `Two Color`, Ramp Shape `Linear`, Interpolation `Linear`, Falloff `0`, Radial Spread `0.5`, Noise `0`, Blend Mode `Normal`, Preserve Alpha `on`.
- Ranges chosen here: Falloff -100..100 percent, Radial Spread 0..1, Start/Middle/End Alpha 0..100 percent, Noise 0..500 (0 and 500 documented as minimum/maximum).
- Blend Mode options are not listed in the docs; the eight standard modes above are provided. Reverse Colors is implemented as a bool toggle rather than a momentary button.
- Smooth interpolation is modeled as a smoothstep S-curve and Falloff as a boundary-sliding weight remap; Radial Spread is modeled as the width of the outer blending zone (the only documented anchor being that 0.00 lets Start Color consume the whole effect). Noise is modeled as static hash grain with amplitude proportional to Noise/500.
- Source alpha stands in for the layer's alpha channel (NinoCut effects are source-based). Original plugin bit depth and color management are not documented; NinoCut outputs premultiplied RGBA8.

## Usage

```pwsh
ninocut render start project.json --output out.mp4 --frames 0:60 `
  --effect-plugin com.themikudev.mainfx.universe_gradient_ramp `
  --effect-preset radial_outer_glow --session-id <ID> --json
```

Animate the points for a moving glow or wipe (keys on the same offset keep a radial glow's radius constant):

```json
{"start_point":{"keyframes":[{"frame":0,"value":[0.3,0.5]},{"frame":60,"value":[0.7,0.5]}],"interpolation":"ease"},"end_point":{"keyframes":[{"frame":0,"value":[0.8,0.5]},{"frame":60,"value":[1.2,0.5]}],"interpolation":"ease"}}
```