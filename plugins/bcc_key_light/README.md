# BCC+ Key Light

NinoCut MainFX clean-room effect `com.themikudev.mainfx.bcc_key_light` (BCC Film Style/Lights clean-room remake, catalog slug `bcc_key_light`, type effect).

## Clean-room note and fuel

BCC+ Key Light (Continuum 2027, BCC Lights category) relights an image with either a directional (Parallel) or positional (Point) key light. Public documentation lists Type, Strength, Angle, Point, Invert and GPU Rendering, stating that Angle sets the Parallel direction, Point sets the light position on XY, and Invert chooses whether a Point light emanates from or fades into a vanishing point. Internal relighting math is undocumented; this plugin uses an honest luminance pseudo-normal relight model with clean-room bounds, defaults and formulas.

Public vendor documentation (Boris FX Continuum 2027 effect list and documentation pages, as recorded in `third_continuum.md`) was consulted only for documented controls and intended behavior. No vendor code, presets, stock data, sprite art, formulas, or parameter defaults were used; every formula, constant, palette/profile entry, default and preset below is a clean-room choice. See the fuel/cost note at the end.

## Behavior and formulas

1. **Unpremultiply** the source pixel to straight RGB and sample the four nearest neighbor luminances (clamped edges, each unpremultiplied by neighbor alpha) with Rec.709 luma.
2. **Pseudo-normal relief**: `bump = 0.5 + 6 * relief/100`, `gx = (L_right - L_left) * bump`, `gy = (L_down - L_up) * bump`, `N = normalize(-gx, -gy, 1)`. Flat areas therefore have `N = (0,0,1)`.
3. **Parallel light (Angle)**: direction in screen coordinates (y down) is `(cos(angle), -sin(angle), 0.85)`, normalized. Angle 0 = from right, 45 = upper right, 90 = top, 135 = upper left, 180 = left; negative angles light from below.
4. **Point light (Point XY, Invert, Falloff)**: pixel offset from the point is computed in min-dimension units, `dx = ((x+0.5)/width - px) * width/min(w,h)`, `dy = ((y+0.5)/height - py) * height/min(w,h)`. Radial direction is `(-dx,-dy)/r` normally, or `(+dx,+dy)/r` when Invert is on, and the light vector is `(0.9*ux, 0.9*uy, 0.85)` normalized. Radial falloff is `rad = exp(-(0.6 + 6*falloff/100) * r^2)`; the envelope is `rad` normally (light emanates from Point and fades with distance) and `1 - rad` when Invert is on (light fades into the vanishing point).
5. **Shading delta**: `ndl = max(0, N·L)`, `shade = (ndl - L.z_normalized) * 2.2`. The flat-normal value is subtracted so untextured areas do not change from normal shading alone. Envelope term: Point adds `0.5 * env`; Parallel adds `0.22 * p` where `p = u_n*cos(angle) - v_n*sin(angle)` and `u_n, v_n` are frame coordinates in `[-1, 1]`.
6. **Matte and strength**: `delta = strength * (shade + envelope) * matte_mask`, where `matte_mask` is the optional matte input's bilinear alpha (1 when omitted).
7. **Lighting composite**: positive delta multiplies each channel by `1 + delta * light_color_c`; negative delta darkens by `1 + delta` regardless of color. Result is clamped 0..1, blended with the source by `mix_with_original/100`, premultiplied by untouched alpha and clamped to `[0, a]`.
8. **Early-outs**: `strength = 0`, `mix_with_original = 100`, or transparent pixels return the source unchanged.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| light_type | enum | "Parallel" | Parallel, Point | Filter Parameters | Key light model: Parallel = directional light from Angle; Point = positional light at Point XY with radial falloff and optional Invert. |
| strength | float | 1 | 0..4 (x) | Filter Parameters | Key light strength multiplier. 0 is a neutral early-out returning the source unchanged; values above 1 exaggerate shading and light falloff. |
| angle | float | 45 | -180..180 (degrees) | Filter Parameters | Direction of the Parallel key light in degrees. 0 = from the right, 45 = upper right, 90 = from the top, 135 = upper left, 180 = from the left, negative values = light from below. Ignored by Point. |
| point | vec2 | [0.35,0.35] | vec2 | Filter Parameters | Point light position as frame fractions (x right, y down; 0..1 fills the frame, values outside are allowed for off-frame sources). Used when Type is Point. |
| invert | bool | false | bool | Filter Parameters | Point light only: off = light emanates from Point and fades with distance; on = light fades into the vanishing point (radial falloff and radial light direction are reversed). |
| relief | float | 45 | 0..100 (%) | Light | Strength of the luminance-derived pseudo-normal relief used for shading. 0 keeps a nearly flat normal (mostly gradient/radial falloff), 100 gives steep edge normals and dramatic key lighting. |
| falloff | float | 45 | 0..100 (%) | Light | Point light radial falloff tightness. 0 spreads light broadly across the frame; 100 concentrates the radial illumination close to Point. Ignored by Parallel. |
| light_color | color | "#ffffff" | color | Light | Color of the added key illumination. Unlit sides still darken normally; positive lighting shifts are tinted by this color. |
| mix_with_original | float | 0 | 0..100 (%) | Composite | Blends the relit result back toward the original source: 0 = full effect, 100 = original untouched. |
| gpu_rendering | enum | "Default" | Default, 16 Bit Float, 32 Bit Float, Disabled | Compatibility | Documented BCC+ compatibility control. NinoCut WASM renders one deterministic f32 RGBA8 path for every option. |

