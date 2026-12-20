# BCC Light Sweep

NinoCut MainFX effect `com.themikudev.mainfx.bcc_light_sweep` — a clean-room remake of the documented Boris FX Continuum 2027 effect **BCC Light Sweep** (category BCC Lights), implemented only from public research notes and published control descriptions. No Boris FX source code, binaries, LUTs or presets were used.

## Behavior

Produces a linear beam of light that moves across the image. The beam passes through **Light Center** along **Direction**, has a **Cone Width** with a flat **Center %** core and **Shape**-controlled falloff across the beam, and falls off along the beam beyond the center over **Falloff Distance**. Optional directional edge lighting (from Alpha, Luma or an RGB channel) is added inside the beam, an optional Gel-Matte input colors or masks the light, and the result supports Apply Mode/Apply Mix, Shadow Transparent and Mix with Original.

### Documented controls (research basis)

The official Continuum documentation page lists 32 controls/notes in 3 groups (the research table files the light controls under "Motion Tracker", edges under "Edges Group", common controls under "Common Group"): **Light** — Light Center, Direction, Falloff Distance, Cone Width, Center %, Shape, Intensity, Light Color, Ambient Light; **Edges Group** — Edges From, Edge Intensity, Edge Threshold, Edge Pre Blur, Edge Post Blur, Post Blur Quality, View Edges Only, Edge Color, Edge Color Mode (Ignore, Mix, Prefer); **Common Group** — Apply Mode, Apply Mix, Shadow Transparent, Gel-Matte Layer, Gel-Matte (Gel, Matte, Luma Gel (not available in Light Sweep), Luma Matte, None), Light Apply Layer; plus GPU Rendering. Ranges, defaults and formulas are not published in the consulted docs, so the clean-room choices below are exact for this plugin. "Light Apply Layer" and host layer pickers are host-level features and are not implemented (the effect is applied to its source; the optional `gel_matte` input covers the Gel-Matte layer).

### Clean-room formulas and defaults

1. **Beam frame**: `u = (cos dir, sin dir)`, `n = (-u.y, u.x)`; pixel offset from center `p = (x - cx*width, y - cy*height)`. Across distance `dPerp = |p·n|`, along distance `dAxis = p·u`.
2. **Cone profile**: `halfW = ConeWidth/2`; `core = Center%/100 * halfW` (the center `Center%` of the cone width is fully lit). `dPerp <= core` → `profile = 1`; `core < dPerp < halfW` → `t = (dPerp - core)/(halfW - core)`, `profile = (1 - t)^(1 + 5*Shape/100)`; beyond halfW → 0. Shape 0 gives linear falloff, 100 gives a `(1-t)^6` hard-edged beam.
3. **Falloff Distance**: `af = 1 - smoothstep(0, 1, clamp(dAxis / FalloffDistance, 0, 1))` — full strength up to the center plane, smooth decay to zero over Falloff Distance pixels after the beam passes the center. `beam = profile * af`.
4. **Light**: `L = lightColor.rgb * lightColor.a * Intensity/100 * beam`.
5. **Directional edges** (`ls_edge` pass): from channel `Edges From` (Luma = Rec.709 of straight RGB, Alpha = alpha, Red/Green/Blue = raw channel), central differences with step `d = max(Edge Pre Blur, 1)` px along the **beam direction only**: `dot = gx*cos(dir) + gy*sin(dir)`; `e = clamp((dot - EdgeThreshold/100*0.6) * 4, 0, 1)`. Edge Post Blur applies a separable 5-tap Gaussian (`exp(-0.5k^2)`, offsets `k*EdgePostBlur/2` px) in `ls_eb_h` / `ls_eb_v`.
6. **Edge light**: `E = edge * EdgeIntensity/100 * beam` (gated by the beam). Color according to **Edge Color Mode**: Ignore → Edge light uses Light Color; Mix → `0.5*(EdgeColor + LightColor)`; Prefer → `mix(LightColor, EdgeColor, edge)`. Total light = beam light + edge color × E.
7. **Gel-Matte** (optional `gel_matte` input, nearest sample): `None` = identity; `Gel` multiplies light RGB by the layer's straight RGB color; `Matte` multiplies by layer alpha; `Luma Matte` multiplies by straight luminance × alpha. If the input is unavailable all modes are identity. Luma Gel is documented as unavailable for Light Sweep.
8. **Ambient Light**: `base = src * AmbientLight/100` (100 = unchanged, 0 = black base, 200 = double).
9. **Composite**: Normal result `F = base + light`. Apply Mode blends F over base: Normal `F`, Multiply `base*F`, Screen `base + F - base*F`, Overlay, Add `min(base+F, 1)`, Soft Light `(1-2F)*base² + 2F*base`; output = `mix(F, modeResult, ApplyMix/100)`, clamped 0..1.
10. **Shadow Transparent**: when enabled, `outA = srcA * clamp(max(light.r, light.g, light.b), 0, 1)`; otherwise `outA = srcA`. RGB is straight through steps 1–9 and premultiplied by `outA`.
11. **View Edges Only**: outputs the post-blurred directional edge map as grayscale premultiplied by source alpha (ignores beam, light and mix controls).
12. **Mix with Original** (0..100, default 0): `final = mix(result, src, Mix/100)` on straight RGB.

