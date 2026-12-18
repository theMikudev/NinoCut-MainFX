# Circle

NinoCut MainFX effect `com.themikudev.mainfx.circle` (After Effects 27.0.1 Generate, catalog `fx-native-circle`).

Creates a customizable solid disk or ring. **Edge** `None` produces a solid disk; the other options create rings whose thickness and feather are governed by combinations of **Edge Radius**, **Radius**, **Thickness** and **Feather**. **Invert Circle** inverts the matte, and **Blending Mode** combines the shaped result with the original layer (`None` displays only the shape without the original layer).

## Shape source and Color

Adobe documents Center, Edge, Edge Radius, Radius, Thickness, Feather, Invert Circle and Blending Mode for the Circle effect and documents **no Color control**; the effect shapes the layer itself. NinoCut therefore omits a Color parameter and uses the source layer's own pixels as the shape content: the shape layer is the premultiplied source multiplied by the circle matte `m` (`rgb_shape = src_premult * m`, `alpha_shape = src_alpha * m`). With `blending_mode` = `None` the output is that shaped cutout on a transparent background (an iris/ring matte). Other modes composite the shaped source over the untouched original layer.

## Geometry

- `center` is a normalized vec2 (0..1 = layer width/height), converted to `center * (width, height)` in pixels. `d = hypot(x - cx, y - cy)` is the pixel distance from the center.
- **Disk coverage helper:** `D(d; R, F) = clamp((R + F/2 - d) / F, 0, 1)` for `F > 0` (linear ramp centered on radius `R`, width `F` pixels: 1 inside `R - F/2`, 0 outside `R + F/2`), and `D = clamp(R + 0.5 - d, 0, 1)` for `F = 0` (one-pixel anti-aliased edge; both forms agree at `F = 1`).
- **Edge Radius:** ring between `min(Radius, Edge Radius)` and `max(Radius, Edge Radius)`; ring thickness is `|Edge Radius - Radius|`, matching Adobe's statement that the difference between Edge Radius and Radius is the thickness of the ring.
- **Thickness:** ring from inner radius `Radius` to outer radius `Radius + Thickness` (thickness in pixels).
- **Thickness * Radius:** ring thickness = `Thickness * Radius`; inner radius `Radius`, outer radius `Radius + Thickness * Radius`.
- **Thickness & Feather * Radius:** ring thickness = `Thickness * Radius`, feather = `Feather * Radius`; inner radius `Radius`, outer radius `Radius + Thickness * Radius`.
- **Coverage:**
  - `Edge = None`: `m = D(d; Radius, Feather)`.
  - Any ring mode: `m = D(d; outer, F) - D(d; inner, F)`, where `F` is `Feather` in pixels except in `Thickness & Feather * Radius` where `F = Feather * Radius`. Inner and outer edges are each feathered independently; in the interior of a thick ring coverage reaches 1. Coverage is clamped to 0..1.
  - **Invert Circle:** `m = 1 - m` after clamping.
- Radii are clamped to 0..8192 px and Thickness/Feather to non-negative values. A zero-thickness ring (`Edge Radius == Radius`, or `Thickness = 0`) produces no coverage (a full fill if inverted).

## Blending

Let the original premultiplied source be `src_p` with alpha `ab`, straight source color `C = src_p / max(ab, 1e-5)`, and shaped source `Cs_p = src_p * m` with alpha `as = ab * m`.

- `None`: output is `src_p * m` with alpha `ab * m` (only the shaped cutout, premultiplied).
- `Normal`, `Add`, `Screen`, `Multiply`, `Overlay`, `Darken`, `Lighten`: shaped source (top, straight color `C`, alpha `as`) composited over the original (backdrop straight color `C`, alpha `ab`) per channel:
  `co = as*C*(1-ab) + src_p*(1-as) + as*ab*B(C, C)`, `ao = as + ab*(1-as)`.
  Blend functions `B(Cb, Cs)`: Normal `Cs`; Add `min(1, Cb+Cs)`; Screen `Cb+Cs-Cb*Cs`; Multiply `Cb*Cs`; Overlay `Cb<0.5 ? 2*Cb*Cs : 1-2*(1-Cb)*(1-Cs)`; Darken `min(Cb,Cs)`; Lighten `max(Cb,Cs)`.
  Because the shape uses the source's own colors, on a fully opaque source the shape region becomes `B(C, C)`: Normal leaves the image unchanged, Multiply yields `C*C` (darker), Screen yields `2C - C*C` (brighter), Add yields `min(1, 2C)`, Overlay boosts contrast, and Darken/Lighten are no-ops. On partially transparent sources the shaped layer also raises alpha toward 1 inside the matte under Normal.
