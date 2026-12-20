# BCC Glow Alpha Edges

NinoCut MainFX effect `com.themikudev.mainfx.bcc_glow_alpha_edges` (category BCC Stylize, classic/BCC+ clean-room remake). Clean-room remake of the documented Boris FX Continuum 2027 **BCC Glow Alpha Edges** filter (BCC Stylize category). Built only from the public control list in `research/parts/third_continuum.md`; no vendor source code was used. The official documentation does not publish defaults, ranges or internal formulas, so every concrete range, default and formula below is an explicit clean-room definition.

## Function

BCC Glow Alpha Edges applies a glow that follows the contours of an image clip's alpha channel or mask closely. It is designed for masks or images that have an alpha channel.

## Behavior and formulas (explicit NinoCut definition)

- **Alpha contour extraction:** two rgba32f passes (`edge_h`, `edge_v`) blur the source alpha with a separable 3-tap kernel [0.25, 0.5, 0.25] using nearest alpha taps at offsets `-R, 0, +R` along x then y, where `R = Width * 0.5 + Smoothness * 0.5` px (offsets rounded to whole pixels by the nearest sampler). When `R < 0.5` px both passes early-out to a single center copy. The blurred alpha `A` is 1 inside opaque areas and 0 far outside; the glow band is `band = clamp(4 * A * (1 - A), 0, 1)`, which peaks at 1 exactly on the alpha contour (A = 0.5) and vanishes deep inside/outside. The transition band spans roughly `Width + Smoothness` pixels across the alpha edge.
- **Softness:** `band' = pow(band, 1 / (1 + 3 * Softness/100 + 2 * Smoothness/32))`. Softness 0 (and Smoothness 0) leaves the tight contour; 100 flattens the profile to a broad, soft falloff (exponent 0.25).
- **Smoothness:** folded post-blur approximation - Smoothness adds `Smoothness * 0.5` px to the alpha-blur radius R and `2 * Smoothness/32` to the softness exponent instead of running separate post-blur passes. Higher values therefore both widen and soften the glow while keeping the kernel at 3 taps per axis.
- **Color / opacity:** `glowAlpha = bandOrSmoothed * colorAlpha`, `glowRGB_premult = Color * glowAlpha`. Default Color is white.
- **Apply Mode:** `None` = glow only (ignores the source); `Under` (default) = source over glow `src + glow * (1 - srcAlpha)`, alpha `srcAlpha + glowAlpha * (1 - srcAlpha)`; `Over` = glow over source `glow + src * (1 - glowAlpha)`, alpha `glowAlpha + srcAlpha * (1 - glowAlpha)`. All compositing is premultiplied.
- **Mix with Original:** premultiplied blend `out = mix(result, source, Mix with Original / 100)`; 0 = full glow effect, 100 = original source.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| `width` | float | 8 | 0..100 px | Effect Controls | Width of the stroke/glow that follows the alpha contour: the alpha matte is blurred with a 5-tap Gaussian of support +/-width/2 px; the glow band spans roughly Width pixels across the alpha boundary. |
| `softness` | float | 50 | 0..100 percent | Effect Controls | Softness of the generated glow edges: the contour band 4*A*(1-A) is raised to power 1/(1 + 3*softness/100). 0 = tightest contour, 100 = broadest, softest falloff. |
| `smoothness` | float | 0 | 0..32 px | Effect Controls | Post blur applied to the generated glow: separable 5-tap Gaussian blur radius in pixels. 0 disables the post blur (taps early-out). |
| `apply_mode` | enum | "Under" | None, Under, Over | Effect Controls | How the glow is applied to the image: None (render only the glow, ignoring the source), Under (default; glow behind the source) or Over (glow over the source). |
| `color` | color | #ffffff | #ffffff | Effect Controls | Color of the generated glow (default white); the color alpha scales the glow opacity. |
| `mix_with_original` | float | 0 | 0..100 percent | Effect Controls | Blends the result with the unfiltered source: 0 = full glow effect, 100 = original source (suite-wide Mix with Original convention). Animatable. |

## Presets

| Preset | Description |
| --- | --- |
| `soft_white_glow` | Soft white glow under the source with light post-blur. |
| `neon_cyan` | Bright cyan neon contour glowed over the image. |
| `halo_under` | Wide warm halo behind the alpha object. |
| `glow_only` | Glow rendered alone without the underlying image. |
| `tight_edge` | Crisp thin contour with no softening or post blur. |
| `wide_soft_wash` | Very wide soft blue wash behind the source. |
| `half_mix` | Half-strength soft white glow blended with the source. |
| `red_thin_over` | Thin red glow over the image. |

## Clean-room defaults, limits and approximations

