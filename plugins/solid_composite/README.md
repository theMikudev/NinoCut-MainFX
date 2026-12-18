# Solid Composite

NinoCut MainFX effect `com.themikudev.mainfx.solid_composite` (After Effects 27.0.1 Channel, catalog `fx-native-solid-composite`). Primary source: Adobe "Channel effects" page (https://helpx.adobe.com/after-effects/desktop/apply-effects-and-animation-presets/list-of-effects/channel-effects.html).

Creates a quick composite of a new full-frame color **solid behind the original source layer**. **Source Opacity** controls the opacity of the source layer, **Color** and **Opacity** control the solid, and **Blending Mode** selects how the source layer is combined with the solid color. Output is premultiplied RGBA8.

## Inputs

None beyond the implicit `source` input.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| source_opacity | float | 100 | 0..100 (%) | Opacity of the original source layer in the composite (0% = source invisible, 100% = fully opaque source; multiplied with the source alpha). |
| color | color | "#000000" | color | Color of the full-frame solid composited behind the source layer (3/4 component alpha is ignored). |
| opacity | float | 100 | 0..100 (%) | Opacity of the solid layer (0% = solid invisible, 100% = fully opaque solid). |
| blending_mode | enum | "Normal" | Normal, Darken, Multiply, Color Burn, Linear Burn, Lighten, Screen, Color Dodge, Add, Overlay, Soft Light, Hard Light, Difference, Exclusion, Subtract, Hue, Saturation, Color, Luminosity | Blend mode combining the source layer (top, Cs) with the solid color (backdrop, Cb) where both overlap. Standard W3C/Photoshop blend formulas; see README for the complete formula table. |

## Formulas

Let `s` be the source straight color (`rgb / a`, 0 when `a = 0`), `a` the source alpha, `As = a * source_opacity / 100`, `C` the solid color, and `Ao = opacity / 100` (a Solid with Opacity 100% is a fully opaque color layer). Where source and solid overlap, the blended color is `B = Blend(C, s)` with the **solid as backdrop `Cb`** and the **source as top layer `Cs`**.

| Mode | `B(Cb, Cs)` per channel |
| --- | --- |
| Normal | `Cs` |
| Darken | `min(Cb, Cs)` |
| Multiply | `Cb * Cs` |
| Color Burn | `Cb >= 1 ? 1 : (Cs <= 0 ? 0 : 1 - min(1, (1 - Cb) / Cs))` |
| Linear Burn | `max(0, Cb + Cs - 1)` |
| Lighten | `max(Cb, Cs)` |
| Screen | `Cb + Cs - Cb * Cs` |
| Color Dodge | `Cb <= 0 ? 0 : (Cs >= 1 ? 1 : min(1, Cb / (1 - Cs)))` |
| Add | `min(1, Cb + Cs)` |
| Overlay | `Cb <= 0.5 ? 2 * Cb * Cs : 1 - 2 * (1 - Cb) * (1 - Cs)` |
| Soft Light | W3C SoftLight (below) |
| Hard Light | `Cs <= 0.5 ? 2 * Cb * Cs : 1 - 2 * (1 - Cb) * (1 - Cs)` |
| Difference | `abs(Cb - Cs)` |
| Exclusion | `Cb + Cs - 2 * Cb * Cs` |
| Subtract | `max(0, Cb - Cs)` |
| Hue | `SetLum(SetSat(Cs, Sat(Cb)), Lum(Cb))` |
| Saturation | `SetLum(SetSat(Cb, Sat(Cs)), Lum(Cb))` |
| Color | `SetLum(Cs, Lum(Cb))` |
| Luminosity | `SetLum(Cb, Lum(Cs))` |

- **Soft Light**: if `Cs <= 0.5`: `Cb - (1 - 2*Cs) * Cb * (1 - Cb)`; else if `Cb <= 0.25`: `Cb + (2*Cs - 1) * (D(Cb) - Cb)` with `D(Cb) = ((16*Cb - 12)*Cb + 4)*Cb`; else `Cb + (2*Cs - 1) * (sqrt(Cb) - Cb)`.
- **Non-separable helpers (W3C)**: `Lum(c) = 0.3R + 0.59G + 0.11B`; `Sat(c) = max(c) - min(c)`; `SetSat(c, s)` rescales the channel range to `s` keeping proportions (min 0, max `s`; all zeros if `max == min`); `SetLum(c, l)` adds `d = l - Lum(c)` to all channels and applies ClipColor: with `n = min(c')`, `x = max(c')`, if `n < 0` then `l + ((c' - l) * l) / (l - n)`, else if `x > 1` then `l + ((c' - l) * (1 - l)) / (x - l)`, else `c'`.

**Compositing** (source over solid, premultiplied output):

```text
rgb_out = As * (1 - Ao) * s + As * Ao * B + (1 - As) * Ao * C
a_out   = As + Ao * (1 - As)
```

Sanity checks: `Ao = 0` leaves only the source scaled by Source Opacity; `As = 0` shows only the solid at its Opacity; `Ao = 1` gives `B * As + C * (1 - As)` with alpha 1 (opaque composite). All outputs are clamped to 0..1.

## Defaults and AE compatibility notes

- AE's consulted documentation does not enumerate the Blending Mode options and does not state defaults, ranges or keyframability. NinoCut declares the 19 modes listed above using standard W3C/Photoshop formulas and defaults: **Source Opacity 100%**, **Color #000000**, **Opacity 100%**, **Blending Mode Normal**. With these defaults the source is composited over an opaque black solid, so transparent regions become opaque black; lower Opacity for a translucent solid or change Blending Mode for other looks.
- The solid is always full-frame and behind the source; there is no solid shape/position control (AE Solid Composite also uses a full-frame solid).
- Source Opacity and Opacity are animatable percentages (0..100).

## Presets

| Preset | Description | Parameter overrides |
| --- | --- | --- |
| `black_backdrop` | Composite the source over an opaque black solid (Normal, 100% / 100%). | `{"color":"#000000","source_opacity":100,"opacity":100,"blending_mode":"Normal"}` |
| `white_backdrop` | Composite the source over an opaque white solid (Normal, 100% / 100%). | `{"color":"#ffffff","source_opacity":100,"opacity":100,"blending_mode":"Normal"}` |
| `soft_black` | Composite the source over a 60% opaque black solid. | `{"color":"#000000","source_opacity":100,"opacity":60,"blending_mode":"Normal"}` |
| `fade_to_black` | 50% source opacity over an opaque black solid (source fades toward black). | `{"color":"#000000","source_opacity":50,"opacity":100,"blending_mode":"Normal"}` |
| `multiply_solid` | Multiply the source with a 50% gray solid. | `{"color":"#808080","source_opacity":100,"opacity":100,"blending_mode":"Multiply"}` |
| `screen_tint` | Screen the source with a blue (#3366cc) solid. | `{"color":"#3366cc","source_opacity":100,"opacity":100,"blending_mode":"Screen"}` |
| `color_solid` | Color mode with a warm (#ffcc66) solid: source hue/saturation with the solid luminosity. | `{"color":"#ffcc66","source_opacity":100,"opacity":100,"blending_mode":"Color"}` |

## CLI examples

```pwsh
ninocut render start project.json --output out.png --frame 0 `
  --effect-plugin com.themikudev.mainfx.solid_composite --effect-preset white_backdrop --session-id <ID> --json

ninocut render start project.json --output out.png --frame 0 `
  --effect-plugin com.themikudev.mainfx.solid_composite `
  --effect-params '{"color":"#1a2b3c","opacity":80,"source_opacity":90,"blending_mode":"Screen"}' --session-id <ID> --json
```
