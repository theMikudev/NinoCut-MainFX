# BCC Reverse Spotlight

NinoCut MainFX effect `com.themikudev.mainfx.bcc_reverse_spotlight` — a clean-room remake of the documented Boris FX Continuum 2027 effect **BCC Reverse Spotlight** (category BCC Lights), implemented only from public research notes and published control descriptions. No Boris FX source code, binaries, LUTs or presets were used.

## Behavior

Creates a spotlight over a specified region: the **Near Corner** and **Far Corner** points describe the lit region, and the effect derives the Light Source, Target and Cone Width from that region. **Light Elevation** and **Light Squeeze** shape the pool (elliptical, circular or narrowed and weaker), **Center Falloff** / **Edge Falloff** shape its interior and edge, and **Intensity**, **Light Color**, **Ambient Light**, **Ambient Follow** and directional **Edges** controls refine the result. An optional **Gel-Matte** input colors or masks the light, and **Apply Mode/Mix**, **Shadow Transparent**, **View Edges Only** and **Mix With Original** finish the composite.

### Documented controls (research basis)

The official Continuum documentation page lists 40 controls/notes in 3 groups: **Light/Region** — Near Corner, Far Corner, Displace Light, Light Elevation, Light Squeeze, Intensity, Light Color, Ambient Light, Ambient Follow, Center Falloff, Edge Falloff; **Edges Group** — Edges From, Edge Intensity, Edge Threshold, Edge Pre Blur, Edge Post Blur, Post Blur Quality, View Edges Only, Edge Color, Edge Color Mode (Ignore, Mix, Prefer); **Common Group** — Apply Mode, Apply Mix, Shadow Transparent, Gel-Matte Layer, Gel-Matte (Gel, Matte, Luma Gel, Luma Matte, None), Best Quality Gel, Light Apply Layer; plus GPU Rendering. Ranges, defaults and formulas are not published in the consulted docs, so the clean-room choices below are exact for this plugin. The host Gel-Matte Layer and Light Apply Layer pickers are not implemented; the optional `gel_matte` input covers the Gel-Matte layer.

### Clean-room formulas and defaults

1. **Region rig** (normalized corners + `displace_light`, scaled to pixels): `N = near_corner`, `F = far_corner`, `d = max(|F - N|, 1)` px, `u = (F - N)/d`, half-diameter `R = d/2`, midpoint `M = (N + F)/2`.
2. **Derived light**: height `H = d * (0.05 + 1.95 * LightElevation/100)`. `o = (1 - LightSqueeze/100) * R * 3` moves the light source horizontally behind Near Corner along `-u`; at Light Squeeze 100, `o = 0` and the source sits directly above M (circular pool). Source `S = (M - u*o, H)`, target `T = M` on the plane z = 0.
3. **Derived cone**: axis `a = normalize(T - S)`; the half-angle is chosen so the cone boundary passes through Far Corner: `cos(half) = (o(o + R) + H²) / (sqrt(o² + H²) * sqrt((o + R)² + H²))`. A pixel at `P = (x, y, 0)` gets `cos = v·a` with `v = normalize(P - S)`.
4. **Attenuation**: moving the source away behind Near Corner weakens the light: `atten = H² / (o² + H²)` (1 at Light Squeeze 100). Geometry `g = cone * center * atten`.
5. **Cone + penumbra**: `cout = cos(half)`, `cin = cos(half * (1 - EdgeFalloff/100))`; 0 outside `cos <= cout`, 1 inside `cos >= cin`, `smoothstep((cos - cout)/(cin - cout))` between.
6. **Center Falloff**: `t = acos(cos)/half` in 0..1. For `c = CenterFalloff/100 > 0`: `center = (1 - t)^(2.2 c)`. For `c < 0`: `center = 1 - (-c) * (1 - smoothstep(0.25, 0.85, t))` (dark center, ring at c = -1).
7. **Light**: `L = LightColor.rgb * LightColor.a * Intensity/100 * g`.
8. **Edges** (`rv_edge` pass): channel picker Luma (straight Rec.709 luma × alpha), Alpha, Red, Green, Blue; gradient magnitude with spacing `1 + EdgePreBlur`: `mag = hypot(gx, gy) * 2/(1 + step)`; `e = clamp((mag - EdgeThreshold/100*0.5) * 4, 0, 1)`. Edge Post Blur: separable 5-tap Gaussian (`exp(-0.5 k²)`, offsets `k*EdgePostBlur/2`) in `rv_eb_h`/`rv_eb_v`, skipped when sigma <= 0.25 px. Edge light `E = edge * EdgeIntensity/100 * g`, colored per Edge Color Mode: Ignore → Light Color; Mix → `0.5*(EdgeColor + LightColor)`; Prefer → `mix(LightColor, EdgeColor, edge)`.
9. **Gel-Matte** (optional `gel_matte` input, nearest sample): Gel multiplies light RGB by straight layer RGB; Matte by alpha; Luma Gel by straight luminance; Luma Matte by luminance × alpha. Identity when the input is unavailable.
10. **Ambient**: `base = srcStraight * AmbientLight/100 * (1 - AmbientFollow/100 * cov)`, `cov = clamp(g * Intensity/100, 0, 1)`; Ambient Follow 100 lets the light color replace the ambient source inside the lit region.
11. **Composite**: `F = base + L`; Apply Mode blends F over base (Normal F, Multiply, Screen, Overlay, Add, Soft Light) mixed with Normal by Apply Mix/100; Mix With Original blends back to straight source color.
12. **Shadow Transparent**: `outA = srcA * clamp(max(L.r, L.g, L.b), 0, 1)`; otherwise `outA = srcA`. RGB is straight through steps 1–11 and premultiplied by outA.
13. **View Edges Only**: outputs the post-blurred edge map as grayscale premultiplied by source alpha.

