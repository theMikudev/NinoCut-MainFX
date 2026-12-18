# Beam

NinoCut MainFX effect `com.themikudev.mainfx.beam`, ported from After Effects 27.0.1 Generate -> Beam (catalog `fx-native-beam`).

After Effects documents Beam as simulating a moving beam such as a laser, with Length (percentage of Time), Time (travel percentage), 3D Perspective (based on start/end thickness when Time is animated), starting/ending points, start/end thickness, softness and Inside/Outside colors (the local source names only Length, Time and 3D Perspective explicitly). The NinoCut plugin implements the full control set as typed parameters and documents its formulas below.

## Behavior

- **Geometry:** Start and End are normalized layer coordinates converted to pixels `S = start * (width, height)`, `E = end * (width, height)`, with total path length `Ltot = max(|E - S|, 1e-4)` and unit direction `u = (E - S) / Ltot`.
- **Time & Length:** Let `h = clamp(time, 0, 100) / 100` be the travel head along S -> E and `env = 1 - |2h - 1|` the travel envelope (0 at Time 0% and 100%, 1 at Time 50%). The visible beam half-length as a fraction of the path is `half = 0.5 * (clamp(length, 0, 100) / 100) * env`, clipped to the path: `u0 = clamp(h - half, 0, 1)`, `u1 = clamp(h + half, 0, 1)`. With Length 100% the beam is at its maximum length when Time is 50% (spanning the entire start-to-end path); at Time 0% or 100% the span collapses to a round dot at Start or End with the local thickness. With Length 50% the beam reaches at most half the path. Animate Time 0 -> 100 with Length 100 to make the beam shoot out of Start, stretch to full length, and retract into End.
- **Visible segment & distance:** `uc = (u0 + u1)/2`, half-length in pixels `hl = 0.5 * (u1 - u0) * Ltot`, segment endpoints `A = S + u*(uc*Ltot - hl)`, `B = S + u*(uc*Ltot + hl)`. For each pixel the closest point on A..B is found with `t = clamp((P-A).(B-A) / max(|B-A|^2, 1e-8), 0, 1)` (0 for a zero-length segment), giving distance `dist = |P - closest|` and path parameter `u = u0 + t*(u1 - u0)`.
- **Tapered thickness (3D Perspective analog):** Local full thickness `th = mix(start_thickness, end_thickness, clamp(u, 0, 1))`, half-thickness `hth = th/2`. This linear taper along the travel stands in for AE's 3D Perspective, which uses start and end thickness when Time is animated.
- **Softness, Inside & Outside colors:** With `soft = softness`:
  - `soft > 0`: core coverage `cov_core = clamp(0.5 + (hth - dist)/soft, 0, 1)` (linear ramp of width `soft` centered on the core boundary); total coverage `cov_total = clamp((hth + soft - dist)/soft, 0, 1)` (fades from 1 at the core boundary to 0 at `hth + soft`); outer rim `cov_rim = max(cov_total - cov_core, 0)`.
  - `soft = 0`: `cov_core = cov_total = clamp(0.5 + hth - dist, 0, 1)` (crisp 1 px anti-aliased beam), `cov_rim = 0`.
  - Inside Color fills the core; Outside Color fills the soft rim around it. Each color is straight RGBA; premultiplied generated layer is `rgb_pm = cov_core * inside_rgb * inside_a + cov_rim * outside_rgb * outside_a`, `alpha = cov_core * inside_a + cov_rim * outside_a`.
