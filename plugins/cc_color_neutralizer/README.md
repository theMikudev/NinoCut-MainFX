# CC Color Neutralizer

NinoCut MainFX effect `com.themikudev.mainfx.cc_color_neutralizer` (After Effects 27.0.1 -> Color Correction / Cycore -> CC Color Neutralizer, catalog `fx-native-cc-color-neutralizer`).

## After Effects reference

- CC Color Neutralizer balances color using three lightness references - **Shadows**, **Midtones** and **Highlights** - controlled separately, with values in between interpolated.
- Each reference is corrected in two linked ways that act in opposite directions: an **Unbalance color picker** removes the picked color (intended for neutralizing tinted footage while preserving as much original lightness as possible) and **RGB sliders** add the set values. Picking a color automatically adjusts the equivalent sliders.
- **Pinning** pins black and white; its amount controls how wide the pinning stretches. Higher values leave more highlights and shadows unchanged and help control clipping (default 0).
- **Blend w. Original**: 100% gives only the original source layer; 50% is an even blend between effect and original.
- **Special** group: **View** modes `Final Result`, `View Correction B to W` (RGB curves from black to white with clipping visible where curves leave the graph; upper area shows shifted values against a black-and-white ramp and a neutral grey strip, with a reference black-and-white ramp at the top) and `View Correction Stair` (same idea as a traditional stair, black at lower left, white at upper right); **Black and White Point** sliders redefine what counts as shadows and highlights.
- Adobe's Cycore manual does not publish defaults (except Pinning = 0), numeric ranges or the internal math.

## NinoCut formula

All color math uses straight (unpremultiplied) RGB `s` clamped to 0..1; alpha is preserved and RGB is re-premultiplied.

### 1. Lightness position and zone weights

`Y = 0.2126*R + 0.7152*G + 0.0722*B` (Rec.709 luma). With `bp = black_point` and `wp = white_point` (defaults 0 and 1):

```text
t  = clamp((Y - bp) / max(wp - bp, 0.0001), 0, 1)
ws = 1 - smoothstep(0, 0.5, t)          // shadows
wh = smoothstep(0.5, 1, t)              // highlights
wm = 1 - ws - wh                        // midtones (partition of unity)
```

`ws + wm + wh = 1` for every pixel, so shadow/midtone/highlight corrections interpolate smoothly.

### 2. Linked zone controls

For each zone z, unbalance picker color `U_z` (straight RGB, default `#808080`) and RGB sliders `A_z` in percent (default 0):

```text
add_z = A_z / 100                     // -1..1 per channel
pull_z = 2 * (U_z - 0.5)              // #808080 -> 0, #ff8080 -> red +1, #8080ff -> blue +1
unb_z = -pull_z                       // removes the picked tint (opposite direction)
```

A picker channel at full deviation acts exactly like the opposite slider at +/-100%, so picker and sliders are linked and act in opposite directions. Weighted, pinned vectors are then:

```text
pinw = 1                                                     if pinning = 0
pinw = smoothstep(0, 0.5p, t) * (1 - smoothstep(1 - 0.5p, t, 1))   otherwise, p = pinning/100
add = pinw * (ws*add_s + wm*add_m + wh*add_h)
unb = pinw * (ws*unb_s + wm*unb_m + wh*unb_h)
```

Pinning pins both endpoints exactly: at `t = 0` (black) and `t = 1` (white) `pinw = 0` for any `pinning > 0`; higher pinning widens the unchanged band at both ends.

### 3. Correction and lightness preservation

The Unbalance contribution is projected to zero luma so a picker removes hue/saturation tint while preserving original lightness as closely as possible:

```text
unb_bal_c = unb_c - luma(unb)
out_c = clamp(s_c + add_c + unb_bal_c, 0, 1)
```

RGB sliders remain plain additive color adds. Defaults (gray unbalance pickers, zero sliders) are identity.

### 4. Blend w. Original

In `Final Result`, output is premultiplied and mixed with the premultiplied source: `out = mix(effect, source, blend/100)`. 0% = effect only, 50% = even blend, 100% = original only.

### 5. View diagnostics (opaque, alpha = 1)

Normalized coordinates `u = x/(width-1)`, `v = y/(height-1)` (top = 0). `corr_gray(u)` is the full correction evaluated on neutral gray input `(u,u,u)`.

