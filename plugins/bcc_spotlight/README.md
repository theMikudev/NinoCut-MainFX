# BCC Spotlight

NinoCut MainFX effect `com.themikudev.mainfx.bcc_spotlight` — a clean-room remake of the documented Boris FX Continuum 2027 effect **BCC Spotlight** (category BCC Lights), implemented only from public research notes and published control descriptions. No Boris FX source code, binaries, LUTs or presets were used.

## Behavior

Produces a realistic spotlight aimed across the image plane. On-screen points place the light (**Light Source**) and aim it (**Target**); **Light Elevation**, **Light Cone Width**, **Center Falloff** and **Edge Falloff** shape the lit pool. **Intensity**, **Light Color**, **Ambient Light**, **Ambient Follow** and directional **Edges** controls (Luma/Alpha/RGB edge light with Edge Color Mode) refine the look. An optional **Gel-Matte** input colors or masks the light, and **Apply Mode/Mix**, **Shadow Transparent**, **View Edges Only** and **Mix With Original** finish the composite.

### Documented controls (research basis)

The official Continuum documentation page lists 40 controls/notes in 3 groups: **Light** — Light Source, Target, Displace Light, Light Elevation, Light Cone Width, Intensity, Light Color, Ambient Light, Ambient Follow, Center Falloff, Edge Falloff; **Edges Group** — Edges From, Edge Intensity, Edge Threshold, Edge Pre Blur, Edge Post Blur, Post Blur Quality, View Edges Only, Edge Color, Edge Color Mode (Ignore, Mix, Prefer); **Common Group** — Apply Mode, Apply Mix, Shadow Transparent, Gel-Matte Layer, Gel-Matte (Gel, Matte, Luma Gel, Luma Matte, None), Best Quality Gel, Light Apply Layer; plus GPU Rendering. Ranges, defaults and formulas are not published in the consulted docs, so the clean-room choices below are exact for this plugin. Host layer pickers (Gel-Matte Layer, Light Apply Layer) are not implemented; the optional `gel_matte` input covers the Gel-Matte layer.

### Clean-room formulas and defaults

1. **Cone rig**: `S = (light_source + displace_light) * (W, H)`, `T = (target + displace_light) * (W, H)`, `d = max(|T - S|, 1)` px. Light height `H = d * (0.05 + 1.55 * LightElevation/100)`. Axis `a = normalize(T - S, -H)`; pixel ray `v = normalize((x, y) - S, -H)`; `cos = v·a`.
2. **Cone + penumbra**: `half = radians(LightConeWidth)/2`, `cout = cos(half)`, `cin = cos(half * (1 - EdgeFalloff/100))`. Outside `cos <= cout` the pool is 0; for `cos >= cin` it is 1; between them `smoothstep((cos - cout)/(cin - cout))`.
3. **Center Falloff**: angular coordinate `t = acos(cos)/half` in 0..1. For `c = CenterFalloff/100 > 0`: `center = (1 - t)^(2.2 c)` (flat at c→0, hot center for large c). For `c < 0`: `center = 1 - (-c) * (1 - smoothstep(0.25, 0.85, t))` (dark center, ring-shaped pool at c = -1).
4. **Light**: geometry `g = cone * center`; `L = LightColor.rgb * LightColor.a * Intensity/100 * g`.
5. **Edges** (`sp_edge` pass): channel picker Luma (straight Rec.709 luma × alpha), Alpha, Red, Green, Blue. Gradient magnitude with spacing `step = 1 + EdgePreBlur` px: `mag = hypot(gx, gy) * 2/(1 + step)`; `e = clamp((mag - EdgeThreshold/100*0.5) * 4, 0, 1)`. Edge Post Blur applies a separable 5-tap Gaussian (`exp(-0.5 k²)`, offsets `k*EdgePostBlur/2`) in `sp_eb_h` / `sp_eb_v`; both passes are skipped when sigma <= 0.25 px.
6. **Edge light**: `E = edge * EdgeIntensity/100 * g` gated by the pool geometry. Color per **Edge Color Mode**: Ignore → Light Color; Mix → `0.5*(EdgeColor + LightColor)`; Prefer → `mix(LightColor, EdgeColor, edge)`.
7. **Gel-Matte** (optional `gel_matte` input, nearest sample): Gel multiplies light RGB by straight layer RGB; Matte by alpha; Luma Gel by straight luminance; Luma Matte by luminance × alpha. Without the input every mode is identity.
8. **Ambient**: `base = srcStraight * AmbientLight/100 * (1 - AmbientFollow/100 * cov)` where `cov = clamp(g * Intensity/100, 0, 1)`; at Ambient Follow 100 the light color replaces the ambient source inside the pool.
9. **Composite**: `F = base + L`; Apply Mode blends F over `base` (Normal F, Multiply, Screen, Overlay, Add, Soft Light) and is mixed with Normal by Apply Mix/100. Mix With Original blends the result back to the straight source color.
10. **Shadow Transparent**: `outA = srcA * clamp(max(L.r, L.g, L.b), 0, 1)`; otherwise `outA = srcA`. RGB is straight through steps 1–9 and premultiplied by `outA`.
11. **View Edges Only**: outputs the post-blurred edge map as grayscale premultiplied by source alpha.