- **Blending Mode:** `None` outputs the premultiplied beam only. `Normal`, `Add`, `Screen`, `Multiply`, `Overlay`, `Darken`, `Lighten` composite the beam (top, straight color `Cs` recovered as `rgb_pm / max(alpha, 1e-5)`, alpha `as`) over the original premultiplied source (backdrop straight color `Cb`, alpha `ab`): `co = as*Cs*(1-ab) + src_premult*(1-as) + as*ab*B(Cb, Cs)`, `ao = as + ab*(1-as)`; blend functions: Normal `Cs`; Add `min(1, Cb+Cs)`; Screen `Cb+Cs-Cb*Cs`; Multiply `Cb*Cs`; Overlay `Cb<0.5 ? 2*Cb*Cs : 1-2*(1-Cb)*(1-Cs)`; Darken `min(Cb,Cs)`; Lighten `max(Cb,Cs)`.
- **Output:** RGBA8, same dimensions as the source, premultiplied, clamped 0..1. Single closed-form shader, no loops.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| start | vec2 | [0.1,0.5] | normalized vec2 (0..1 = layer) | Start point of the beam travel in normalized layer coordinates (0..1 = layer width/height). |
| end | vec2 | [0.9,0.5] | normalized vec2 (0..1 = layer) | End point of the beam travel in normalized layer coordinates. |
| length | float | 100 | 0..100 (percent) | Visible beam length as a percentage of the Time-defined travel. 100% gives the longest beam, at its maximum when Time is 50%. |
| time | float | 50 | 0..100 (percent) | Position of the beam center along its travel from Starting Point (0%) to Ending Point (100%). |
| start_thickness | float | 16 | 0..512 (px) | Beam thickness at the start of the travel; linearly tapered toward Ending Thickness along the beam. |
| end_thickness | float | 16 | 0..512 (px) | Beam thickness at the end of the travel. |
| softness | float | 8 | 0..256 (px) | Width of the linear core-edge ramp and of the outward fade of Outside Color; 0 gives a crisp cutout. |
| inside_color | color | "#ffffff" | color | Core color of the beam (straight RGBA). |
| outside_color | color | "#33aaff" | color | Outer glow color surrounding the core, fading out over Softness pixels (straight RGBA). |
| blending_mode | enum | "None" | None, Normal, Add, Screen, Multiply, Overlay, Darken, Lighten | None renders only the generated result. Normal, Add, Screen, Multiply, Overlay, Darken and Lighten composite it over the original layer using Timeline-style blending. |

## Presets

| Preset | Description | Key Values |
| --- | --- | --- |
| white_laser | Horizontal white beam with a blue outer glow across the layer. | start=[0.1,0.5], end=[0.9,0.5], length=100, time=50, start_thickness=10, end_thickness=10, softness=6, inside_color="#ffffff", outside_color="#66d9ff", blending_mode="None" |
| crimson_screen | Diagonal red beam at 45% travel, screened over the source. | start=[0.1,0.2], end=[0.9,0.8], length=85, time=45, start_thickness=8, end_thickness=8, softness=10, inside_color="#fff2f2", outside_color="#ff2244", blending_mode="Screen" |
| golden_wand | Tapered golden beam growing from 4 px to 22 px, added to the source. | start=[0.2,0.8], end=[0.85,0.2], length=70, time=60, start_thickness=4, end_thickness=22, softness=12, inside_color="#fff7d6", outside_color="#ffb000", blending_mode="Add" |
| tractor_beam | Vertical wide-to-narrow violet beam screened over the source. | start=[0.5,0.05], end=[0.5,0.95], length=100, time=50, start_thickness=6, end_thickness=36, softness=18, inside_color="#eaffff", outside_color="#7b5cff", blending_mode="Screen" |
| thick_neon_glow | Thick soft teal-glowing white beam rendered alone. | start=[0.15,0.75], end=[0.85,0.25], length=100, time=50, start_thickness=18, end_thickness=18, softness=24, inside_color="#ffffff", outside_color="#00ffcc", blending_mode="None" |

## Defaults and fidelity notes

Adobe does not publish numeric defaults, ranges or falloff formulas for Beam. NinoCut defines: Start `[0.1, 0.5]`, End `[0.9, 0.5]`, Length `100` (0..100 percent), Time `50` (0..100 percent), Starting Thickness `16 px`, Ending Thickness `16 px` (0..512), Softness `8 px` (0..256), Inside Color `#ffffff`, Outside Color `#33aaff`, Blending Mode `None`. The documented Length/Time relationship ("Length 100% gives maximum visible beam length at Time 50%") is modeled with a symmetric envelope centered on the travel head, and 3D Perspective is modeled as a linear thickness taper from Starting Thickness to Ending Thickness. AE's recommended motion blur with a 360-degree shutter is a host-side render setting, not part of this effect. Output is RGBA8.

## Usage

```pwsh
ninocut render start project.json --output out.mp4 --frames 0:60 `
  --effect-plugin com.themikudev.mainfx.beam `
  --effect-preset white_laser --session-id <ID> --json
```

Shoot a beam from Start to End over 30 frames with keyframes on Time:

```json
{"time":{"keyframes":[{"frame":0,"value":0},{"frame":30,"value":100}],"interpolation":"linear"},"length":100}
```