| Region | `View Correction B to W` | `View Correction Stair` |
| --- | --- | --- |
| `v < 0.10` | Reference black-to-white ramp `u` | Reference black-to-white ramp `u` |
| `0.10 <= v < 0.18` | Neutral grey strip (0.5) | Neutral grey strip (0.5) |
| `0.18 <= v < 0.5` | Shifted ramp `corr_gray(u)` | Shifted ramp `corr_gray(u)` |
| `v >= 0.5` | RGB transfer curves: horizontal = input u, vertical = output 0..1 (up = 1); each channel drawn at 1 - smoothstep(0, 0.03, abs(yGraph - corr_gray_c(u))) over a 0.06 grey background | 8-step stair: column quantized to `q = (min(floor(8u),7)+0.5)/8`, stair height `min(floor(8u),7)/7`, filled below the stair with `corr_gray(q)` (black at lower left, white at upper right) over a 0.04 background |

Clipped curves sit flat against the top/bottom of the graph (output is clamped to 0..1), making clipping visible. View modes ignore Blend w. Original.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| shadows_unbalance | color | "#808080" | color | Color to neutralize (remove) in shadows; mid gray is neutral. |
| midtones_unbalance | color | "#808080" | color | Color to neutralize (remove) in midtones; mid gray is neutral. |
| highlights_unbalance | color | "#808080" | color | Color to neutralize (remove) in highlights; mid gray is neutral. |
| shadows_r | float | 0 | -100..100 (percent) | Adds red to shadows. |
| shadows_g | float | 0 | -100..100 (percent) | Adds green to shadows. |
| shadows_b | float | 0 | -100..100 (percent) | Adds blue to shadows. |
| midtones_r | float | 0 | -100..100 (percent) | Adds red to midtones. |
| midtones_g | float | 0 | -100..100 (percent) | Adds green to midtones. |
| midtones_b | float | 0 | -100..100 (percent) | Adds blue to midtones. |
| highlights_r | float | 0 | -100..100 (percent) | Adds red to highlights. |
| highlights_g | float | 0 | -100..100 (percent) | Adds green to highlights. |
| highlights_b | float | 0 | -100..100 (percent) | Adds blue to highlights. |
| pinning | float | 0 | 0..100 (percent) | Width of the black/white pinning band; 0 = off. |
| blend_with_original | float | 0 | 0..100 (percent) | 0 = effect only, 50 = even blend, 100 = original source only. |
| view | enum | "Final Result" | Final Result, View Correction B to W, View Correction Stair | Output view. |
| black_point | float | 0 | 0..1 | Luminance defined as black. |
| white_point | float | 1 | 0..1 | Luminance defined as white. |

## Presets

| Preset | Description |
| --- | --- |
| neutralize_blue_shadows | Removes a blue cast from shadows (shadows_unbalance #7080ff). |
| neutralize_warm_highlights | Removes a warm cast from highlights with pinning 20. |
| cool_shadows_warm_highlights | Blue shadows, warm highlights via RGB sliders, pinning 25. |
| pinned_green_cast | Midtone green cast (#80ff80) removed with pinning 60 and blend 25%. |
| view_curves | View Correction B to W with a red midtone pull. |
| view_stair | View Correction Stair with blue shadows and red midtones. |
| points_midtones | Black point 0.1, white point 0.9, midtone RGB push. |

## Defaults and differences from After Effects

- Adobe does not publish defaults, ranges, picker colors or formulas. NinoCut defaults are neutral: unbalance pickers `#808080`, RGB sliders 0, pinning 0 (documented), blend 0, view Final Result, black point 0, white point 1.
- Zones are weighted by Rec.709 luma with smoothstep interpolation; Adobe only says values between the three lightness references are interpolated.
- The picker-to-slider link (`pull = 2*(U-0.5)`, opposite sign) and the zero-luma projection of the picker contribution are NinoCut choices that satisfy the documented "removes the picked color while preserving lightness" and "linked, opposite directions" behavior.
- Pinning uses a symmetric smoothstep fade of width `0.5*pinning` at both ends so black and white stay pinned.
- View layouts, diagnostic colors and the 8-step stair are NinoCut choices built from the manual's description of the two view modes; they are opaque display aids, not color corrections.
- After Effects names CC Color Neutralizer among its 32-bpc effects; NinoCut computes in floats and outputs RGBA8.

## Build and test

```powershell
& 'D:\fx\ninocut-sdk-v1.5.1\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\cc_color_neutralizer' --check --json
& 'D:\fx\ninocut-sdk-v1.5.1\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\cc_color_neutralizer' --json
```

Built for NinoCut plugin SDK 1.5.1 (manifest `ninocut.plugin/v3`, DSL v3, ABI `ninocut.effect/v2`).

## License

MIT.