`Post Blur Quality`, `Best Quality Gel` and `GPU Rendering` are parity-only enums. Motion tracking, PixelChooser mashing and Compare Mode are host-level Continuum features and are not implemented; animate the point parameters with keyframes instead.

## Parameters

| Name | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- |
| light_source | vec2 | [0.5, 0.15] | normalized | Light |
| target | vec2 | [0.5, 0.58] | normalized | Light |
| displace_light | vec2 | [0.0, 0.0] | normalized offset | Light |
| light_elevation | float | 50 | 0..100 (%) | Light |
| light_cone_width | float | 55 | 5..170 (deg) | Light |
| intensity | float | 110 | 0..400 (%) | Light |
| light_color | color | "#ffffff" | color | Light |
| ambient_light | float | 100 | 0..200 (%) | Light |
| ambient_follow | float | 0 | 0..100 (%) | Light |
| center_falloff | float | 0 | -100..100 (%) | Light |
| edge_falloff | float | 35 | 0..100 (%) | Light |
| edges_from | enum | "Luma" | Luma, Alpha, Red, Green, Blue | Edges |
| edge_intensity | float | 0 | 0..300 (%) | Edges |
| edge_threshold | float | 10 | 0..100 (%) | Edges |
| edge_pre_blur | float | 0 | 0..20 (px) | Edges |
| edge_post_blur | float | 2 | 0..64 (px) | Edges |
| post_blur_quality | enum | "Gaussian Medium" | Pyramid, Pyramid Smoother, Gaussian Low, Gaussian Medium, Gaussian High, Gaussian Higher, Gaussian Highest | Edges |
| view_edges_only | bool | false | bool | Edges |
| edge_color | color | "#ffffff" | color | Edges |
| edge_color_mode | enum | "Mix" | Ignore, Mix, Prefer | Edges |
| apply_mode | enum | "Normal" | Normal, Multiply, Screen, Overlay, Add, Soft Light | Common |
| apply_mix | float | 100 | 0..100 (%) | Common |
| shadow_transparent | bool | false | bool | Common |
| gel_matte | enum | "None" | None, Gel, Matte, Luma Gel, Luma Matte | Common |
| best_quality_gel | bool | true | bool | Common |
| mix_with_original | float | 0 | 0..100 (%) | Common |
| gpu_rendering | enum | "Default" | Default, 16 Bit Float, 32 Bit Float, Disabled | Common |

Optional input: `gel_matte` (role matte) — Gel-Matte layer for `gel_matte` modes. All defaults/ranges are clean-room choices.

## Alpha

Input/output are premultiplied RGBA8. RGB is processed straight and re-premultiplied by the output alpha (source alpha, or source alpha × light level with Shadow Transparent). Luma for edges/gels uses straight RGB; the Luma edge channel is multiplied by alpha as documented.

## Performance and limits

Four passes: edge map (16 bilinear taps), horizontal and vertical 5-tap edge post blur (each skipped when Edge Post Blur <= 0.5 px → sigma <= 0.25), and a closed-form spotlight shader (0 taps, or 4 gel samples when `gel_matte` is active and available). Output RGBA8 at source dimensions. Fuel stays well below the per-frame budget at HD/UHD; deterministic per pixel and frame. Geometry, light, falloff and edge parameters are animatable for moving lights and sweeps.

## Approximations

- The 3D cone rig, elevation height law, center-falloff curves, edge detector gating and gel semantics are clean-room models; the real BCC Spotlight kernel is undocumented and results are not pixel-identical to Boris FX Continuum.
- Ambient Follow uses geometric coverage scaled by Intensity rather than the exact light spectrum.
- Gel/Matte/Luma Gel/Luma Matte, Apply Mix and Shadow Transparent follow the documented descriptions but exact blend equations are clean-room interpretations.
- `Light Apply Layer` and host Gel-Matte layer pickers are not implemented.

## Presets

`classic_spot`, `tight_beam`, `soft_pool`, `ring_spot`, `warm_tungsten`, `cool_edge_light`, `shadow_pool`, `luma_gel_spot`.

## Build

`Build.exe --dir plugins\bcc_spotlight --check --json` then `Build.exe --dir plugins\bcc_spotlight --out <path>\plugin.wasm --no-package --json`.

License MIT. Original NinoCut DSL v3 shader; clean-room from public documentation only.
