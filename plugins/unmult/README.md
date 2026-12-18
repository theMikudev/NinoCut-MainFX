# Unmult

NinoCut MainFX effect `com.themikudev.mainfx.unmult` (After Effects 27.0.1 Keying, catalog `fx-native-unmult`). Primary sources: Adobe "Keying effects" page (Unmult section) and "What's new" page; Unmult is not listed on the consulted effect-list page.

Unmult keys out regions of a layer with a solid **black** or **white** background, making background areas transparent while preserving foreground colors and detail. It is intended for footage such as smoke, paint splashes, sparks or titles shot/rendered on black or white. **Black Level** / **White Level** set the threshold, **Softness** the transition, **Remove Color Matting** restores unblended foreground colors in semi-transparent areas, and **Clip HDR Results** clamps recovered colors.

## Inputs

None beyond the implicit `source` input.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| background_color | enum | "Black" | Black, White | Background to key out. Black: darker pixels (brightness signal = max RGB) become transparent. White: brighter pixels (brightness signal = min RGB) become transparent. |
| black_level | float | 0 | 0..1 (0-1) | Threshold used with Background Color = Black. Pixels whose brightness signal (max RGB) is at or below this level become transparent; pixels above stay opaque. Moving right makes more dark areas transparent. Softness forms the ramp from level to level + softness. |
| white_level | float | 1 | 0..1 (0-1) | Threshold used with Background Color = White. Pixels whose brightness signal (min RGB) is at or above this level become transparent; darker pixels stay opaque. Moving left removes more bright areas. Softness forms the ramp from level - softness to level. |
| softness | float | 0 | 0..1 (0-1) | Transition between transparent and opaque areas. 0 = hard cutoff at the level; larger values create a smoothstep falloff (above Black Level / below White Level). |
| remove_color_matting | bool | true | bool | Restore original unblended foreground colors in semi-transparent areas by removing the background contribution: F = (s - (1 - m) * B) / m (B = 0 for Black, 1 for White), output RGB = F * new alpha. Off: keep straight source color and only reduce alpha. |
| clip_hdr_results | bool | true | bool | Clamp the recovered foreground color F to 0..1 during Remove Color Matting. Off: out-of-range values pass through the float expression unclamped; this RGBA8 output still quantizes channels to 0..1 (and does not enforce RGB <= alpha). |

## Formulas

Let the source premultiplied input be `(r,g,b,a)` and its straight color be `s = (sr, sg, sb) = rgb / a` clamped to 0..1 (0 when `a = 0`).

**Brightness signal `v`**
- Background **Black**: `v = max(sr, sg, sb)` — the brightest channel. Any non-black foreground (including saturated colors such as pure red) stays opaque; pure black has `v = 0`.
- Background **White**: `v = min(sr, sg, sb)` — the darkest channel. White has `v = 1`; saturated foreground colors with at least one dark channel stay opaque.

**Matte `m`** (taken from `black_level` `L` for Black, `white_level` `L` for White, with `soft = softness`):

| Background | Softness = 0 (hard cutoff) | Softness > 0 |
| --- | --- | --- |
| Black | `m = (v > L) ? 1 : 0` | `m = smoothstep(L, L + soft, v)` |
| White | `m = (v < L) ? 1 : 0` | `m = 1 - smoothstep(L - soft, L, v)` |

With defaults `background_color = Black`, `black_level = 0`, `softness = 0`: pure black is removed (`v = 0` is not > 0) and every pixel with any non-zero channel is kept. With `background_color = White`, `white_level = 1`, `softness = 0`: pure white is removed and anything darker is kept.

**Output**

