# Ellipse

NinoCut MainFX effect `com.themikudev.mainfx.ellipse`, ported from After Effects 27.0.1 Generate -> Ellipse (catalog `fx-native-ellipse`).

After Effects documents only that the Ellipse effect "draws an ellipse" and supports 8/16/32-bpc color; no individual controls, defaults, or internal math are published. The NinoCut plugin keeps the user-facing control set `center`, `size`, `softness`, `inside_outside`, `thickness`, `inside_color`, `outside_color`, `stroke_color` and `blending_mode`, and documents its formulas below.

## Behavior

- **Center & Size:** `center` is normalized layer coordinates, converted to `(center.x * width, center.y * height)`. `size` holds the ellipse radii as fractions of the layer dimensions: `rx = max(size.x * width, 1e-4)`, `ry = max(size.y * height, 1e-4)`. Default `[0.4, 0.4]` gives an ellipse 80% of the layer width and height.
- **Signed distance:** With `dx = x - cx`, `dy = y - cy`, `f = (dx/rx)^2 + (dy/ry)^2` (0 at center, 1 on the ellipse boundary), the first-order Euclidean signed distance in pixels is `sd = (f - 1) / (2 * sqrt((dx/rx^2)^2 + (dy/ry^2)^2))`; at the exact center (zero gradient) `sd = -min(rx, ry)`. Negative values are inside the ellipse, positive outside. The first-order form is exact near the boundary and a well-behaved approximation far from it.
- **Softness & edge coverage:** For an edge at signed distance `e`, coverage of the region `sd < e` is `cov(sd, e, soft) = clamp((e - sd) / soft + 0.5, 0, 1)` when `soft > 1e-4` (a linear ramp of width `soft` pixels centered on the edge), and `clamp(e - sd + 0.5, 0, 1)` when `soft = 0` (crisp 1 px anti-aliased box). The inside coverage is `inner = cov(sd, 0, soft)`; outside coverage is `1 - inner`.
- **Thickness & Inside/Outside:** When `thickness > 0`, an outline band of signed-distance interval `[lo, hi]` is carved along the boundary: `Both` uses `[-thickness/2, +thickness/2]`, `Inside` uses `[-thickness, 0]`, `Outside` uses `[0, +thickness]`. Band coverage is `band = clamp(cov(sd, hi, soft) - cov(sd, lo, soft), 0, 1)`. Region coverages are `c_stroke = band`, `c_inside = inner * (1 - band)`, `c_outside = (1 - inner) * (1 - band)`; they always sum to 1.
- **Colors:** Each color is straight RGBA (8-digit hex or color default; `#00000000` is fully transparent). Region contributions are premultiplied by the color's own alpha: generated layer `rgb_pm = c_inside * rgb_in * a_in + c_outside * rgb_out * a_out + c_stroke * rgb_stroke * a_stroke`, `alpha = c_inside * a_in + c_outside * a_out + c_stroke * a_stroke`. The generated straight color is recovered as `rgb_pm / max(alpha, 1e-5)`. With the default transparent Outside and Stroke colors and `thickness = 0`, the effect is a soft white ellipse matte on transparency.
- **Blending Mode:**
  - `None`: output is only the generated shape/background layer (premultiplied).
  - `Normal`, `Add`, `Screen`, `Multiply`, `Overlay`, `Darken`, `Lighten`: the generated layer (top, straight color `Cs`, alpha `as`) is composited over the original premultiplied source (backdrop straight color `Cb`, alpha `ab`) per channel: `co = as*Cs*(1-ab) + src_premult*(1-as) + as*ab*B(Cb, Cs)`, `ao = as + ab*(1-as)`, with Normal `Cs`; Add `min(1, Cb+Cs)`; Screen `Cb+Cs-Cb*Cs`; Multiply `Cb*Cs`; Overlay `Cb<0.5 ? 2*Cb*Cs : 1-2*(1-Cb)*(1-Cs)`; Darken `min(Cb,Cs)`; Lighten `max(Cb,Cs)`.
