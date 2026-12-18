# CC Spotlight

NinoCut MainFX effect `com.themikudev.mainfx.cc_spotlight` (After Effects 27.0.1 Perspective, Cycore CC Spotlight, catalog `fx-native-cc-spotlight`).

CC Spotlight creates the illusion of a spotlight shining down on the source layer: a virtual spotlight sits at **From** (normalized X/Y on the layer) at **Height** pixels above the layer, aims at **To** on the layer, and projects a light cone with **Cone Angle**, **Edge Softness**, **Color** and **Intensity**. The **Render** pop-up selects Light Only, Light Add, Light Add+, Light Shadow, Gel Only, Gel Add, Gel Add+ or Gel Shadow; the four Gel modes project the optional **Gel Layer** input (role map, `--effect-input gel=<image>`) like a slide projector. Output is `rgba8`, same dimensions, premultiplied RGBA.

## Input

- `gel` (role map, optional, `--effect-input gel=<image>`): the Gel Layer, sampled bilinearly at the cone's footprint coordinates and assumed to have the source layer dimensions. [0.5, 0.5] maps to the center of the image and Y increases downward. Only used by the four Gel render modes. When omitted, the DSL's absent-input zero values read as transparent black gel: Gel Only renders transparent, Gel Add/Add+ leave the status unchanged, and Gel Shadow equals Light Shadow.

## Formula (explicit NinoCut definition)

Adobe documents only the controls qualitatively (From/To positions, Height in Z space, Cone Angle as aperture, Edge Softness lower = sharper edges, Color, Intensity, the eight Render modes and that Gel Layer is only used by Gel modes); it documents no numeric defaults, ranges or lighting math. NinoCut uses this closed-form single-pass model (pixel centers at integer coordinates, y down, z toward the viewer; layer plane is z = 0):

**Spotlight geometry.**
- Pixel-space light position `F = (From.x * W, From.y * H, clamp(Height, 1, 1000)/100 * 0.5 * max(W, H))`; target `T = (To.x * W, To.y * H, 0)`. Height is expressed relative to half the longer layer side so the same preset produces the same composition at 64 px and at 4K (100% = light 0.5 * max(W, H) pixels above the layer).
- Cone axis `A = normalize(T - F)`. For output pixel `P = (x, y, 0)`: direction from the light `d = normalize(P - F)`, and `cosw = d . A` is the cosine of the angle between the pixel direction and the cone axis.
- Half angle `theta = radians(clamp(Cone Angle, 1, 179)) / 2`. Outer cosine `c_out = cos(theta)`; inner cosine `c_in = cos(theta * (1 - clamp(Edge Softness, 0, 100)/100))`.
- Cone light mask: `cone = 0` when `cosw < c_out`; `cone = 1` when `cosw >= c_in` (including the whole cone when Edge Softness = 0); otherwise `t = (cosw - c_out) / (c_in - c_out)` and `cone = smoothstep(0, 1, t) = t^2 * (3 - 2t)`. Edge Softness 0 gives a crisp cone edge; 100 feathers the mask across the full half-angle from the center to the rim.
- The light is purely angular: no distance attenuation, cone mask only. `intensity = clamp(Intensity, 0, 400)/100`; light color `Lc = (R, G, B)` of Color; `si = cone * intensity`.

**Gel projection coordinates.** Build a right-handed screen basis perpendicular to the cone axis:
- Reference down vector `r = (0, 1, 0)`. If `hypot(A.x, A.z) > 1e-4`: `U = (-A.z, 0, A.x) / hypot(A.x, A.z)` (this equals `(1, 0, 0)` for a straight-down axis, screen-right); otherwise (axis exactly vertical in Y) `U = (1, 0, 0)`.
- `Vg = U x A` (for a straight-down axis `Vg = (0, 1, 0)`, screen-down).
- Normalized spot coordinates: `gx = clamp((d . U) / max(cosw, 1e-4) / max(tan(theta), 1e-4), -1, 1)`, `gy = clamp((d . Vg) / max(cosw, 1e-4) / max(tan(theta), 1e-4), -1, 1)`. The hard cone rim maps to the square boundary `|gx|, |gy| <= 1`; the gel fills the cone footprint (so its corners reach the cone rim corners).
- Gel sample position `( (0.5 + 0.5*gx) * (W - 1), (0.5 + 0.5*gy) * (H - 1) )`, bilinear, clamped. Sampled premultiplied gel RGBA = `(gr, gg, gb, ga)`.

**Render modes.** Source premultiplied input `(sr, sg, sb, sa)` with `sa = clamp(a, 0, 1)`; `amb = clamp(Ambient, 0, 100)/100` (NinoCut extension); shadow factors `shf = amb + (1 - amb) * cone` and `gshf = amb + (1 - amb) * cone * (1 - ga)`.

| Render | Output RGB (before clamp) | Output alpha |
| --- | --- | --- |
| Light Only | `Lc * si` (source cleared; renders only the spotlight) | `cone` |
| Light Add | `srcRGB + Lc * si * sa` (light on opaque source areas only) | `sa` |
| Light Add+ | `srcRGB + Lc * si` (light also added to transparent areas) | `clamp(sa + cone * (1 - sa), 0, 1)` |
| Light Shadow | `srcRGB * shf` (shadow in unilluminated areas on top of source) | `sa` |
| Gel Only | `gelRGB * Lc * si` (source cleared; gel projected like a slide) | `clamp(ga * cone, 0, 1)` |
| Gel Add | `srcRGB + gelRGB * Lc * si * sa` (gel projected onto opaque source) | `sa` |
| Gel Add+ | `srcRGB + gelRGB * Lc * si` (gel projected onto source incl. transparent areas) | `clamp(sa + cone * ga * (1 - sa), 0, 1)` |
| Gel Shadow | `srcRGB * gshf` (shadow where not lit; transparent gel areas let the light through, opaque gel areas block it and cast shadow) | `sa` |

