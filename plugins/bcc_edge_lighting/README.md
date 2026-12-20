# BCC Edge Lighting

NinoCut MainFX effect `com.themikudev.mainfx.bcc_edge_lighting` — a clean-room remake of the documented Boris FX Continuum 2027 effect **BCC Edge Lighting** (catalog `fx-bcc-bcc-lights-bcc-edge-lighting`, category BCC Lights), implemented only from public research notes and published control descriptions. No Boris FX source code, binaries, LUTs or presets were used.

## Behavior

Detects edges from pixel-to-pixel differences in a selected channel of the source (or an optional **Edge Layer** input), splits them into **highlight** and **shadow** edge maps according to Light Direction and Light Elevation, blurs each map with its own Post Blur, then applies a colored additive highlight light and a colored multiplicative shadow tint to the source, each with its own Apply Mode / Apply Mix. Diagnostic views expose the edge maps; Reduce Flicker smooths the edge maps vertically and Mix with Original blends back the source.

### Documented controls (research basis)

The official Continuum documentation page lists 44 controls/notes in 4 groups: **Effect controls** — Edge Layer, Edges From (Alpha, Luma, Red, Green, Blue), Light Direction, Light Elevation; **Highlights Group** — Highlight Intensity, Highlight Color, Highlight Post Blur, Apply Mode, Highlight Apply Mix, Background Follow; **Shadows Group** — Shadow Intensity, Shadow Color, Shadow Post Blur, Apply Mode, Shadow Apply Mix; **Common Group** — Pre Blur, Threshold, Edge Floor, Ambient Light, Post Blur Quality (Pyramid, Pyramid Smoother, Gaussian Low..Highest), Alpha From (Source, Highlight Edges, Source and Highlight, Highlight and Shadow, Full), View (Output, Highlights, Shadows, Both), Reduce Flicker (1-2-1, 2-3-2, 1-1-1, Off), Mix with Original; plus GPU Rendering. Ranges, defaults and formulas are not published in the consulted docs, so the clean-room choices below are exact for this plugin.

### Clean-room formulas and defaults

1. **Edge channel** (`Edges From`): index 0 Luma = Rec.709 luminance `0.2126*r + 0.7152*g + 0.0722*b` of **straight** RGB (premultiplied RGB divided by alpha), 1 Alpha = source alpha, 2/3/4 = raw Red/Green/Blue. The channel is sampled from the optional `edge_source` input when available ("Edge Layer"), otherwise from the source.
2. **Pre Blur & gradient** (`el_edge` pass): central differences with step `d = max(PreBlur, 1)` px: `gx = (ch(x+d,y) - ch(x-d,y)) * 0.5`, `gy = (ch(x,y+d) - ch(x,y-d)) * 0.5`, `mag = hypot(gx, gy)`. A larger Pre Blur widens the difference step (implicit smoothing).
3. **Threshold / Edge Floor**: `thr = Threshold/100 * 0.6`; `e0 = clamp((mag - thr) * 4, 0, 1)`; `floor = EdgeFloor/100`; `e = clamp((e0 - floor) / max(1 - floor, 0.001), 0, 1)`.
4. **Light Direction / Elevation**: `dot = gx*cos(dir) + gy*sin(dir)`; `dw = cos(elevation)`.
   - `highlight = clamp((max(dot, 0) * dw + mag * (1 - dw)) * e, 0, 1)`
   - `shadow = clamp((max(-dot, 0) * dw + mag * (1 - dw)) * e, 0, 1)`
   At Elevation 0 (grazing) the side facing the light receives highlights and the opposite side receives shadows; at 90 degrees both maps equal the undirected edge magnitude.
5. **Post Blur** (`el_blur_h`, `el_blur_v`): each edge map is blurred separately with a separable 5-tap Gaussian (weights `exp(-0.5*k^2)`, offsets `k * PostBlur/2` px, bilinear sampling); Highlight Post Blur applies to the highlight map, Shadow Post Blur to the shadow map. Radii <= 0.5 px are pass-through (early-out).
6. **Ambient & Background Follow**: `ambient = AmbientLight/100`; `base = src * ambient * (1 - BackgroundFollow/100 * highlight)`. Shadows are scaled by `1 - BackgroundFollow/100 * highlight` as well.
7. **Highlights**: additive colored light `L = highlightColor.rgb * highlightColor.a * highlight * HighlightIntensity/100`. Normal result `F = clamp(base + L, 0, 1)`. Mode result = apply-mode blend of F over `base`: Normal `F`, Multiply `base*F`, Screen `base + F - base*F`, Overlay, Add `min(base+F, 1)`, Soft Light `(1-2F)*base^2 + 2F*base`. Output = `mix(F, modeResult, HighlightApplyMix/100)`.
8. **Shadows**: multiplicative tint `T = highlightResult * mix(1, shadowColor.rgb, clamp(shadowEdge * (1 - BackgroundFollow * highlight) * ShadowIntensity/100, 0, 1))`. Normal result = T; mode result = the same Apply Mode blends applied between T (foreground) and the highlighted base (background); output = `mix(T, modeResult, ShadowApplyMix/100)`.
9. **Mix with Original**: `final = mix(Output, src, Mix/100)` on straight RGB (0 = full effect, 100 = original color).
10. **Alpha From**: Source = input alpha; Highlight Edges = highlight edge map; Source and Highlight = `sa + hi*(1-sa)`; Highlight and Shadow = `clamp(hi + sh, 0, 1)`; Full = 1. Output RGB is premultiplied by the chosen alpha.
11. **View**: Output = composite; Highlights / Shadows / Both = the (post-blurred, flicker-reduced) edge maps as grayscale premultiplied by source alpha (alpha = source alpha).
12. **Reduce Flicker**: clean-room single-frame vertical 3-tap smoothing of both edge maps applied before lighting: `1-2-1` weights 1:2:1, `2-3-2` weights 2:3:2, `1-1-1` weights 1:1:1, `Off` = no smoothing.