- **Output:** RGBA8, same dimensions as the source, premultiplied, clamped 0..1. Single closed-form shader, no loops.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| center | vec2 | [0.5,0.5] | normalized vec2 (0..1 = layer) | Center of the ellipse in normalized layer coordinates (0..1 = layer width/height). |
| size | vec2 | [0.4,0.4] | normalized vec2 (0..1 = layer) | Horizontal and vertical ellipse radii as fractions of layer width/height; 0.5 means half the layer (an ellipse of [0.5, 0.5] touches all four edges). |
| softness | float | 4 | 0..256 (px) | Width in pixels of the linear ramp centered on every edge (ellipse boundary and thickness band edges); 0 gives crisp anti-aliased edges. |
| inside_outside | enum | "Both" | Both, Inside, Outside | Which side of the ellipse boundary the Thickness band occupies: Both centers the band on the boundary, Inside grows inward, Outside grows outward. |
| thickness | float | 0 | 0..512 (px) | Width of the outline band along the ellipse boundary, colored with Stroke Color. 0 disables the band. |
| inside_color | color | "#ffffff" | color | Fill color of the ellipse interior (straight RGBA; the color alpha component is honored). |
| outside_color | color | "#00000000" | color | Fill color of the exterior (straight RGBA; default is fully transparent). |
| stroke_color | color | "#00000000" | color | Color of the Thickness outline band along the ellipse boundary (straight RGBA). |
| blending_mode | enum | "None" | None, Normal, Add, Screen, Multiply, Overlay, Darken, Lighten | None renders only the generated result. Normal, Add, Screen, Multiply, Overlay, Darken and Lighten composite it over the original layer using Timeline-style blending. |

## Presets

| Preset | Description | Key Values |
| --- | --- | --- |
| white_ellipse_matte | White ellipse on transparent with a crisp 2 px softness (effect defaults). | center=[0.5,0.5], size=[0.4,0.4], softness=2, inside_outside="Both", thickness=0, inside_color="#ffffff", outside_color="#00000000", stroke_color="#00000000", blending_mode="None" |
| sunset_disc | Opaque orange-to-purple ellipse with a softly feathered edge. | center=[0.5,0.5], size=[0.42,0.42], softness=6, thickness=0, inside_color="#ffb347", outside_color="#2b1055", blending_mode="None" |
| neon_ring | Cyan outline ring centered on the ellipse boundary with transparent fills. | center=[0.5,0.5], size=[0.4,0.4], softness=3, inside_outside="Both", thickness=8, inside_color="#00000000", outside_color="#00000000", stroke_color="#00f0ff", blending_mode="None" |
| inner_halo_screen | Soft pink outer halo band grown inward, screened over the source. | size=[0.35,0.35], softness=12, inside_outside="Inside", thickness=10, inside_color="#00000000", outside_color="#00000000", stroke_color="#ff5fd2", blending_mode="Screen" |
| outer_outline_add | Thin golden outline grown outward and added to the source. | size=[0.38,0.38], softness=2, inside_outside="Outside", thickness=6, inside_color="#00000000", outside_color="#00000000", stroke_color="#ffe066", blending_mode="Add" |
| soft_spotlight_ellipse | Wide soft white ellipse screened over the source like a spotlight. | center=[0.5,0.5], size=[0.44,0.3], softness=18, thickness=0, inside_color="#ffffff", outside_color="#00000000", blending_mode="Screen" |

## Defaults and fidelity notes

After Effects publishes no numeric controls or defaults for its native Ellipse effect beyond "draws an ellipse". NinoCut defines: Center `[0.5, 0.5]`, Size `[0.4, 0.4]` (radii as fractions of layer width/height), Softness `4 px` (0..256), Inside/Outside `Both`, Thickness `0 px` (0..512), Inside Color `#ffffff`, Outside Color `#00000000`, Stroke Color `#00000000`, Blending Mode `None`. Softness is a linear ramp width applied per edge, so very large Softness values relative to the ellipse radii can make the inner/outer transitions overlap; region coverages always stay in 0..1 and sum to 1. Original effect supports 8/16/32-bpc; NinoCut outputs RGBA8.

## Usage

```pwsh
ninocut render start project.json --output out.mp4 --frames 0:60 `
  --effect-plugin com.themikudev.mainfx.ellipse `
  --effect-preset neon_ring --session-id <ID> --json
```

Animate Size or Center for growing ellipses, or Thickness/Softness with keyframes:

```json
{"size":{"keyframes":[{"frame":0,"value":[0.1,0.1]},{"frame":30,"value":[0.45,0.45]}],"interpolation":"ease"},"softness":8}
```