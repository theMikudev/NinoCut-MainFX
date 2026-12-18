# Blend

NinoCut MainFX effect `com.themikudev.mainfx.blend` (After Effects 27.0.1 Channel, catalog `fx-native-blend`). Primary source: Adobe "Channel effects" page (https://helpx.adobe.com/after-effects/desktop/apply-effects-and-animation-presets/list-of-effects/channel-effects.html).

Blends the effect layer (implicit **source**) with a second control layer supplied through the extra image input **`blend_with`** (AE "Blend With Layer"). Five modes are available: Color Only, Tint Only, Darken Only, Lighten Only and Crossfade. **Blend With Original** mixes the effect result back toward the original source, and **Mode** is animatable (step keyframes), which is the documented advantage of Blend over static layer blending modes.

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| `blend_with` | image | yes | Control/secondary layer blended with the source (AE "Blend With Layer"). Supply with --effect-input blend_with=layer.png. RGBA8 premultiplied, sampled 1:1 at the source pixel coordinates (x, y) with bilinear filtering and clamp wrap. |

The control layer is decoded as RGBA8 premultiplied, sampled at the source pixel coordinates `(x, y)` with bilinear filtering and clamp wrap: `input_r/g/b/a("blend_with", x, y, 1.0, 0.0)`.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| mode | enum | "Crossfade" | Color Only, Tint Only, Darken Only, Lighten Only, Crossfade | Blend mode between the source and blend_with: Color Only (colorize source with control hue/saturation keeping source luminosity), Tint Only (same, but only on source pixels that are already colored), Darken Only, Lighten Only, or Crossfade (proper premultiplied linear crossfade). Keyframable (step interpolation). |
| blend_with_original | float | 0 | 0..100 (%) | Transparency of the effect. 0% = full effect (original does not show through); 100% = effect result has no visible effect and the original source passes through unchanged. In Crossfade mode this is the crossfade position (0% = control layer, 100% = original). |
| if_layer_sizes_differ | enum | "Center" | Center, Stretch To Fit | AE control parity. NinoCut 1.5.1 passes extra image inputs at native pixel dimensions and DSL v3 cannot query input dimensions, so blend_with is always sampled 1:1 at source pixel coordinates (no scaling or centering); both options behave identically. Supply a control layer with the same dimensions as the source for exact results. |

## Formulas

Notation: source premultiplied input `(r,g,b,a)`, source straight color `s = rgb / a` (0 when `a = 0`); control sample `(cr,cg,cb,ca)`, control straight color `t = rgb_c / ca` (0 when `ca = 0`). Straight colors are clamped to 0..1. Effect strength `w = 1 - clamp(blend_with_original, 0, 100) / 100` (0 at 100% = original untouched, 1 at 0% = full effect).

| Mode | Effect result `E` (straight RGB) | Final output (premultiplied) |
| --- | --- | --- |
| Color Only | `E = mix(s, SetLum(t, Lum(s)), ca)` | `rgb_out = mix(src_rgb, E * a, w)`, `a_out = a` |
| Tint Only | Same as Color Only where the source pixel is colored (`max(s) - min(s) > 0.0001`); otherwise `E = s` | `rgb_out = mix(src_rgb, E * a, w)`, `a_out = a` |
| Darken Only | `E = mix(s, min(s, t), ca)` per channel | `rgb_out = mix(src_rgb, E * a, w)`, `a_out = a` |
| Lighten Only | `E = mix(s, max(s, t), ca)` per channel | `rgb_out = mix(src_rgb, E * a, w)`, `a_out = a` |
| Crossfade | `E = t` (proper crossfade) | `rgb_out = mix(src_rgb, ctrl_rgb, w)`, `a_out = mix(a, ca, w)` |

- `Lum(c) = 0.3*R + 0.59*G + 0.11*B` (W3C/Photoshop luminosity weights). `SetLum(c, l)`: `d = l - Lum(c)`; `c' = c + d`; with `n = min(c')` and `x = max(c')`, ClipColor gives `c'' = l + ((c' - l) * l) / (l - n)` if `n < 0`, `c'' = l + ((c' - l) * (1 - l)) / (x - l)` if `x > 1`, else `c'' = c'`.
- **Color Only** colorizes every pixel of the original with the control pixel's hue and saturation while keeping the source pixel's luminosity. **Tint Only** does the same but only for source pixels that are already colored (channel range above 0.0001); neutral gray, black and white pixels stay unchanged.
- **Darken Only** darkens source channels that are lighter than the corresponding control channel (opaque control = per-channel `min(s, t)`). **Lighten Only** lightens source channels that are darker than control (opaque control = per-channel `max(s, t)`). The control layer's alpha `ca` weights how much of the control color is applied; transparent control pixels leave the source unchanged. Source alpha is preserved, so these four modes never change the layer's coverage.
- **Crossfade** linearly interpolates premultiplied RGBA between the two layers, which gives a proper crossfade even when both layers have transparent regions: at `blend_with_original = 0%` the result equals the control layer, at 100% the original source, and at 50% an even mix of both layers including alpha.
- For the four non-crossfade modes, `blend_with_original` mixes the effect result with the original source in premultiplied space; 100% is an exact pass-through of the source for every mode.

## Defaults and AE compatibility notes

- AE's consulted documentation does not state numeric defaults or the exact blend formulas. NinoCut defaults: **Mode** = Crossfade, **Blend With Original** = 0% (full effect, so the default output is the control layer), **If Layer Sizes Differ** = Center. At 100% Blend With Original the effect is a no-op.
- AE documents Mode as keyframable; NinoCut declares `mode` animatable (enum keyframes use step semantics).
- AE describes Color Only / Tint Only / Darken Only / Lighten Only only qualitatively and documents no alpha rules for them, and no formula for the "proper crossfade". The formulas above are NinoCut's documented implementation choices.

## Input dimensions and "If Layer Sizes Differ"

NinoCut 1.5.1 passes extra image inputs at their native pixel dimensions, and DSL v3 has no built-in to query an extra input's width or height. `blend_with` is therefore always sampled 1:1 at source pixel coordinates `(x, y)`: it is not resized, centered or offset. `if_layer_sizes_differ` is declared for AE control parity (`Center`, `Stretch To Fit`), but both options sample the control layer identically.

Supply a `blend_with` image with the **same dimensions as the source** for pixel-accurate blending. If the control image is smaller, coordinates beyond it clamp to its edge pixels (edge smear); if it is larger, its top-left region is used. An omitted `blend_with` is rejected by the host because the input is required.

## Presets

| Preset | Description | Parameter overrides |
| --- | --- | --- |
| `crossfade_50` | Crossfade 50% between the source and blend_with. | `{"mode":"Crossfade","blend_with_original":50}` |
| `crossfade_full` | Crossfade fully to the blend_with control layer (0% original). | `{"mode":"Crossfade","blend_with_original":0}` |
| `color_only` | Colorize the source with the control layer hue/saturation at full effect strength. | `{"mode":"Color Only","blend_with_original":0}` |
| `tint_only` | Tint only source pixels that are already colored (neutral grays stay unchanged). | `{"mode":"Tint Only","blend_with_original":0}` |
| `darken_only` | Darken the source per channel where the control layer is darker. | `{"mode":"Darken Only","blend_with_original":0}` |
| `lighten_only` | Lighten the source per channel where the control layer is lighter. | `{"mode":"Lighten Only","blend_with_original":0}` |
| `color_half` | Colorize at 50% strength mixed back with the original. | `{"mode":"Color Only","blend_with_original":50}` |

## CLI examples

```pwsh
ninocut render start project.json --output out.png --frame 0 `
  --effect-plugin com.themikudev.mainfx.blend --effect-preset crossfade_50 `
  --effect-input blend_with=control.png --session-id <ID> --json

ninocut render start project.json --output out.png --frame 0 `
  --effect-plugin com.themikudev.mainfx.blend `
  --effect-params '{"mode":"Color Only","blend_with_original":{"keyframes":[{"frame":0,"value":100},{"frame":30,"value":0}],"interpolation":"ease"}}' `
  --effect-input blend_with=control.png --session-id <ID> --json
```

In the second example the original layer is gradually colorized by the control layer over 30 frames.
