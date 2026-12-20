# BCC RGB Edges

NinoCut MainFX effect `com.themikudev.mainfx.bcc_rgb_edges` (category BCC Stylize, classic/BCC+ clean-room remake). Clean-room remake of the documented Boris FX Continuum 2027 **BCC RGB Edges** filter (BCC Stylize category). Built only from the public control list in `research/parts/third_continuum.md`; no vendor source code was used. The official documentation does not publish defaults, ranges or internal formulas, so every concrete range, default and formula below is an explicit clean-room definition.

## Function

BCC RGB Edges detects edges separately in each RGB channel, builds a new RGB image from those edges, and applies that image to the source using the chosen Apply Mode and Apply Mix.

## Behavior and formulas (explicit NinoCut definition)

- **Edge detection (`edges_raw` pass):** the source RGB is sampled with nearest taps (`sample_r/g/b`, offsets rounded to whole pixels) on premultiplied RGB values (no alpha un-premultiply; transparent regions are dark).
  - **Directional path (Light Elevation = 0, default):** two samples at `(x, y) +/- l * step` along the light axis, `step = 1 + Pre Blur` px, `l = (sin(Light Direction), -cos(Light Direction))` (0 deg = light from top, 90 = right, 135 = bottom-right). Per-channel difference `d = plus - minus` (a full 0..1 step edge yields 1.0); response is Highlight = `max(d, 0)`, Shadow = `max(-d, 0)`, Both = `abs(d)`. Costs 6 source fetches.
  - **Elevated path (Light Elevation > 0):** four-neighbour central differences `gx = (right - left) * 0.5`, `gy = (down - up) * 0.5` at distance `step = 1 + Pre Blur` px. `wd = 1 - Elevation/100`, `wi = Elevation/100`, `dir = gx*lx + gy*ly`, `mag = hypot(gx, gy)`; response = `2 * (Highlight: wd*max(dir, 0) + wi*mag; Shadow: wd*max(-dir, 0) + wi*mag; Both: wd*abs(dir) + wi*mag)`. At Elevation 100 the response is `2 * mag` only and Light Direction has no effect. Costs 12 source fetches. The branch is runtime-selected, so only the taken path spends taps.
