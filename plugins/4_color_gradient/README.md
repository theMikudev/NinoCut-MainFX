# 4-Color Gradient

NinoCut MainFX effect `com.themikudev.mainfx.4_color_gradient`, ported from After Effects 27.0.1 Generate -> 4-Color Gradient (catalog `fx-native-4-color-gradient`).

After Effects describes the 4-Color Gradient as four solid-color circles blended together, one per effect point, with **Blend** making transitions more gradual, **Jitter** adding noise that reduces banding, **Opacity** applied as a fraction of the layer's Opacity, and **Blending Mode** combining the gradient with the layer.

## Behavior

- **Positions & Colors:** Four typed points `point1_position` .. `point4_position` are normalized layer coordinates (0..1 = layer width/height), converted to pixel centers `pointN * (width, height)`. Each pixel computes its Euclidean distance `dN` in pixels to each point, so color circles stay round on non-square layers. Four matching colors `point1_color` .. `point4_color` are straight RGB (clamped 0..1).
- **Blend (0..100):** Closed-form inverse-distance (Shepard) interpolation. With `B = blend / 100` the exponent is `p = 3.0 - 2.0*B`. Weights are `wN = 1 / (dN^2 + 1e-4)^(p/2)` and gradient RGB is `sum(wN * colorN) / sum(wN)`. At Blend 0 the exponent is 3.0, giving distinct color regions around each point; higher Blend values flatten the weights toward 1/d (Blend 100, exponent 1.0) for very gradual transitions across the whole layer. The `1e-4` epsilon keeps weights finite when a pixel sits exactly on an effect point (it then takes that point's color).
- **Jitter (0..100):** Deterministic per-pixel dither `(hash3(x*0.917 + 1.3, y*0.731 + 5.9, frame*3.17 + 2.0) - 0.5) * (jitter/100) * 0.5` is added equally to R, G and B and clamped to 0..1. At Jitter 100 the amplitude is +/-0.25 normalized units; the noise is deterministic for a given pixel and frame and is intentionally small so it mainly breaks up quantization banding.
- **Opacity (0..100):** Gradient alpha is `ga = (opacity/100) * source_alpha`: the layer's opacity in NinoCut is its premultiplied source alpha, matching the documented "fraction of the layer's Opacity" behavior. If the source is fully transparent the gradient is transparent too.
- **Blending Mode:**
  - `None`: output is the premultiplied gradient only (`rgb = gradient * ga`, `a = ga`).
  - `Normal`, `Add`, `Screen`, `Multiply`, `Overlay`, `Darken`, `Lighten`: the gradient (top, straight color `Cs`, alpha `ga`) is composited over the original premultiplied source (backdrop straight color `Cb`, alpha `ab = source_alpha`) per channel: `co = ga*Cs*(1-ab) + src_premult*(1-ga) + ga*ab*B(Cb, Cs)`, `ao = ga + ab*(1-ga)`, with the standard blend functions `B`: Normal `Cs`; Add `min(1, Cb+Cs)`; Screen `Cb+Cs-Cb*Cs`; Multiply `Cb*Cs`; Overlay `Cb<0.5 ? 2*Cb*Cs : 1-2*(1-Cb)*(1-Cs)`; Darken `min(Cb,Cs)`; Lighten `max(Cb,Cs)`.
- **Output:** RGBA8, same dimensions as the source, premultiplied, clamped 0..1. Single closed-form shader with no loops or extra passes.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| point1_position | vec2 | [0,0] | normalized vec2 (0..1 = layer) | Position of effect point 1 in normalized layer coordinates (0..1 = layer width/height); its color circle is centered here. |
| point1_color | color | "#ff0000" | color | Color of effect point 1. |
| point2_position | vec2 | [1,0] | normalized vec2 (0..1 = layer) | Position of effect point 2 in normalized layer coordinates. |
| point2_color | color | "#ffff00" | color | Color of effect point 2. |
| point3_position | vec2 | [0,1] | normalized vec2 (0..1 = layer) | Position of effect point 3 in normalized layer coordinates. |
| point3_color | color | "#00ff00" | color | Color of effect point 3. |
| point4_position | vec2 | [1,1] | normalized vec2 (0..1 = layer) | Position of effect point 4 in normalized layer coordinates. |
| point4_color | color | "#0000ff" | color | Color of effect point 4. |
| blend | float | 50 | 0..100 (percent) | How gradual the transitions between the four colors are. Higher values lower the inverse-distance exponent from 3.0 (distinct color circles) to 1.0 (very gradual mixing). |
| jitter | float | 0 | 0..100 (percent) | Deterministic per-pixel dither noise that reduces banding. Amplitude stays small (max 0.25 of a normalized unit) so it only changes values near quantization boundaries. |
| opacity | float | 100 | 0..100 (percent) | Opacity of the gradient (0..100), applied as a fraction of the layer's opacity (source alpha). |
| blending_mode | enum | "None" | None, Normal, Add, Screen, Multiply, Overlay, Darken, Lighten | None renders only the generated result. Normal, Add, Screen, Multiply, Overlay, Darken and Lighten composite it over the original layer using Timeline-style blending. |

## Presets

| Preset | Description | Key Values |
| --- | --- | --- |
| classic_four_color | Corner points red, yellow, green, blue with Blend 50 rendered alone. | point1_position=[0,0], point1_color="#ff0000", point2_position=[1,0], point2_color="#ffff00", point3_position=[0,1], point3_color="#00ff00", point4_position=[1,1], point4_color="#0000ff", blend=50, jitter=0, opacity=100, blending_mode="None" |
| sunset_bloom | Warm magenta/amber/purple/cyan gradient with gradual transitions. | point1_position=[0.15,0.1], point1_color="#ff3366", point2_position=[0.85,0.15], point2_color="#ffcc33", point3_position=[0.2,0.9], point3_color="#7b2ff7", point4_position=[0.9,0.85], point4_color="#00d4ff", blend=70, jitter=0, opacity=100, blending_mode="None" |
| neon_quad_screen | Vivid cyan/magenta/yellow/green gradient screened over the source with light jitter. | point1_color="#00f0ff", point2_color="#ff00aa", point3_color="#ffff00", point4_color="#00ff66", blend=35, jitter=25, opacity=85, blending_mode="Screen" |
| soft_pastel_normal | Pastel gradient composited normally at 65% opacity with very gradual blending. | point1_color="#ffd6e7", point2_color="#fff3b0", point3_color="#b8f2e6", point4_color="#cdb4db", blend=85, opacity=65, blending_mode="Normal" |
| emerald_multiply | Deep emerald gradient multiplied over the source at 70% opacity. | point1_color="#0b3d2e", point2_color="#1b7f5f", point3_color="#052e2b", point4_color="#2fa37a", blend=45, opacity=70, blending_mode="Multiply" |

## Defaults and fidelity notes

Adobe's Generate Effects page documents the controls and their qualitative behavior but publishes no numeric defaults, ranges, or blending algorithm. NinoCut therefore defines: four corner points `[0,0]`, `[1,0]`, `[0,1]`, `[1,1]` with colors `#ff0000`, `#ffff00`, `#00ff00`, `#0000ff`; Blend `50` (0..100 percent); Jitter `0` (0..100 percent); Opacity `100` (0..100 percent); Blending Mode `None`. The documented "four solid-color circles blended together" behavior is modeled with Shepard inverse-distance weighting rather than an internal Adobe formula (which is undocumented). Layer Opacity is represented by source alpha. Original effect support is 8/16-bpc; NinoCut outputs RGBA8.

## Usage

```pwsh
ninocut render start project.json --output out.mp4 --frames 0:60 `
  --effect-plugin com.themikudev.mainfx.4_color_gradient `
  --effect-preset sunset_bloom --session-id <ID> --json
```

Override parameters or animate effect points with keyframes:

```json
{"point2_position":{"keyframes":[{"frame":0,"value":[1.0,0.0]},{"frame":30,"value":[0.6,0.4]}],"interpolation":"ease"},"blend":70,"jitter":20}
```