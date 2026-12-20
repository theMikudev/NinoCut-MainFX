# BCC Light Wipe

NinoCut MainFX effect `com.themikudev.mainfx.bcc_light_wipe` (clean-room remake of Boris FX Continuum 2027 **BCC Light Wipe**, category BCC Transitions). Output is `rgba8`, same dimensions, premultiplied RGBA. **source** is the outgoing layer; required image input **`to`** is the incoming/revealed image (`--effect-input to=shot2.png`).

## Wipe geometry

- Center in pixels is `(center.x*(width-1), center.y*(height-1))`. Pixel offsets from center are rotated by clockwise `Orientation` to local `(rx, ry)`. Normalization denominators are the maximum distance from Center to the four frame corners in rotated local coordinates: `Rmax` = max Euclidean distance (Radial), `ChebMax` = max `max(|rx|,|ry|)` (Rectangular), `Xmax` = max `|rx|` (Doors).
- Raw shape coordinate: Radial `graw = hypot(rx,ry)/Rmax`; Rectangular `graw = max(|rx|,|ry|)/ChebMax`; Doors `graw = |rx|/Xmax`. **Doors** is a centre-out opening along the rotated x axis (two halves separated by the centre seam). With `Invert Wipe`, `g = 1 - graw` so the shape expands from the outer edges inward; otherwise `g = graw`.
- Softness `s` pixels becomes `sp = clamp(s/denominator, 0, 0.5)`. Reveal mask `m = 1 - smoothstep(c - sp, c + sp, g)` (hard `g <= c` when `sp <= 1e-6`), where `c` is effective completion. Exact `c=0` returns source and `c=1` returns `to`.
- **Animation/Auto** and **Ease In/Ease Out** act on raw progress before early-outs: `c = raw^(1+2*ease_in)`, then `c = 1-(1-c)^(1+2*ease_out)`. Auto uses `frame/(duration*fps-1)`.

## Light, alpha and shadow

- The light band is `band = 1 - smoothstep(0, bw, |g-c|)` with `bw = max(1.5*sp + 0.018, 0.018)` and strength `amt = band² * intensity/100`, added to RGB. With **Color from Source** the light color is sampled nearest from `source` at the frame point projected outward from Center onto the un-inverted boundary (`edge_raw = invert ? 1-c : c`, projection factor `clamp(edge_raw/graw, 0, 1)`, clamped to frame bounds); otherwise the solid **Color** parameter is used.
- **Opaque Sources** off: premultiplied mix of source/`to`, shadow source-over, then additive light; alpha is raised to `max(alpha, max(R,G,B))` and RGB clamped into alpha so the result stays premultiplied. Opaque Sources on: both inputs are unpremultiplied, alpha is ignored, result alpha is 1.
- **Drop Shadow** uses no extra image sampling: local coordinates are shifted by `-offset` (Direction in screen degrees, 0=right, 90=down; Distance in pixels), the same geometric coordinate is evaluated at the shifted point, and upper-layer coverage there is `smoothstep(c - shp, c + shp, g_shifted)` with `shp = clamp(ShadowSoftness/denominator, 1e-4, 0.5)`. That coverage times ShadowStrength/Color alpha places the shadow source-over the wiped base before light is added.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| completion | float | 0 | 0..100 (percent) | Transition completion 0..100. Used when animation is Percent Done. |
| animation | enum | "Percent Done" | Percent Done, Auto | Percent Done uses completion; Auto ramps completion from frame/(duration_frames-1) across the rendered sequence (0 for a single frame). |
| shape | enum | "Radial" | Doors, Radial, Rectangular | Expanding wipe geometry: Radial (circle), Rectangular (rotated square front) or Doors (two halves opening from the central seam along the local x axis). |
| center | vec2 | [0.5,0.5] | normalized vec2 | Center point of the expanding shape in normalized frame coordinates (0..1, default frame center). |
| orientation | float | 0 | -180..180 (degrees) | Clockwise rotation of the wipe shape and its local x axis; 0 keeps Doors horizontal and Rectangular axis-aligned; Radial is rotation-invariant. |
| softness | float | 40 | 0..500 (pixels) | Feather width of the geometric wipe edge and the base width of the light band; 0 gives a crisp edge. |
| intensity | float | 120 | 0..400 (percent) | Brightness of the light emitted along the wiping shape edge; 100 = unit strength, 0 disables light. |
| color_from_source | bool | true | bool | When on, light color is sampled from the source at the ray boundary point; when off, the Color parameter is used. |
| color | color | #ffd9a0 | color | Solid light color used when Color from Source is off. |
| invert_wipe | bool | false | bool | Reverses the spatial wipe so it expands from the outside edges toward Center instead of from Center outwards. |
| opaque_sources | bool | false | bool | When on, treats source and to as opaque: unpremultiplies both, ignores alpha, and outputs alpha 1. |
| drop_shadow | bool | false | bool | Enables a soft shadow cast by the outgoing upper layer onto the revealed to layer along the wipe boundary. |
| shadow_color | color | #000000 | color | Color of the drop shadow (alpha scales its strength). |
| shadow_strength | float | 70 | 0..100 (percent) | Opacity of the drop shadow when enabled. |
| shadow_direction | float | 135 | -180..180 (degrees) | Screen-space shadow offset direction: 0 = right, 90 = down (y down), 135 = down-left. |
| shadow_distance | float | 20 | 0..200 (pixels) | Shadow offset from the upper-layer edge along Direction. |
| shadow_softness | float | 30 | 0..200 (pixels) | Softness of the shadow edge (converted to a normalized band around the shifted wipe boundary). |
| ease_in | float | 0 | 0..100 (percent) | Slows the start of the progression: effective = raw^(1 + 2*ease_in/100). |
| ease_out | float | 0 | 0..100 (percent) | Slows the end of the progression: effective = 1 - (1 - effective)^(1 + 2*ease_out/100). |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Incoming/revealed image (shot B); source is the outgoing layer. |