`Post Blur Quality` and `gpu_rendering` are parity-only enums: every option runs the same deterministic RGBA8 WASM path with the same 5-tap Gaussian. Mocha/Pixel Chooser masking and Compare Mode are host-level Continuum features and are not implemented.

## Parameters

| Name | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- |
| edges_from | enum | "Luma" | Luma, Alpha, Red, Green, Blue | Effect Controls |
| light_direction | float | 45 | -180..180 (deg) | Effect Controls |
| light_elevation | float | 25 | 0..90 (deg) | Effect Controls |
| highlight_intensity | float | 100 | 0..300 (%) | Highlights Group |
| highlight_color | color | "#ffffff" | color | Highlights Group |
| highlight_post_blur | float | 2 | 0..64 (px) | Highlights Group |
| highlight_apply_mode | enum | "Normal" | Normal, Multiply, Screen, Overlay, Add, Soft Light | Highlights Group |
| highlight_apply_mix | float | 100 | 0..100 (%) | Highlights Group |
| background_follow | float | 0 | 0..100 (%) | Highlights Group |
| shadow_intensity | float | 70 | 0..300 (%) | Shadows Group |
| shadow_color | color | "#000000" | color | Shadows Group |
| shadow_post_blur | float | 2 | 0..64 (px) | Shadows Group |
| shadow_apply_mode | enum | "Normal" | Normal, Multiply, Screen, Overlay, Add, Soft Light | Shadows Group |
| shadow_apply_mix | float | 100 | 0..100 (%) | Shadows Group |
| pre_blur | float | 0 | 0..20 (px) | Common Group |
| threshold | float | 8 | 0..100 (%) | Common Group |
| edge_floor | float | 0 | 0..100 (%) | Common Group |
| ambient_light | float | 100 | 0..200 (%) | Common Group |
| post_blur_quality | enum | "Gaussian Medium" | Pyramid, Pyramid Smoother, Gaussian Low, Gaussian Medium, Gaussian High, Gaussian Higher, Gaussian Highest | Common Group |
| alpha_from | enum | "Source" | Source, Highlight Edges, Source and Highlight, Highlight and Shadow, Full | Common Group |
| view | enum | "Output" | Output, Highlights, Shadows, Both | Common Group |
| reduce_flicker | enum | "Off" | Off, 1-2-1, 2-3-2, 1-1-1 | Common Group |
| mix_with_original | float | 0 | 0..100 (%) | Common Group |
| gpu_rendering | enum | "Default" | Default, 16 Bit Float, 32 Bit Float, Disabled | Common Group |

Optional input: `edge_source` (role image) — Edge Layer used to generate edges instead of the source.

All defaults and ranges are clean-room choices because the official documentation publishes no numeric defaults or ranges.

## Alpha

Input is premultiplied RGBA8. Straight RGB is recovered for processing and re-premultiplied by the selected Alpha From output alpha. With default Alpha From = Source, alpha is unchanged. Diagnostic views output grayscale premultiplied by source alpha.

## Performance and limits

Four passes (edge + horizontal blur + vertical blur + shader), output RGBA8, anamorphic output not used. `el_edge` performs 4 bilinear channel samples (plus one 4-component sample set for alpha only when Edges From = Alpha, where the picker short-circuits to the alpha value). Each blur pass performs at most 5 (+5) bilinear taps, skipped when the radius is <= 0.5 px. The shader adds 6 taps only when Reduce Flicker is not Off. Fuel stays well below the per-frame budget at HD/UHD; fully deterministic per pixel and frame.

## Approximations

- Edge detection is a clean-room central-difference gradient (not a Sobel/Pyramid/Gaussian pyramid family); Post Blur Quality only selects the descriptive enum and does not change the kernel.
- Reduce Flicker is documented as smoothing with the pixels above and below; here it is applied spatially to the edge maps in a single frame rather than temporally across frames.
- Apply Mode semantics (Normal = filtered result) and the multiplicative shadow model are clean-room interpretations; default colors, intensities, blurs and Light Elevation/Elevation response are clean-room choices, not pixel-identical to Boris FX Continuum.

## Presets

`classic_edge_light`, `molten_gold`, `neon_cyan_magenta`, `top_soft_light`, `graphic_threshold`, `graphic_screen_apply`, `highlights_view`.

## Build

`Build.exe --dir plugins\bcc_edge_lighting --check --json` then `Build.exe --dir plugins\bcc_edge_lighting --out <path>\plugin.wasm --no-package --json`.

License MIT. Original NinoCut DSL v3 shader; clean-room from public documentation only.
