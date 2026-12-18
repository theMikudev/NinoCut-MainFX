# CC Light Sweep

NinoCut MainFX effect `com.themikudev.mainfx.cc_light_sweep`, ported from After Effects 27.0.1 Stylize/Cycore -> CC Light Sweep (catalog `fx-native-cc-light-sweep`).

The CycoreFX HD manual (1.8.9) documents CC Light Sweep as creating a streak of light across the layer, like light reflected off a highly anisotropic surface, with Center, Direction, Shape (Linear, Smooth, Sharp), Width, Sweep Intensity, Edge Intensity, Edge Thickness, Light Color and Light Reception (Add, Composite, Cutout). Opaque alpha areas can be embossed where the light reaches their edges. Adobe's effect list marks multi-frame rendering and 8/16/32-bit support, while the manual's feature table omits 32-bpc; the Cycore manual publishes no numeric defaults or formulas.

## Behavior

- **Center & Direction:** `center` is normalized layer coordinates converted to `C = center * (width, height)`. `direction` is an angle in degrees; with `rad = radians(direction)` the beam axis unit vector is `d = (cos(rad), sin(rad))` in screen space (x right, y down), so 0 degrees is a horizontal streak and 90 degrees a vertical streak. For pixel offset `p = (x - Cx, y - Cy)`, the perpendicular distance to the beam axis is `dperp = |px*d.y - py*d.x|`.
- **Shape & Width:** `halfw = max(width, 0) / 2`; the normalized distance across the beam is `t = clamp(dperp / halfw, 0, 1)` (profile is 0 when width is 0). Falloff profiles:
  - `Linear`: `profile = 1 - t` (triangular).
  - `Smooth`: `profile = 0.5 + 0.5*cos(pi * t)` (cosine bell, zero slope at center and edge).
  - `Sharp`: `profile = (1 - t)^4` (crisp bright core with fast quartic roll-off).
- **Sweep Intensity, Light Color & Emboss:** `si = sweep_intensity / 100` (0..500%), `ei = edge_intensity / 100` (0..500%). Directional emboss gradient: `grad = input_a(source, x + d.x*off, y + d.y*off) - input_a(source, x - d.x*off, y - d.y*off)` with bilinear filtering and `off = max(edge_thickness, 1) / 2` pixels; it is the change of source alpha along Direction (positive where opacity rises in the beam direction). Light level is `ll = max(si * profile + ei * grad * profile, 0)`: embossing only appears where the beam light reaches (inside the profile) and only where the source has non-zero alpha gradients (fully opaque flat layers produce `grad = 0`). Light alpha is `la = clamp(ll * light_color.a, 0, 1)` and premultiplied light color is `lp = light_color.rgb * la` (saturating at the chosen Light Color). Setting Edge Intensity to 0 disables embossing.
- **Light Reception (compositing):** With source premultiplied RGB `src` and alpha `sa`:
  - `Add`: light is added to the source. `ao = clamp(sa + la*(1 - sa), 0, 1)`; `rgb = clamp(src + lp, 0, ao)`. On an opaque layer the light brightens pixels without changing alpha; on transparency the beam appears as premultiplied light.
  - `Composite`: the light is alpha-composited (Normal) over the source: `ao = la + sa*(1 - la)`; `rgb = clamp(lp + src*(1 - la), 0, ao)`.
  - `Cutout`: the beam acts as a cutout matte that removes the source where light shines: `keep = 1 - la`; `rgb = src * keep`, `a = sa * keep`.