## Presets

| Preset | Description |
| --- | --- |
| start | 0%: source only. |
| quarter_radial | 25% radial reveal with a soft warm edge light. |
| half_rect | 50% rotated rectangular reveal, light sampled from source. |
| doors_gold | 50% Doors wipe opening horizontally with a solid gold light. |
| inverted_blue | 35% outside-in radial wipe with a cyan light sampled from source. |
| shadowed_warm | 55% radial wipe with edge light and a soft down-left drop shadow. |
| end | 100%: to image only. |

## Documented approximations and limits

- The official Continuum documentation lists Animation (Auto/Percent Done), Percent Done, Layer to Reveal, Center, Shape (Doors, Radial, Rectangular), Orientation, Intensity, Color from Source, Color, Invert Wipe, Opaque Sources, a Drop Shadow group (On, Color, Strength, Direction, Distance, Softness) and Ease In/Ease Out. It does not publish numeric defaults, ranges, formulas for the shapes/light, or the default shape/colors; all numeric values and the exact wipe equations are clean-room choices. **Softness** (0..500 px) is a NinoCut addition used to feather the wipe edge and set the initial light band width.
- **Layer to Reveal** is not a parameter because NinoCut transitions always reveal the explicit required `to` input. Shape `Doors` is implemented as a centre-out opening along the local x axis (rotate with Orientation); accurate sliding of source halves is not performed, the transition reveals `to` through the growing opening. Auto is a deterministic frame-ratio approximation, not host timeline introspection.
- Caps: completion 0..100, Center normalized vec2, Orientation -180..180 deg, Softness 0..500 px, Intensity 0..400%, Shadow Strength 0..100%, Direction -180..180 deg, Distance/Shadow Softness 0..200 px, Ease 0..100%. Light is additive and clamped; very high Intensity saturates to white. At exact effective 0/1 the shader early-outs and draws no light or shadow.
- **Fuel:** one direct pass, no auxiliary passes, no blur/box taps or spatial loops. Interior pixels do one geometry evaluation, optional shifted geometry for the shadow, 4 nearest samples of `to`, and when Color from Source is on 4 nearest `source` samples at the projected ray point; no extra samples otherwise. Well inside the 1.8.0 per-pixel fuel budget at HD.
- License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Continuum are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