- New alpha: `out_alpha = a * m` (existing source transparency is multiplied by the matte).
- **Remove Color Matting off**: straight color is preserved and premultiplied by the new alpha: `rgb_out = s * out_alpha`. This keeps the original background color as a fringe in semi-transparent pixels but is a simple alpha-only key.
- **Remove Color Matting on**: solve the compositing equation `s = F * m + B * (1 - m)` for the foreground color `F = (s - (1 - m) * B) / m`, where `B = 0` (black background) or `B = 1` (white background, i.e. `(1,1,1)`), and `F = 0` when `m <= 0.000001`. Output `rgb_out = F * out_alpha`. For a black background this is equivalent to `rgb_out = r` (the stored premultiplied color, already free of black); for a white background it subtracts the white contribution: `rgb_out = rgb - a * (1 - m)`.
- **Clip HDR Results** (default on): clamps `F` to 0..1 before premultiplying. When off, out-of-range `F` (negative or above 1) is left unclamped in the float expression, but this plugin's RGBA8 output still quantizes channels to 0..1 (it does not enforce RGB <= alpha, so an unclipped dark fringe may quantize to a non-premultiplied value).

## Defaults and AE compatibility notes

- AE's consulted documentation does not state numeric defaults, ranges, units or the exact internal formula. NinoCut defaults: **Background Color** Black, **Black Level** 0.0, **White Level** 1.0, **Softness** 0.0, **Remove Color Matting** on, **Clip HDR Results** on. Levels and Softness are normalized 0..1.
- The levels are 0..1: **Black Level** at or below the pixel's brightest channel makes it transparent (moving the level right removes more dark areas); **White Level** at or above the pixel's darkest channel makes it transparent (moving the level left removes more bright areas). Softness 0 is a sharp cutoff; larger values form a ramp above Black Level / below White Level as documented in the table.
- Black background uses the channel maximum and white background uses the channel minimum as the brightness signal, so saturated foreground colors are not made semi-transparent by luminance weighting. This is a NinoCut implementation choice; AE does not publish its signal definition.
- Clip HDR Results is only relevant when Remove Color Matting is on. Because plugin inputs/outputs are RGBA8, source values are already limited to 0..1; recovered `F` can still leave 0..1 (for example a dark fringe on white) and the clip controls that.
- Unmult targets solid black or white backgrounds only.

## Presets

| Preset | Description | Parameter overrides |
| --- | --- | --- |
| `black_cutout` | Remove a pure black background with a hard cutoff and color matting removal. | `{"background_color":"Black","black_level":0,"softness":0,"remove_color_matting":true,"clip_hdr_results":true}` |
| `black_soft` | Remove a black background with a soft ramp for dark edges and semi-transparent glows. | `{"background_color":"Black","black_level":0.02,"softness":0.15,"remove_color_matting":true,"clip_hdr_results":true}` |
| `white_cutout` | Remove a pure white background with a hard cutoff and color matting removal. | `{"background_color":"White","white_level":1,"softness":0,"remove_color_matting":true,"clip_hdr_results":true}` |
| `white_soft` | Remove a white background with a soft ramp below White Level. | `{"background_color":"White","white_level":0.98,"softness":0.15,"remove_color_matting":true,"clip_hdr_results":true}` |
| `raw_alpha_black` | Key a black background by alpha only; keep straight source color (no matte removal). | `{"background_color":"Black","black_level":0,"softness":0,"remove_color_matting":false,"clip_hdr_results":true}` |
| `white_unclipped` | White background with soft ramp and unclipped (HDR-style) foreground recovery. | `{"background_color":"White","white_level":0.95,"softness":0.2,"remove_color_matting":true,"clip_hdr_results":false}` |

## CLI examples

```pwsh
ninocut render start project.json --output out.png --frame 0 `
  --effect-plugin com.themikudev.mainfx.unmult --effect-preset black_soft --session-id <ID> --json

ninocut render start project.json --output out.png --frame 0 `
  --effect-plugin com.themikudev.mainfx.unmult `
  --effect-params '{"background_color":"White","white_level":0.95,"softness":0.1,"remove_color_matting":true}' --session-id <ID> --json
```