- **Output:** RGBA8, same dimensions as the source, premultiplied alpha, clamped to 0..1.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| center | vec2 | [0.5,0.5] | normalized vec2 (0..1 = layer) | Center of the circle in normalized layer coordinates (0..1 = layer width/height). |
| edge | enum | "None" | None, Edge Radius, Thickness, Thickness * Radius, Thickness & Feather * Radius | None makes a solid disk. Edge Radius makes a ring between Radius and Edge Radius. Thickness makes a ring from Radius outward by Thickness px. Thickness * Radius sets ring thickness = Thickness * Radius. Thickness & Feather * Radius sets ring thickness = Thickness * Radius and feather = Feather * Radius. |
| edge_radius | float | 150 | 0..4096 (px) | Second edge radius used when Edge is Edge Radius; the ring thickness is /Edge Radius - Radius/. |
| radius | float | 100 | 0..4096 (px) | Circle radius in pixels. It is the outer radius for Edge None and the inner radius for ring modes; the * Radius edge modes scale Thickness and Feather by it. |
| thickness | float | 10 | 0..4096 (px or ratio) | Ring thickness: pixels when Edge is Thickness, or a ratio multiplied by Radius when Edge is Thickness * Radius or Thickness & Feather * Radius. |
| feather | float | 0 | 0..512 (px or ratio) | Feather thickness: pixels for Edge None, Edge Radius, Thickness and Thickness * Radius; a ratio multiplied by Radius when Edge is Thickness & Feather * Radius. The linear ramp is centered on each edge. |
| invert_circle | bool | false | bool | Inverts the circle matte: coverage m becomes 1 - m. |
| blending_mode | enum | "None" | None, Normal, Add, Screen, Multiply, Overlay, Darken, Lighten | None renders only the shaped cutout of the source. Normal, Add, Screen, Multiply, Overlay, Darken and Lighten composite the shaped source over the original layer. |

## Presets

| Preset | Description | Key Values |
| --- | --- | --- |
| solid_disk | Soft-edged disk cutout of the source (Circle defaults with Radius 180 and 6 px feather). | center=[0.5,0.5], edge="None", edge_radius=150, radius=180, thickness=10, feather=6, invert_circle=false, blending_mode="None" |
| iris_ring | Ring whose thickness and feather are fractions of Radius, rendered as a cutout matte. | center=[0.5,0.5], edge="Thickness & Feather * Radius", radius=200, thickness=0.12, feather=0.06, invert_circle=false, blending_mode="None" |
| self_multiply_ring | Thick ring that squares (darkens) the source inside the ring via Multiply. | center=[0.5,0.5], edge="Thickness * Radius", radius=220, thickness=0.25, feather=0, invert_circle=false, blending_mode="Multiply" |
| screen_disk | Soft disk that screens the source with itself, brightening inside the disk. | center=[0.5,0.5], edge="None", radius=250, feather=40, invert_circle=false, blending_mode="Screen" |
| inverted_edge_ring | Inverse matte: everything except a 40 px ring between Radius 220 and Edge Radius 260. | center=[0.5,0.5], edge="Edge Radius", edge_radius=260, radius=220, thickness=10, feather=4, invert_circle=true, blending_mode="None" |
| soft_vignette | Large feathered disk multiplied over the source for a soft self-blend vignette. | center=[0.5,0.5], edge="None", radius=420, feather=240, invert_circle=false, blending_mode="Multiply" |

## Defaults and fidelity notes

Adobe's Generate effects page documents the Circle controls and their geometric relationships but publishes no numeric defaults or ranges. NinoCut uses documented defaults: Center `[0.5, 0.5]`, Edge `None`, Edge Radius `150 px`, Radius `100 px`, Thickness `10` (px in `Thickness` mode, ratio in the `* Radius` modes), Feather `0` (px, or ratio in `Thickness & Feather * Radius`; a one-pixel anti-aliased edge ramp is used when feather is 0), Invert Circle off, Blending Mode `None`. Ring placement (extending outward from Radius), absolute difference for Edge Radius, centered linear feather ramps and the choice to omit Color and shape the source pixels are NinoCut semantics chosen because Adobe does not specify them. The original is 8-bpc only; NinoCut declares RGBA8 premultiplied output, and the effect is a single analytic shader with no loops.

## Usage

```pwsh
ninocut render start project.json --output out.mp4 --frames 0:60 `
  --effect-plugin com.themikudev.mainfx.circle `
  --effect-params '{"edge":"Thickness & Feather * Radius","radius":200,"thickness":0.12,"feather":0.06}' `
  --session-id <ID> --json
```

Animate Radius for an iris reveal (Blending Mode None):

```json
{"radius":{"keyframes":[{"frame":0,"value":0},{"frame":40,"value":700}],"interpolation":"ease"}}
```