## Presets

| Preset | Description | Parameters |
| --- | --- | --- |
| parallel_default | Balanced directional key from the upper right. | `{"light_type":"Parallel","strength":1,"angle":45,"relief":45,"falloff":45,"light_color":"#ffffff"}` |
| warm_side_key | Strong warm side light raking from the right across texture. | `{"light_type":"Parallel","strength":1.2,"angle":0,"relief":55,"light_color":"#fff3e0"}` |
| upper_left_soft | Soft neutral key from the upper left. | `{"light_type":"Parallel","strength":0.8,"angle":135,"relief":35,"light_color":"#ffffff"}` |
| point_spotlight | Warm point source at the upper left with tight falloff. | `{"light_type":"Point","strength":1.6,"point":[0.3,0.3],"relief":65,"falloff":35,"light_color":"#ffe8c8"}` |
| invert_vanishing | Point light faded into a central vanishing point (radial darkening reversed). | `{"light_type":"Point","strength":1.3,"point":[0.5,0.5],"invert":true,"relief":45,"falloff":55,"light_color":"#e8f2ff"}` |
| cool_fill_mix | Cool top key blended 25% with the original. | `{"light_type":"Parallel","strength":0.9,"angle":90,"relief":40,"light_color":"#cfe4ff","mix_with_original":25}` |

## Inputs and output

Implicit `source` plus optional `matte` (`role: matte`, `required: false`, sampled bilinearly with clamp). Omitted means full-frame; 0 in the matte leaves pixels untouched and 1 applies full relighting.

`rgba8`, `dimensions: same`, premultiplied RGBA. Source alpha is preserved unchanged.

## Caps, approximations, and fuel

- **Relighting model**: the vendor does not publish its internal algorithm. This clean-room remake derives pseudo-normals from 4-neighbor source luminance, making edges and texture respond to the key light while flat areas respond only to the gentle Parallel directional gradient or Point radial envelope. It is not a physical 3D normal map or scene reconstruction.
- **Controls approximated**: Parallel gradient (0.22 amplitude), Point radial term (0.5 amplitude), directional light vector (0.9 XY, 0.85 Z), relief slope (0.5..6.5), shade gain 2.2 and radial falloff range (0.6..6.6) are clean-room choices. `light_color`, `relief`, `falloff`, optional `matte` input and `mix_with_original` are deliberate practical extensions beyond the six documented controls.
- **Invert**: documented for Point only; ignored in Parallel mode. A point placed on the exact pixel gives a zero XY direction and uses only the Z component.
- **Edges/alpha**: neighbor samples clamp at frame borders; neighbor luminance is unpremultiplied by neighbor alpha, transparent neighbors contribute 0. Source alpha is preserved.
- **GPU Rendering**: documented compatibility enum only; every option uses the same deterministic RGBA8 f32 shader path.
- **Fuel**: single pass with 16 nearest `sample_*` calls and no loops or extra passes; constant time per pixel, within the SDK 1.8.0 per-call budget.
