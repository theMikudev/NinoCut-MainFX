# BCC Rays Puffy

NinoCut MainFX effect `com.themikudev.mainfx.bcc_rays_puffy` — a clean-room remake of the documented Boris FX Continuum 2027 effect **BCC Rays Puffy** (category BCC Lights), implemented only from public research notes and published control descriptions. No Boris FX source code, binaries, LUTs or presets were used.

## Behavior

Generates light spreading radially from a **Light Source** point for a soft, puffy look. The light is taken from a selected channel of the source image (**Light From**: Luma, RGB, inverse, unmultiplied, alpha and edge variants). **Ray Length**, **Ray Style** (Detailed / Fat), **Look**, **Extend Rays**, **Contract Rays**, **Holdout Radius**, **Color** modes (Colorize with **Gradient** / **Color Preset**, Image via optional **Color Source**, Light Matte, Inverse Light Matte, Alpha, View Source), **Apply Mode**, thresholds/opacities, **Mix With Original** and procedural **Texture** controls (Stringiness, Shimmer, Expand Source) shape the result.

### Documented controls (research basis)

The official Continuum documentation page lists 53 controls/notes in 5 groups: **Light/Rays** — Light Source, Intensity, Ray Length, Ray Style (Detailed, Fat), Look; **Custom Look Group** — Extend Rays, Contract Rays, Holdout Radius, Color (Colorize, Image, Light Matte, Inverse Light Matte, Alpha, View Source), Color Source, Color Preset, Gradient, Apply Mode; **Composite Group** — Source Threshold, Light Threshold, Source Opacity, Light Opacity, Reduce Flicker (Off, 1-2-1, 2-3-2, 1-1-1), Mix With Original, Light From (Luma/Red/Green/Blue, Luma Inverse, Unmultiplied Luma and Alpha, Luma/Alpha Cartoon Edges, Luma/Alpha Edges), PixelChooser; **Texture Group** — Texture Intensity, Stringiness, String Softness, String Seed, String Morph Rate, Shimmer Intensity, Shimmer Detail, Shimmer Rotate, Shimmer Seed, Shimmer Morph Rate, Expand Source %; plus GPU Rendering. Ranges, defaults and formulas are not published in the consulted docs, so the clean-room choices below are exact for this plugin. Motion Tracker / PixelChooser / Color Source layer pickers are host features; the optional `color_source` input covers the Color Source layer.

### Clean-room formulas and defaults

1. **Channel map** (`rp_chmap` pass, nearest samples): Luma = straight Rec.709 luma × alpha; Red/Green/Blue = raw (straight × alpha) channel; Luma Inverse = (1 - straight luma) × alpha; Unmultiplied Luma = straight luma; Alpha = alpha; Luma Edges / Alpha Edges = forward-difference gradient magnitude `hypot(c(x+1,y) - c, c(x,y+1) - c)` clamped 0..1. Luma/Alpha Cartoon Edges and Unmultiplied Alpha are approximated by the Luma/Alpha Edge entries.
2. **Ray frame**: source `S = light_source * (W, H)`; pixel offset `(dx, dy)`, distance `d`, angle `θ = atan2(dy, dx)`. `maxR` = distance from S to the farthest image corner.
3. **Holdout**: `s0 = clamp(max(holdout, 0)/100 * maxR / reach, 0, 1)`; pixels with `d <= holdoutPos` receive no light (early out). Negative Holdout pulls the start `s0` closer to the source (`s0 = max(s0, -holdout/100 * 0.6)`).
4. **Radial march** (skipped when intensity × light opacity = 0 or d = 0): `reach = max(d, holdoutPos + 1) * RayLength/100`. Ray Style: Detailed = 12 taps, angular spread 0.20 rad, weight exponent 2.2; Fat = 8 taps, spread 0.55 rad, exponent 1.25. Look: Soft (×0.55 exponent, ×1.25 spread), Bright (gain 1.5, ×0.8 exponent), Tight (×1.6 exponent, ×0.55 spread), Wide (×1.2 exponent, ×1.6 spread), Custom = unchanged. Also `RayLength` scales the reach.
5. **Taps**: for k = 0..taps-1, `f = (k + 0.5)/taps`, `s = mix(s0, 1, f^(1 + 2*Contract/100))` (Contract remaps sampling toward the source). Golden-angle jitter `j = (fract(k*0.61803399 + 0.5) - 0.5) * 2 * spread`, `angle = θ + j*(1.25 - 0.75*s)` widens toward the source for the puffy spread. Sample position `S + (cos angle, sin angle) * reach * s * (1 + ExpandSource/100)` from `rp_chmap` (bilinear, clamp). Value `v` gets Source Threshold subtracted (`(v - t)/(1 - t)`). Weight `w = (1 - f)^exponent + 0.0001`; Extend Rays biases weight toward bright pixels: `w *= mix(1, 0.15 + 1.85*v, Extend/100)`. Light = weighted average × texture × look gain.
6. **Texture** (when Texture Intensity > 0): String = angular sine striations `0.5 + 0.5 sin(θ*k + seed*5 + 4*noise + morph)` with frequency `k = mix(26, 3, StringSoftness/100)`; Shimmer = rotated multi-frequency `noise2` over radius/angle; `tex = 1 + TextureIntensity/100 * (Stringiness/100*(String-0.5)*1.6 + ShimmerIntensity/100*(Shimmer-0.5)*1.4)`. Morph rates use `time` in seconds.
7. **Light level**: `lval = clamp(max(light - LightThreshold/100, 0) * Intensity/100 * LightOpacity/100, 0, 8)`, coverage `cov = clamp(lval, 0, 1)`.
8. **Color modes**: Colorize = Gradient sampled at `clamp(lval, 0, 1)` (or built-in Color Preset palettes Warm Fire, Cool Ice, Gold, Magenta Dream, Emerald) × lval. Image = straight RGB of optional `color_source` input (else source, nearest) × lval. Light Matte = opaque grayscale `cov`; Inverse Light Matte = `1 - cov`; Alpha = composite with `outA = srcA + cov*(1 - srcA)`; View Source = chosen Light From channel as premultiplied grayscale.
9. **Composite** (Colorize/Image/Alpha): `base = srcStraight * SourceOpacity/100`; `F = base + light`; Apply Mode blends F over base (Normal F, Multiply, Screen, Overlay, Add, Soft Light); Mix With Original blends the straight result back to the source straight color. RGB is premultiplied by output alpha and clamped.