- `Lc * gelRGB` tints the projected gel by the light Color (component-wise). `gelRGB` is used premultiplied, so transparent gel texels contribute no color. Output channels are clamped to 0..1; the output remains premultiplied RGBA8.

## Defaults and NinoCut choices

Adobe does not publish defaults, ranges or units for CC Spotlight. NinoCut defaults: From [0.3, 0.2], To [0.5, 0.5], Height 100% (= 0.5 * max(W, H) px), Cone Angle 60 degrees, Edge Softness 35%, Color #ffffff, Intensity 100%, Ambient 0%, Render Light Add. Ranges: Height 1..1000% (1..10x half the longer layer side), Cone Angle 1..179 degrees, Edge Softness 0..100%, Intensity 0..400%, Ambient 0..100%. From/To are normalized layer coordinates (0..1 across width/height) instead of pixel coordinates so the same preset fits every layer size. **Ambient** is a NinoCut extension that controls how much source remains unlit in the two Shadow modes (Adobe's control list has no ambient slider). The geometric cone model, smoothstep penumbra, gel footprint basis and premultiplied compositing rules are NinoCut implementation choices; Adobe does not document the lighting algorithm.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| from | vec2 | [0.3,0.2] | normalized vec2 (0..1 = layer) | Starting (From) location of the virtual light source in normalized layer coordinates (0..1 across width/height). The light sits Height pixels above this point. |
| to | vec2 | [0.5,0.5] | normalized vec2 (0..1 = layer) | Target (To) point on the source layer that the spotlight cone aims at, in normalized layer coordinates. With From and Height it defines the cone axis. |
| height | float | 100 | 1..1000 (percent (100 = 0.5 * max(W,H) px)) | Distance between the virtual spotlight and the target plane in Z space, expressed in percent of half the longer layer side (100 = 0.5 * max(W, H) pixels, so the default behaves identically at every layer resolution). |
| cone_angle | float | 60 | 1..179 (degrees) | Full opening angle of the spotlight cone (aperture); half of it is the angle from the cone axis to the hard outer edge. |
| edge_softness | float | 35 | 0..100 (percent) | Softness of the spotlighted area edges: 0 gives a crisp cone edge, higher values widen the smooth penumbra from the outer cone angle inward (inner angle = half-angle * (1 - Edge Softness/100)). |
| light_color | color | "#ffffff" | color | Color of the projected light, multiplying the spotlight in Light modes and tinting the gel in Gel modes. |
| intensity | float | 100 | 0..400 (percent) | Power of the spotlight; scales the light (or gel) added or rendered by the active Render mode. |
| ambient | float | 0 | 0..100 (percent) | NinoCut extension (not an Adobe control): amount of the source left visible outside the spotlight in Light Shadow and Gel Shadow modes. 0 renders pure shadow in unlit areas; 100 leaves the source unchanged. |
| render | enum | "Light Add" | Light Only, Light Add, Light Add+, Light Shadow, Gel Only, Gel Add, Gel Add+, Gel Shadow | Light Only clears the source and renders only the spotlight; Light Add adds light on opaque source areas; Light Add+ adds light also to transparent areas; Light Shadow darkens unlit areas to Ambient; Gel Only/Add/Add+ project the Gel Layer like a slide; Gel Shadow lets light through the gel in transparent gel areas and casts shadow in opaque gel areas. |

## Limits and edge cases

- Single pass; one cone cosine, one smoothstep edge term, one bilinear gel lookup (4 channel reads) and a small closed-form blend per pixel. No loops; far below the 200M fuel budget.
- The spotlight has no distance falloff and no shadows cast by source alpha other than the gel-based Gel Shadow mode; alpha in Light/Gel modes does not block light (Light Add multiplies by source alpha only, Light Add+ ignores alpha).
- When From equals To the cone axis still works (axis straight down scaled by Height); only a zero-length axis or degenerate tangent is guarded with epsilon denominators. Because Height scales with the layer, the physical cone angle is resolution-independent.
- Light Only / Gel Only replace (clear) the source rather than adding to it; they keep alpha so they can be composited over other layers. RGB can exceed the alpha channel when Intensity > 100% in Light Only/Gel Only because intensity scales premultiplied color, not coverage.
- Gel sampling clamps outside [-1, 1] spot coordinates, so gel corners are used at the cone rim corners; pixels outside the cone still receive zero cone mask in every mode.
- No anti-aliasing beyond the Edge Softness penumbra; a crisp cone (Edge Softness 0) has hard pixel edges.

## Presets

- **classic_spot**: Default spotlight: From [0.3, 0.2] to center, 60 degree cone, 100 px height, Light Add.
- **light_only**: Spotlight alone with transparent surroundings for compositing.
- **light_plus**: Additive spotlight that also lights transparent source areas.
- **shadow_cookie**: Crisp dark shadow outside a soft-edged light pool.
- **warm_soft**: Warm-tinted soft-edged light at 130% intensity.
- **tight_beam**: Narrow 24 degree beam with a crisp penumbra.
- **gel_only**: Only the projected gel slide, source cleared (needs gel input).
- **gel_add**: Projected gel added over opaque source areas (needs gel input).
- **gel_plus**: Projected gel added over the whole layer including transparent areas (needs gel input).
- **gel_shadow**: Gel shapes the shadow: transparent gel lets light through, opaque gel blocks it (needs gel input).

## Build

`Build.exe --dir plugins\cc_spotlight --check --json` then `Build.exe --dir plugins\cc_spotlight --json`.
License MIT. Original NinoCut DSL v3 implementation.