`Post Blur Quality` and `gpu_rendering` are parity-only enums. Mocha/Pixel Chooser masking, motion tracking and Compare Mode are host-level Continuum features and are not implemented; animate `light_center` keyframes instead.

## Parameters

| Name | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- |
| light_center | vec2 | [0.35, 0.5] | normalized | Light Group |
| direction | float | 0 | -180..180 (deg) | Light Group |
| falloff_distance | float | 250 | 1..2000 (px) | Light Group |
| cone_width | float | 160 | 1..2000 (px) | Light Group |
| center_percent | float | 40 | 0..100 (%) | Light Group |
| shape | float | 35 | 0..100 (%) | Light Group |
| intensity | float | 120 | 0..400 (%) | Light Group |
| light_color | color | "#ffffff" | color | Light Group |
| ambient_light | float | 100 | 0..200 (%) | Light Group |
| edges_from | enum | "Alpha" | Luma, Alpha, Red, Green, Blue | Edges Group |
| edge_intensity | float | 0 | 0..300 (%) | Edges Group |
| edge_threshold | float | 10 | 0..100 (%) | Edges Group |
| edge_pre_blur | float | 0 | 0..20 (px) | Edges Group |
| edge_post_blur | float | 2 | 0..64 (px) | Edges Group |
| post_blur_quality | enum | "Gaussian Medium" | Pyramid, Pyramid Smoother, Gaussian Low, Gaussian Medium, Gaussian High, Gaussian Higher, Gaussian Highest | Edges Group |
| view_edges_only | bool | false | bool | Edges Group |
| edge_color | color | "#ffffff" | color | Edges Group |
| edge_color_mode | enum | "Mix" | Ignore, Mix, Prefer | Edges Group |
| apply_mode | enum | "Normal" | Normal, Multiply, Screen, Overlay, Add, Soft Light | Common Group |
| apply_mix | float | 100 | 0..100 (%) | Common Group |
| shadow_transparent | bool | false | bool | Common Group |
| gel_matte | enum | "None" | None, Gel, Matte, Luma Matte | Common Group |
| mix_with_original | float | 0 | 0..100 (%) | Common Group |
| gpu_rendering | enum | "Default" | Default, 16 Bit Float, 32 Bit Float, Disabled | Common Group |

Optional input: `gel_matte` (role matte) — Gel-Matte layer for `gel_matte` modes.

All defaults and ranges are clean-room choices because the official documentation publishes no numeric defaults or ranges.

## Alpha

Input is premultiplied RGBA8; RGB is processed straight and re-premultiplied by the output alpha (source alpha, or source alpha × light coverage when Shadow Transparent is on). Edge detection on Alpha uses the raw (premultiplied) alpha channel. Diagnostic View Edges Only outputs grayscale premultiplied by source alpha.

## Performance and limits

Four passes (edge + 2 edge blur + shader), output RGBA8, same dimensions. The edge pass uses 4 channel samples; each blur pass uses at most 5 bilinear taps and is skipped when Edge Post Blur <= 0.5 px; the shader is closed-form with 0 taps (or 4 gel samples when `gel_matte` is supplied and active). Fuel stays well below the per-frame budget at HD/UHD. Deterministic per pixel and frame; all light and edge parameters are animatable for keyframed sweeps.

## Approximations

- The beam profile (flat core + power-law flanks + smoothstep falloff after the center), directional derivative edge detector and edge gating are clean-room models; the real BCC Light Sweep kernel is undocumented and results are not pixel-identical to Boris FX Continuum.
- Edge lighting is modeled as directional edges gated by the beam intensity, tinted per Edge Color Mode.
- Gel/Matte/Luma Matte semantics are clean-room interpretations (RGB / alpha / luminance multipliers).
- Light Apply Layer and the host Gel-Matte layer picker are not implemented.

## Presets

`classic_light_sweep`, `diagonal_gold`, `blade_sweep`, `cyan_edge_sweep`, `projector_slit`, `text_edge_gel`, `edges_only_view`.

## Build

`Build.exe --dir plugins\bcc_light_sweep --check --json` then `Build.exe --dir plugins\bcc_light_sweep --out <path>\plugin.wasm --no-package --json`.

License MIT. Original NinoCut DSL v3 shader; clean-room from public documentation only.