- **Threshold / Intensity:** per channel `edge = clamp((response - Threshold/100) * Intensity, 0, 1)`. When Lock Threshold / Lock Intensity are on, Green and Blue use the Red Threshold / Red Intensity values and the Green/Blue intensity/threshold parameters are not read; otherwise each channel uses its own.
- **Edge Floor / Invert RGB:** edges with intensity below `Edge Floor/100` are set to 0; then, if Invert RGB is on, `edge = 1 - edge`.
- **Post Blur:** applied in the compositing shader as one 5-tap cross per active channel on the `edges_raw` pass (no separate post-blur passes): center plus four axial taps at `(+/-round(R), 0)` and `(0, +/-round(R))`, where `R` is Post Blur px (or Red/Green/Blue Post Blur when Lock Post Blur is off; the locked path does not read the per-channel parameters). Weights: center `wcq`, each axial tap `(1 - wcq) / 4`, with `wcq` selected by Post Blur Quality: Pyramid 0.3333, Pyramid Smoother 0.28, Gaussian Low 0.36, Gaussian Medium 0.44 (default), Gaussian High 0.52, Gaussian Higher 0.6, Gaussian Highest 0.68. A channel with radius <= 0.5 px early-outs to the plain center value (no cross taps).
- **Reduce Flicker:** vertical deflicker applied to each channel before the post-blur cross: weights center / up / down: Off = center only (side samples skipped); 1-2-1 = 0.5 / 0.25 / 0.25; 2-3-2 = 3/7 / 2/7 / 2/7; 1-1-1 = 1/3 each.
- **Make Alpha From Edges:** edge image alpha `Ea = 1` when off, or `clamp(edgeR + edgeG + edgeB, 0, 1)` when on. Output alpha is the source alpha when off, or `Ea + srcAlpha * (1 - Ea)` when on.
- **Apply Mode / Apply Mix:** Normal applies the edge RGB over the straight source using edge alpha (`edge * Ea + src * (1 - Ea)`). Other modes blend straight source (backdrop) and straight edge RGB (top) per channel: Add, Multiply, Screen, Overlay, Soft Light, Hard Light, Darken, Lighten, Difference. `outStraight = mix(Normal, ApplyMode, Apply Mix/100)`; result is premultiplied by the output alpha. Apply Mix has no effect when Apply Mode is Normal.
- **Mix with Original:** `out = mix(filtered, source, Mix with Original / 100)` on premultiplied RGBA; 0 = full effect, 100 = original source.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| `enhance` | enum | "Both" | Highlight, Shadow, Both | Effect Controls | Which portion of the edges is enhanced: Highlight (edges facing the light), Shadow (edges facing away from the light) or Both (default; directional gradient magnitude that becomes direction-independent at Light Elevation 100). |
| `invert_rgb` | bool | false | on / off | Effect Controls | Inverts the altered edge RGB values (1 - edge, after Edge Floor) before they are applied to the source. |
| `light_direction` | float | 135 | -360..360 degrees | Effect Controls | Direction the light comes from in image coordinates: 0 = top, increasing clockwise (90 = right, 135 = bottom-right, 180 = bottom, 270 = left). |
| `light_elevation` | float | 0 | 0..100 percent | Effect Controls | Elevation of the light source above the image plane: 0 = fully directional edge detection, 100 = light direction has no effect (isotropic gradient magnitude only). Intermediate values blend the two. |
| `lock_intensity` | bool | true | on / off | Effect Controls | When on, Green and Blue Intensity follow Red Intensity (the single Intensity value). When off, Red/Green/Blue Intensity are applied independently. |
| `red_intensity` | float | 1 | 0..4 x | Effect Controls | Edge gain for the red channel (and for all channels when Lock Intensity is on). |
| `green_intensity` | float | 1 | 0..4 x | Effect Controls | Edge gain for the green channel when Lock Intensity is off. |
| `blue_intensity` | float | 1 | 0..4 x | Effect Controls | Edge gain for the blue channel when Lock Intensity is off. |
| `lock_threshold` | bool | true | on / off | Effect Controls | When on, Green and Blue Threshold follow Red Threshold (the single Threshold value). When off, each channel uses its own sensitivity. |
| `red_threshold` | float | 10 | 0..100 percent | Effect Controls | Edge-detection sensitivity cutoff for red (and for all channels when Lock Threshold is on): gradient energy minus Threshold/100 before gain. Higher values ignore weaker differences. |
| `green_threshold` | float | 10 | 0..100 percent | Effect Controls | Edge-detection sensitivity cutoff for green when Lock Threshold is off. |
| `blue_threshold` | float | 10 | 0..100 percent | Effect Controls | Edge-detection sensitivity cutoff for blue when Lock Threshold is off. |
| `edge_floor` | float | 0 | 0..100 percent | Effect Controls | Eliminates edges whose intensity after gain is lower than Edge Floor/100 (set to 0); removes stray weak edges and keeps only strong edges. |
| `pre_blur` | float | 0 | 0..16 px | Effect Controls | Softens the source before edges are computed: central-difference sampling step = 1 + Pre Blur pixels, which smooths edge response and reduces fine detail/noise. |
| `lock_post_blur` | bool | true | on / off | Effect Controls | When on, Green and Blue Post Blur follow Red Post Blur (the single Post Blur value). When off, Red/Green/Blue Post Blur are applied independently. |
| `post_blur` | float | 0 | 0..32 px | Effect Controls | Blur radius in pixels applied to each RGB edge channel before applying edges to the source (and to all channels when Lock Post Blur is on). 0 disables the post-blur passes' taps. |
| `red_post_blur` | float | 0 | 0..32 px | Effect Controls | Gaussian post-blur radius for the red edge channel when Lock Post Blur is off. |
| `green_post_blur` | float | 0 | 0..32 px | Effect Controls | Gaussian post-blur radius for the green edge channel when Lock Post Blur is off. |
| `blue_post_blur` | float | 0 | 0..32 px | Effect Controls | Gaussian post-blur radius for the blue edge channel when Lock Post Blur is off. |
| `post_blur_quality` | enum | "Gaussian Medium" | Pyramid, Pyramid Smoother, Gaussian Low, Gaussian Medium, Gaussian High, Gaussian Higher, Gaussian Highest | Effect Controls | Quality of the post blur in all three channels. Clean-room approximation: every mode uses one 5-tap separable kernel; the mode selects its concentration (Pyramid flattest/fastest, Pyramid Smoother, then Gaussian Low -> Highest progressively more concentrated). |
| `make_alpha_from_edges` | bool | false | on / off | Effect Controls | When on, the edge image alpha is derived as clamp(edge_r + edge_g + edge_b, 0, 1) and composited over the source alpha (result alpha = edge_alpha + source_alpha * (1 - edge_alpha)); when off, the source alpha is preserved. |
| `reduce_flicker` | enum | "Off" | Off, 1-2-1, 2-3-2, 1-1-1 | Effect Controls | Vertical deflicker applied to the edge image before compositing: Off (default), 1-2-1 (center 0.5, neighbors 0.25), 2-3-2 (center 3/7, neighbors 2/7), 1-1-1 (equal thirds). |
| `apply_mode` | enum | "Normal" | Normal, Add, Multiply, Screen, Overlay, Soft Light, Hard Light, Darken, Lighten, Difference | Effect Controls | How the edge image is composited with the source: Normal (edge over source using edge alpha), Add, Multiply, Screen, Overlay, Soft Light, Hard Light, Darken, Lighten or Difference. |
| `apply_mix` | float | 100 | 0..100 percent | Effect Controls | Blends the selected Apply Mode with Normal: 0 = Apply Mode has no effect, 100 = full selected Apply Mode. No effect when Apply Mode is Normal. |
| `mix_with_original` | float | 0 | 0..100 percent | Effect Controls | Blends the filtered result (0 = full effect) with the original source (100 = original source). Animatable. |

