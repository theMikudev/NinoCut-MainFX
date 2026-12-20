# BCC Rays Radiant Edges

NinoCut MainFX effect `com.themikudev.mainfx.bcc_rays_radiant_edges` — a clean-room remake of the documented Boris FX Continuum 2027 effect **BCC Rays Radiant Edges** (category BCC Lights), implemented only from public research notes and published control descriptions. No Boris FX source code, binaries, LUTs or presets were used.

## Behavior

Generates light from the edges of the image. **Edges From** (Luma, Red, Green, Blue, Alpha) selects the edge channel; **Edge Intensity**, **Smooth Details**, **Bloom** and **Reduce Grit** build and soften the edge map. **Light Source**, **Intensity**, **Ray Length**, **Ray Style** (Detailed / Fat), **Look**, **Extend Rays**, **Contract Rays** and **Holdout Radius** radiate the bloomed edges as puffy rays. **Edge Color**, **Light over Edges**, **Color** modes (Colorize with **Gradient** / **Color Preset**, Image, Light Matte, Inverse Light Matte, Alpha, View Source), **Apply Mode** (including None = rays only), thresholds/opacities, **Mix With Original** and procedural **Texture** controls finish the look.

### Documented controls (research basis)

The official Continuum documentation page lists 59 controls/notes in 4 groups: **Edges & Rays** — Edges From (Luma, Red, Green, Blue × alpha, Alpha, PixelChooser), Edge Intensity, Smooth Details, Bloom, Reduce Grit, Light over Edges, Edge Color, Light Source, Intensity, Ray Length, Ray Style (Detailed, Fat), Look; **Custom Look Group** — Extend Rays, Contract Rays, Holdout Radius, Color (Colorize, Image, Light Matte, Inverse Light Matte, Alpha, View Source), Color Source, Color Preset, Gradient, Apply Mode; **Composite Group** — Source Threshold, Light Threshold, Source Opacity, Light Opacity, Reduce Flicker (Off, 1-2-1, 2-3-2, 1-1-1), Mix With Original; **Texture Group** — Texture Intensity, Stringiness, String Softness, String Seed, String Morph Rate, Shimmer Intensity, Shimmer Detail, Shimmer Rotate, Shimmer Seed, Shimmer Morph Rate, Expand Source %; plus GPU Rendering. Ranges, defaults and formulas are not published in the consulted docs, so the clean-room choices below are exact for this plugin. Host PixelChooser / Color Source layer pickers are not implemented; the optional `color_source` input covers the Color Source layer.

### Clean-room formulas and defaults