`Reduce Flicker` and `GPU Rendering` are parity-only enums.

## Parameters

| Name | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- |
| light_source | vec2 | [0.5, 0.42] | normalized | Rays |
| intensity | float | 140 | 0..400 (%) | Rays |
| ray_length | float | 140 | 10..400 (%) | Rays |
| ray_style | enum | "Detailed" | Detailed, Fat | Rays |
| look | enum | "Custom" | Custom, Soft, Bright, Tight, Wide | Rays |
| extend_rays | float | 0 | 0..100 (%) | Custom Look |
| contract_rays | float | 0 | 0..100 (%) | Custom Look |
| holdout_radius | float | 0 | -100..100 (%) | Custom Look |
| color | enum | "Colorize" | Colorize, Image, Light Matte, Inverse Light Matte, Alpha, View Source | Custom Look |
| gradient | gradient | orange → warm white → white | 3 stops | Custom Look |
| color_preset | enum | "Custom" | Custom, Warm Fire, Cool Ice, Gold, Magenta Dream, Emerald | Custom Look |
| apply_mode | enum | "Normal" | Normal, Multiply, Screen, Overlay, Add, Soft Light | Custom Look |
| source_threshold | float | 0 | 0..100 (%) | Composite |
| light_threshold | float | 0 | 0..100 (%) | Composite |
| source_opacity | float | 100 | 0..200 (%) | Composite |
| light_opacity | float | 100 | 0..200 (%) | Composite |
| reduce_flicker | enum | "Off" | Off, 1-2-1, 2-3-2, 1-1-1 | Composite |
| mix_with_original | float | 0 | 0..100 (%) | Composite |
| light_from | enum | "Luma" | Luma, Red, Green, Blue, Luma Inverse, Unmultiplied Luma, Alpha, Luma Edges, Alpha Edges | Composite |
| texture_intensity | float | 100 | 0..400 (%) | Texture |
| stringiness | float | 25 | 0..100 (%) | Texture |
| string_softness | float | 40 | 0..100 (%) | Texture |
| string_seed | float | 7 | 0..999 | Texture |
| string_morph_rate | float | 0 | 0..4 (x) | Texture |
| shimmer_intensity | float | 15 | 0..100 (%) | Texture |
| shimmer_detail | float | 4 | 1..20 (x) | Texture |
| shimmer_rotate | float | 0 | -360..360 (deg) | Texture |
| shimmer_seed | float | 11 | 0..999 | Texture |
| shimmer_morph_rate | float | 0 | 0..4 (x) | Texture |
| expand_source | float | 0 | 0..100 (%) | Texture |
| gpu_rendering | enum | "Default" | Default, 16 Bit Float, 32 Bit Float, Disabled | Composite |

Optional input: `color_source` (role image) — Color Source layer for Color = Image. All defaults/ranges are clean-room choices.

## Alpha

Input/output are premultiplied RGBA8. RGB is processed straight and re-premultiplied. Source alpha is preserved except in Alpha mode (alpha grows with light coverage), Light Matte / Inverse Light Matte (opaque grayscale diagnostics) and View Source (grayscale premultiplied by source alpha).

## Performance and limits

Two passes: `rp_chmap` (1 tap for normal channels, 5 extra channel reads for edge channels) and a single shader with an early out when intensity × light opacity = 0, inside the positive holdout circle, or at zero distance; otherwise 8 (Fat) or 12 (Detailed) bilinear pass taps and 2–3 procedural noise evaluations per pixel. Output RGBA8, same dimensions. Fuel is bounded and deterministic per pixel/frame; Parameter animation includes Light Source, Intensity, Ray Length, Look, textures and color presets.

## Approximations

- The radial tap march, puffy golden-angle jitter, look biases, contract/extend/holdout laws and procedural string/shimmer textures are clean-room models; the real BCC Rays Puffy kernel is undocumented and results are not pixel-identical to Boris FX Continuum.
- Luma/Alpha Cartoon Edges, Unmultiplied Alpha and the host PixelChooser / Motion Tracker / Look presets are approximated by the nearest implemented modes.
- Gradient alpha multiplies the Colorize light; Color Preset palettes are clean-room two-segment ramps.
- `Reduce Flicker` and `GPU Rendering` are parity-only.

## Presets

`soft_puff`, `detailed_bloom`, `fat_gold`, `image_rays`, `stringy_shimmer`, `light_matte`, `cool_ice_rays`.

## Build

`Build.exe --dir plugins\bcc_rays_puffy --check --json` then `Build.exe --dir plugins\bcc_rays_puffy --out <path>\plugin.wasm --no-package --json`.

License MIT. Original NinoCut DSL v3 shader; clean-room from public documentation only.