## Presets

| Preset | Description |
| --- | --- |
| `classic_rgb_edges` | Default directional both-edges detection in Normal mode. |
| `neon_highlights` | Bright highlight-only edges screened over the source. |
| `shadow_etch` | Shadow-only edges multiplied into the source. |
| `solarized_edges` | Inverted edges screened over the source with weak edges removed. |
| `flat_elevation` | Elevation 100 isotropic edges, inverted and screened. |
| `soft_diffused` | Pre-blurred, post-blurred inverted edges screened over the source. |
| `split_channels` | Independent per-channel intensity, threshold and blur. |
| `alpha_from_edges` | Inverted, lightly blurred edges that add alpha coverage from the edge sum. |
| `flicker_fix` | 2-3-2 vertical deflicker with Overlay blend. |
| `half_mix` | Half-strength screened edges blended with the original. |

## Clean-room defaults, limits and approximations

- **Defaults** (undocumented officially, chosen here): `enhance = "Both"`, `invert_rgb = false`, `light_direction = 135` deg, `light_elevation = 0` %, `lock_intensity = true`, `red/green/blue_intensity = 1`, `lock_threshold = true`, `red/green/blue_threshold = 10` %, `edge_floor = 0` %, `pre_blur = 0` px, `lock_post_blur = true`, `post_blur = 0` px, `red/green/blue_post_blur = 0` px, `post_blur_quality = "Gaussian Medium"`, `make_alpha_from_edges = false`, `reduce_flicker = "Off"`, `apply_mode = "Normal"`, `apply_mix = 100` %, `mix_with_original = 0` %.
- **Ranges** (undocumented officially, chosen here): light_direction -360..360 deg, light_elevation 0..100, intensities 0..4x, thresholds 0..100, edge_floor 0..100, pre_blur 0..16 px, post blur radii 0..32 px, apply_mix and mix_with_original 0..100 %.
- **Pre Blur** widens the nearest-sample stencil spacing (`1 + Pre Blur` px) instead of a separate Gaussian pre-pass, smoothing the edge response at zero extra tap cost; offsets are rounded to whole pixels, so differences move in integer-pixel steps along axes/diagonals.
- **Post Blur Quality** modes all use the same single 5-tap cross per channel with different center weight `wcq` (documented modes describe Pyramid vs Pyramid Smoother vs Gaussian Low..Highest; exact kernels are undocumented, and no multi-pass/higher-tap Gaussian tiers are rendered). The cross is not separable: each active channel reads the `edges_raw` pass at 4 integer-rounded axial offsets.
- **Edge detection** uses a two-point directional difference along the light axis when Light Elevation = 0 (cheapest default path) and switches to a 4-neighbour central-difference stencil blended with gradient magnitude by Elevation when Light Elevation > 0. Both paths are scaled so a full-range step gives ~1.0 before Threshold/gain. **Threshold** subtracts `Threshold/100` edge response; **Edge Floor** is a hard cut on post-gain intensity. RGB is taken from premultiplied source samples (no alpha un-premultiply).
- **Apply Modes** are not enumerated in the public control list for this filter; the 10 modes follow sibling BCC / MainFX conventions. Soft Light is the standard formula (darken branch `s - (1 - 2t) s (1 - s)`, lighten branch `s + (2t - 1)(sqrt(s) - s)`). With Make Alpha From Edges on, blended RGB is premultiplied by the combined alpha.
- **Reduce Flicker** is applied as a vertical 3-tap blend of the `edges_raw` pass at dy = -1, 0, +1 (clamped at frame edges) before the post-blur cross; with both Reduce Flicker and Post Blur active, the axial cross taps read the un-flickered neighbour values.
- **Not implemented:** Mocha/Pixel Chooser masks, Compare Mode, Beat Reactor, GPU Rendering selector, host Preserve Alpha checkbox (source alpha is preserved unless Make Alpha From Edges is on), Continuum factory presets. **Fidelity:** clean-room approximation; not pixel-identical to Boris FX Continuum.
- **Performance / fuel:** one pass + shader, fixed tap counts, no radius-dependent loops, nearest sampling only. `edges_raw`: 6 source fetches per pixel on the default directional path (Light Elevation = 0) or 12 on the elevated path. Shader: 3 pass reads (one per channel) with Reduce Flicker Off; +2 vertical pass reads per channel (6 extra) when Reduce Flicker is on; +4 axial cross reads per active channel (up to 12 extra) when Post Blur > 0.5 px. Defaults: 6 + 3 = 9 nearest fetches per pixel; worst case (elevated + flicker + post blur): 12 + 21 = 33. **Verified with SDK 1.8.0 CLI:** default renders OK at 64x64; at 512x288 and 1920x1080 the default exhausts the per-call fuel budget (`min(2,000,000,000, 200,000,000 + width * height * 1024)`; 351M at 512x288, 2B hard cap). The fixed pass/shader and parameter overhead plus 9 nearest fetches exceeds 2,380 fuel per pixel, so default fits the scaled budget only at smaller frames/regions (roughly up to ~250-350 px on a side); post-blur and flicker settings add pass reads and should be used at small validation/node-effect sizes (64x64 default validated). RGBA8 same-size output, 32-bit float passes, deterministic, no temporal state.