1. **Edge pass** (`re_edge`): chosen channel (Luma = straight Rec.709 luma × alpha; Red/Green/Blue = raw premultiplied channel; Alpha = alpha). Step `d = 1 + SmoothDetails` px; central differences `gx = (c(x+d,y) - c(x-d,y))/2`, `gy = (c(x,y+d) - c(x,y-d))/2`; `mag = hypot(gx, gy) * 2/(1 + d)`. `e = clamp((mag * EdgeIntensity/100 - ReduceGrit/100*0.4) * 4, 0, 1)`.
2. **Bloom passes** (`re_bloom_h`, `re_bloom_v`): separable 5-tap Gaussian with weights `exp(-0.5 k²)` at offsets `k * Bloom/2` px; skipped (direct copy) when Bloom <= 0.5 px (sigma <= 0.25).
3. **Ray frame**: source `S = light_source * (W, H)`; pixel offset `(dx, dy)`, distance `d`, angle `θ = atan2(dy, dx)`; `maxR` = distance from S to the farthest corner. Holdout `s0 = clamp(max(holdout,0)/100 * maxR / reach, 0, 1)`; pixels inside the positive holdout circle get no rays (early out); negative Holdout raises `s0` toward the source (`max(s0, -holdout/100 * 0.6)`).
4. **Radial march**: `reach = max(d, holdoutPos + 1) * RayLength/100`. Detailed = 14 taps, spread 0.16 rad, exponent 2.4; Fat = 9 taps, spread 0.50 rad, exponent 1.30. Look: Soft (×0.55 exponent, ×1.25 spread), Bright (gain 1.5, ×0.8 exponent), Tight (×1.6 exponent, ×0.55 spread), Wide (×1.2 exponent, ×1.6 spread), Custom unchanged.
5. **Taps**: `f = (k + 0.5)/taps`; `s = mix(s0, 1, f^(1 + 2*Contract/100))`; golden-angle jitter `j = (fract(k*0.61803399 + 0.5) - 0.5)*2*spread`; `angle = θ + j*(1.25 - 0.75*s)`; sample position `S + (cos, sin)(angle) * reach * s * (1 + ExpandSource/100)`, sampling `re_bloom_v` bilinearly with clamp. Source Threshold is applied per sample (`(v - t)/(1 - t)`); weight `(1 - f)^exponent + 0.0001`; Extend Rays biases weight toward bright edges (`mix(1, 0.15 + 1.85*v, Extend/100)`). Light = weighted average × texture × look gain.
6. **Texture** (Texture Intensity > 0): String = angular striations `0.5 + 0.5 sin(θ*mix(26,3,Softness) + seed*5 + 4*noise + morph)`; Shimmer = rotated multi-frequency `noise2` over radius/angle; `tex = 1 + TextureIntensity/100 * (Stringiness/100*(String-0.5)*1.6 + ShimmerIntensity/100*(Shimmer-0.5)*1.4)`. Morph rates use `time` in seconds.
7. **Light level**: `lval = clamp(max(light - LightThreshold/100, 0) * Intensity/100 * LightOpacity/100, 0, 8)`; coverage `cov = clamp(lval, 0, 1)`.
8. **Edge light color**: `EdgeColor.rgb * EdgeColor.a` tints the light in every composite color mode and colors the direct edge layer. Colorize uses Gradient sampled at `clamp(lval, 0, 1)` (or Color Preset palettes Warm Fire, Cool Ice, Gold, Magenta Dream, Emerald); Image uses the straight RGB of optional `color_source` (else source) at the pixel; Light Matte / Inverse Light Matte output opaque grayscale `cov` / `1 - cov`; View Source outputs the chosen Edges From channel as premultiplied grayscale; Alpha grows/composites output alpha by `cov`.
9. **Light over Edges**: when enabled the direct bloomed edge map (`re_bloom_v` at the current pixel) is tinted by Edge Color and added at 0.75 × under the rays: `base += EdgeTint * edge * 0.75` for normal modes, and in Apply Mode None output = rays + EdgeTint*edge*0.75 with alpha `max(edge, cov)` ("In Front").
10. **Composite**: normal modes: `base = srcStraight * SourceOpacity/100` (+ direct edge layer), `F = base + light`; Apply Mode blends F over base (Normal F, Multiply, Screen, Overlay, Add, Soft Light); Mix With Original blends toward straight source. Apply Mode None shows only rays (and direct edges with Light over Edges), with Mix With Original blending back to source. RGB is premultiplied by output alpha and clamped.

`Reduce Flicker` and `GPU Rendering` are parity-only enums.

## Parameters