`Post Blur Quality`, `Best Quality Gel` and `GPU Rendering` are parity-only enums. Motion tracking, PixelChooser masking and Compare Mode are host-level Continuum features and are not implemented; animate the corner points with keyframes instead.

## Parameters

| Name | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- |
| near_corner | vec2 | [0.42, 0.32] | normalized | Region |
| far_corner | vec2 | [0.58, 0.72] | normalized | Region |
| displace_light | vec2 | [0.0, 0.0] | normalized offset | Region |
| light_elevation | float | 50 | 0..100 (%) | Region |
| light_squeeze | float | 100 | 0..100 (%) | Region |
| intensity | float | 120 | 0..400 (%) | Light |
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

Input/output are premultiplied RGBA8. RGB is processed straight and re-premultiplied by the output alpha (source alpha, or source alpha × light level with Shadow Transparent). Luma uses straight RGB; the Luma edge channel is multiplied by alpha as documented.

## Performance and limits

Four passes: edge map (16 bilinear taps), horizontal and vertical 5-tap edge post blur (skipped when Edge Post Blur <= 0.5 px → sigma <= 0.25), and a closed-form shader (0 taps, or 4 gel samples when `gel_matte` is active and available). Output RGBA8 at source dimensions. Fuel stays well below the per-frame budget at HD/UHD; deterministic per pixel and frame. Corners, elevation, squeeze and light parameters are animatable for region-driven light moves.

## Approximations

- Deriving the 3D cone from the Near/Far corners, the elevation height law, squeeze attenuation, center-falloff curves, edge gating and gel semantics are clean-room models; the real BCC Reverse Spotlight kernel is undocumented and results are not pixel-identical to Boris FX Continuum.
- The cone boundary is anchored exactly at Far Corner along the Near→Far axis; the near boundary is the resulting conic intersection near Near Corner rather than an exact second constraint.
- Ambient Follow uses geometric coverage scaled by Intensity.
- `Light Apply Layer` and host Gel-Matte layer pickers are not implemented.

## Presets

`classic_region`, `soft_ellipse`, `circle_pool`, `ring_region`, `warm_region`, `cool_edge_text`, `transparent_region`, `luma_gel_region`.

## Build

`Build.exe --dir plugins\bcc_reverse_spotlight --check --json` then `Build.exe --dir plugins\bcc_reverse_spotlight --out <path>\plugin.wasm --no-package --json`.

License MIT. Original NinoCut DSL v3 shader; clean-room from public documentation only.