## Usage

```powershell
# Validate and build
& 'D:\fx\inocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_rgb_edges' --check --json
& 'D:\fx\inocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_rgb_edges' --out 'D:\fx\ninocut-fx-test\wave2\bcc_rgb_edges\plugin.wasm' --json

# Apply with the default parameters or a preset
ninocut render start project.json --output out.mp4 --frames 0:60 `
  --effect-plugin com.themikudev.mainfx.bcc_rgb_edges --session-id <ID> --json
ninocut render start project.json --output out.mp4 --frames 0:60 `
  --effect-plugin com.themikudev.mainfx.bcc_rgb_edges --effect-preset classic_rgb_edges --session-id <ID> --json
```

Preset parameter sets:

```text
  --effect-preset classic_rgb_edges --effect-params '{"enhance":"Both","light_direction":135,"light_elevation":0,"red_intensity":1,"red_threshold":10,"apply_mode":"Normal","apply_mix":100,"mix_with_original":0}'
  --effect-preset neon_highlights --effect-params '{"enhance":"Highlight","light_direction":45,"red_intensity":2,"pre_blur":1,"apply_mode":"Screen","apply_mix":100}'
  --effect-preset shadow_etch --effect-params '{"enhance":"Shadow","light_direction":315,"red_intensity":1.8,"apply_mode":"Multiply","apply_mix":90}'
  --effect-preset solarized_edges --effect-params '{"invert_rgb":true,"red_intensity":1.5,"edge_floor":10,"apply_mode":"Screen","apply_mix":100}'
  --effect-preset flat_elevation --effect-params '{"light_elevation":100,"enhance":"Both","invert_rgb":true,"red_intensity":2.2,"apply_mode":"Screen","apply_mix":100}'
  --effect-preset soft_diffused --effect-params '{"pre_blur":4,"post_blur":8,"post_blur_quality":"Gaussian High","invert_rgb":true,"red_intensity":2,"apply_mode":"Screen","apply_mix":100}'
  --effect-preset split_channels --effect-params '{"lock_intensity":false,"lock_threshold":false,"lock_post_blur":false,"red_intensity":2.5,"green_intensity":1.5,"blue_intensity":0.8,"red_threshold":5,"green_threshold":15,"blue_threshold":30,"red_post_blur":2,"green_post_blur":4,"blue_post_blur":8,"apply_mode":"Add","apply_mix":100}'
  --effect-preset alpha_from_edges --effect-params '{"make_alpha_from_edges":true,"invert_rgb":true,"red_intensity":1.5,"post_blur":4,"apply_mode":"Normal"}'
  --effect-preset flicker_fix --effect-params '{"reduce_flicker":"2-3-2","red_intensity":1.6,"apply_mode":"Overlay","apply_mix":80}'
  --effect-preset half_mix --effect-params '{"mix_with_original":50,"red_intensity":1.5,"apply_mode":"Screen","apply_mix":100}'
```

## Compatibility

- Schema `ninocut.plugin/v3`, ABI `ninocut.effect/v2`, output `rgba8`, dimensions `same`, no extra inputs, no persistent state.
- Deterministic, non-temporal; animatable float/color parameters accept keyframes in `--effect-params` (global plugin renders) or scene generic channels (node plugin effects: `plugin_effect.<index>.<param>`).
- Standalone WASM payload is built outside the repository (for example `D:\fx\ninocut-fx-test\wave2\bcc_rgb_edges\plugin.wasm`); no binaries are checked into `plugins/bcc_rgb_edges/`.