| Name | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- |
| edges_from | enum | "Luma" | Luma, Red, Green, Blue, Alpha | Edges & Rays |
| edge_intensity | float | 150 | 0..400 (%) | Edges & Rays |
| smooth_details | float | 1 | 0..16 (px) | Edges & Rays |
| bloom | float | 6 | 0..32 (px) | Edges & Rays |
| reduce_grit | float | 10 | 0..100 (%) | Edges & Rays |
| light_over_edges | bool | true | bool | Edges & Rays |
| edge_color | color | "#ffffff" | color | Edges & Rays |
| light_source | vec2 | [0.5, 0.45] | normalized | Edges & Rays |
| intensity | float | 160 | 0..400 (%) | Edges & Rays |
| ray_length | float | 150 | 10..400 (%) | Edges & Rays |
| ray_style | enum | "Detailed" | Detailed, Fat | Edges & Rays |
| look | enum | "Custom" | Custom, Soft, Bright, Tight, Wide | Edges & Rays |
| extend_rays | float | 0 | 0..100 (%) | Custom Look |
| contract_rays | float | 0 | 0..100 (%) | Custom Look |
| holdout_radius | float | 0 | -100..100 (%) | Custom Look |
| color | enum | "Colorize" | Colorize, Image, Light Matte, Inverse Light Matte, Alpha, View Source | Custom Look |
| gradient | gradient | blue → cyan → white | 3 stops | Custom Look |
| color_preset | enum | "Custom" | Custom, Warm Fire, Cool Ice, Gold, Magenta Dream, Emerald | Custom Look |
| apply_mode | enum | "Normal" | None, Normal, Multiply, Screen, Overlay, Add, Soft Light | Custom Look |
| source_threshold | float | 0 | 0..100 (%) | Composite |
| light_threshold | float | 0 | 0..100 (%) | Composite |
| source_opacity | float | 100 | 0..200 (%) | Composite |
| light_opacity | float | 100 | 0..200 (%) | Composite |
| reduce_flicker | enum | "Off" | Off, 1-2-1, 2-3-2, 1-1-1 | Composite |
| mix_with_original | float | 0 | 0..100 (%) | Composite |
| texture_intensity | float | 100 | 0..400 (%) | Texture |
| stringiness | float | 20 | 0..100 (%) | Texture |
| string_softness | float | 35 | 0..100 (%) | Texture |
| string_seed | float | 5 | 0..999 | Texture |
| string_morph_rate | float | 0 | 0..4 (x) | Texture |
| shimmer_intensity | float | 15 | 0..100 (%) | Texture |
| shimmer_detail | float | 5 | 1..20 (x) | Texture |
| shimmer_rotate | float | 0 | -360..360 (deg) | Texture |
| shimmer_seed | float | 11 | 0..999 | Texture |
| shimmer_morph_rate | float | 0 | 0..4 (x) | Texture |
| expand_source | float | 0 | 0..100 (%) | Texture |
| gpu_rendering | enum | "Default" | Default, 16 Bit Float, 32 Bit Float, Disabled | Composite |

Optional input: `color_source` (role image) — Color Source layer for Color = Image. All defaults/ranges are clean-room choices.

## Alpha

Input/output are premultiplied RGBA8. RGB is processed straight and re-premultiplied. Source alpha is preserved except in Alpha mode (alpha grows with light coverage), Light Matte / Inverse Light Matte (opaque grayscale diagnostics), View Source (premultiplied grayscale) and Apply Mode None (alpha = coverage, or `max(edge, coverage)` with Light over Edges, blended toward source alpha by Mix With Original).

## Performance and limits

Four passes: `re_edge` (16 bilinear channel taps), `re_bloom_h` and `re_bloom_v` (at most 5 taps each, skipped when Bloom <= 0.5 px), and a single shader with early out when intensity × light opacity = 0, inside the positive holdout circle, or at zero distance; otherwise 9 (Fat) or 14 (Detailed) single-channel bilinear pass taps plus adaptive 2–3 noise evaluations. Output RGBA8, same dimensions. Deterministic per pixel/frame; Edges From, intensity, ray shaping, textures and presets are keyframeable.

## Approximations

- Edge detector, bloom, radial tap march, look biases, textures and palette ramps are clean-room models; the real BCC Rays Radiant Edges kernel is undocumented and results are not pixel-identical to Boris FX Continuum.
- Smooth Details widens gradient spacing rather than performing a true pre-blur; Reduce Grit is modeled as an edge-magnitude floor.
- Light over Edges is interpreted as adding the tinted bloomed edge map under the rays and mapping Apply Mode None to "In Front".
- PixelChooser, Motion Tracker, `Reduce Flicker` and `GPU Rendering` are not implemented (parity-only enums where applicable).

## Presets

`radiant_blue`, `neon_edges`, `soft_bloom_edges`, `text_alpha_glow`, `gritty_comic`, `image_edge_colors`, `light_only_edges`, `edge_matte`.

## Build

`Build.exe --dir plugins\bcc_rays_radiant_edges --check --json` then `Build.exe --dir plugins\bcc_rays_radiant_edges --out <path>\plugin.wasm --no-package --json`.

License MIT. Original NinoCut DSL v3 shader; clean-room from public documentation only.