- **Defaults** (undocumented officially, chosen here): `width = 8` px, `softness = 50` %, `smoothness = 0` px, `apply_mode = "Under"`, `color = #ffffff`, `mix_with_original = 0`.
- **Ranges** (undocumented officially, chosen here): width 0..100 px, softness 0..100 %, smoothness 0..32 px, mix_with_original 0..100 %.
- **Width** is interpreted as the full contour-band width across the alpha boundary (blur radius `R = Width/2 + Smoothness/2`, support +/- R; nearest taps at whole-pixel offsets). Glow band is derived analytically from the blurred alpha (`4 A (1 - A)`) rather than a true signed distance field; on soft or semi-transparent alpha mattes the band follows the alpha=0.5 isocontour.
- **Softness** is a power-curve shaping of the contour band; **Smoothness** is a folded post-blur approximation (adds to the alpha-blur radius and to the softness exponent) rather than a separate separable Gaussian post-blur pass, to keep the kernel at 3 taps per axis.
- **Mix with Original direction:** the public control table says 'At a value of 0, the image is unaffected by the filter', which conflicts with the shared Continuum convention used elsewhere in this suite. This remake follows the suite-wide convention: **0 = full effect, 100 = original source**.
- **Apply Modes** are limited to the three documented options (None, Under, Over); there is no additive/screen apply mode in the documented list. Mocha/Pixel Chooser masks, Compare Mode, Beat Reactor and GPU rendering selector are not implemented. **Fidelity:** clean-room approximation; not pixel-identical to Boris FX Continuum.
- **Performance / fuel:** two passes + shader, fixed cost, single-channel nearest taps only, tap count independent of Width/Softness/Smoothness radius. Radius >= 0.5 px: 3 source alpha fetches in `edge_h` + 3 pass fetches in `edge_v` + 1 shader pass read = 7 nearest fetches per pixel. Radius < 0.5 px (Width and Smoothness near 0): 1 + 1 + 1 = 3 fetches. **Verified with SDK 1.8.0 CLI:** default renders OK at 64x64 and 512x288; at 1920x1080 the default exhausts the 2,000,000,000 fuel cap. Invocation cost is roughly 2,500-3,300 fuel per pixel, fitting the scaled budget `min(2,000,000,000, 200,000,000 + width * height * 1024)` up to roughly 700x700-900x900, but not 1080p. Deterministic, no temporal state, RGBA8 same-size output, 32-bit float passes.

## Usage

```powershell
# Validate and build
& 'D:\fx\inocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_glow_alpha_edges' --check --json
& 'D:\fx\inocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_glow_alpha_edges' --out 'D:\fx\ninocut-fx-test\wave2\bcc_glow_alpha_edges\plugin.wasm' --json

# Apply with the default parameters or a preset
ninocut render start project.json --output out.mp4 --frames 0:60 `
  --effect-plugin com.themikudev.mainfx.bcc_glow_alpha_edges --session-id <ID> --json
ninocut render start project.json --output out.mp4 --frames 0:60 `
  --effect-plugin com.themikudev.mainfx.bcc_glow_alpha_edges --effect-preset soft_white_glow --session-id <ID> --json
```

Preset parameter sets:

```text
  --effect-preset soft_white_glow --effect-params '{"width":10,"softness":60,"smoothness":4,"apply_mode":"Under","color":"#ffffff"}'
  --effect-preset neon_cyan --effect-params '{"width":8,"softness":40,"smoothness":6,"apply_mode":"Over","color":"#33e6ff"}'
  --effect-preset halo_under --effect-params '{"width":20,"softness":80,"smoothness":8,"apply_mode":"Under","color":"#ffd9a0"}'
  --effect-preset glow_only --effect-params '{"width":12,"softness":50,"smoothness":3,"apply_mode":"None","color":"#ffffff"}'
  --effect-preset tight_edge --effect-params '{"width":3,"softness":0,"smoothness":0,"apply_mode":"Under","color":"#ffffff"}'
  --effect-preset wide_soft_wash --effect-params '{"width":40,"softness":100,"smoothness":16,"apply_mode":"Under","color":"#a8c8ff"}'
  --effect-preset half_mix --effect-params '{"width":10,"softness":50,"smoothness":4,"mix_with_original":50}'
  --effect-preset red_thin_over --effect-params '{"width":4,"softness":20,"smoothness":1,"apply_mode":"Over","color":"#ff3b30"}'
```

## Compatibility

- Schema `ninocut.plugin/v3`, ABI `ninocut.effect/v2`, output `rgba8`, dimensions `same`, no extra inputs, no persistent state.
- Deterministic, non-temporal; animatable float/color parameters accept keyframes in `--effect-params` (global plugin renders) or scene generic channels (node plugin effects: `plugin_effect.<index>.<param>`).
- Standalone WASM payload is built outside the repository (for example `D:\fx\ninocut-fx-test\wave2\bcc_glow_alpha_edges\plugin.wasm`); no binaries are checked into `plugins/bcc_glow_alpha_edges/`.