- **Output:** RGBA8, same dimensions as the source, premultiplied, clamped 0..1. Single closed-form shader, no loops.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| center | vec2 | [0.5,0.5] | normalized vec2 (0..1 = layer) | Center point of the light beam in normalized layer coordinates (0..1 = layer width/height); also the anchor for Direction. |
| direction | float | 0 | 0..360 (degrees) | Orientation of the light streak around Center in screen-space degrees (0 = horizontal streak, 90 = vertical streak). Also the angle along which source-alpha edges are embossed. |
| shape | enum | "Linear" | Linear, Smooth, Sharp | How the light beam fades toward its edges: Linear triangular falloff, Smooth cosine falloff, Sharp quartic falloff. |
| width | float | 80 | 0..2048 (px) | Full width of the light beam perpendicular to Direction; half-width is width/2, where the profile reaches zero. |
| sweep_intensity | float | 100 | 0..500 (percent) | Strength of the light beam; higher values produce brighter results (extended range up to 500%). |
| edge_intensity | float | 25 | 0..500 (percent) | Amount of embossing added at opaque source-alpha edges struck by the light; 0 disables embossing. |
| edge_thickness | float | 2 | 0..256 (px) | Distance along Direction over which the alpha-edge gradient is sampled (+/- max(Edge Thickness, 1) * 0.5 px); higher values give broader, smoother embossed edges. |
| light_color | color | "#ffffff" | color | Color of the light beam (straight RGBA). |
| light_reception | enum | "Add" | Add, Composite, Cutout | How the light combines with the source layer. Add adds light onto the source; Composite alpha-composites the light over the source; Cutout uses the light as a matte that cuts the source out along the beam. |

## Presets

| Preset | Description | Key Values |
| --- | --- | --- |
| white_add_sweep | Soft white horizontal sweep added over the source (effect defaults with 20 px width). | center=[0.5,0.5], direction=0, shape="Smooth", width=20, sweep_intensity=100, edge_intensity=25, edge_thickness=2, light_color="#ffffff", light_reception="Add" |
| diagonal_cyan_sharp | Crisp 45-degree cyan streak added over the source. | center=[0.5,0.5], direction=45, shape="Sharp", width=24, sweep_intensity=130, edge_intensity=40, edge_thickness=3, light_color="#66e0ff", light_reception="Add" |
| golden_scan_composite | Vertical warm golden scan composited normally over the source. | center=[0.5,0.5], direction=90, shape="Linear", width=18, sweep_intensity=90, edge_intensity=20, edge_thickness=2, light_color="#ffd27a", light_reception="Composite" |
| linear_magenta | Diagonal magenta triangular sweep added over the source. | center=[0.5,0.5], direction=135, shape="Linear", width=22, sweep_intensity=110, edge_intensity=0, edge_thickness=2, light_color="#ff66cc", light_reception="Add" |
| embossed_edges | Wide smooth white sweep with strong edge embossing at 30 degrees. | center=[0.5,0.5], direction=30, shape="Smooth", width=28, sweep_intensity=80, edge_intensity=120, edge_thickness=4, light_color="#ffffff", light_reception="Add" |
| cutout_shimmer | Sharp horizontal white beam cutting the source out along its path. | center=[0.5,0.5], direction=0, shape="Sharp", width=14, sweep_intensity=150, edge_intensity=0, edge_thickness=2, light_color="#ffffff", light_reception="Cutout" |

## Defaults and fidelity notes

Cycore/Adobe publish no numeric defaults, ranges, falloff formulas, emboss math, or exact Light Reception compositing for CC Light Sweep. NinoCut defines: Center `[0.5, 0.5]`, Direction `0 degrees` (0..360), Shape `Linear` (Linear, Smooth, Sharp), Width `80 px` (0..2048; preset widths are tuned for small test layers), Sweep Intensity `100` (0..500), Edge Intensity `25` (0..500), Edge Thickness `2 px` (0..256), Light Color `#ffffff`, Light Reception `Add` (Add, Composite, Cutout). Direction is measured clockwise from the +X screen axis (y down). Emboss is modeled as a directional derivative of source alpha along Direction sampled over `max(Edge Thickness, 1)` pixels, so embossing is only visible on layers whose alpha varies; flat opaque footage only shows the light streak. Cutout is implemented as subtracting the beam as an alpha matte from the source. NinoCut outputs RGBA8.

## Usage

```pwsh
ninocut render start project.json --output out.mp4 --frames 0:60 `
  --effect-plugin com.themikudev.mainfx.cc_light_sweep `
  --effect-preset diagonal_cyan_sharp --session-id <ID> --json
```

Sweep a vertical beam left-to-right by animating Center horizontally with direction 90:

```json
{"center":{"keyframes":[{"frame":0,"value":[0.0,0.5]},{"frame":30,"value":[1.0,0.5]}],"interpolation":"linear"},"direction":90,"shape":"Smooth","width":24}
```