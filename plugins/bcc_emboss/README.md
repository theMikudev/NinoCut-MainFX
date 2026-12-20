# BCC Emboss

NinoCut MainFX effect `com.themikudev.mainfx.bcc_emboss` (category BCC Stylize, classic/BCC+ clean-room remake). Clean-room remake of the documented Boris FX Continuum 2027 **BCC Emboss** filter (BCC Stylize category). Built only from the public control list in `research/parts/third_continuum.md`; no vendor source code was used. The official documentation does not publish defaults, ranges or internal formulas, so every concrete range, default and formula below is an explicit clean-room definition.

## Function

BCC Emboss simulates the look of an embossed or raised image. It converts the source to a solid two-color surface (Shadow Color to Highlight Color) and lights the edges from the directional gradient of the selected channel (Alpha, Luma, Red, Green or Blue).

## Behavior and formulas (explicit NinoCut definition)

- **Channel height:** the chosen Emboss Channel is read with nearest neighbour sampling (`sample_a/r/g/b`, offsets rounded to whole pixels) at two points on either side of the pixel along the light beam. Luma uses Rec.709 luma (`0.2126 R + 0.7152 G + 0.0722 B`) of the premultiplied source RGB (no alpha un-premultiply; opaque footage is identical to straight luma); Red/Green/Blue read those premultiplied channels; Alpha reads source alpha directly. Luma costs 6 source fetches (2 points x 3 channels); Alpha/Red/Green/Blue cost 2 fetches.
- **Direction / sampling:** `Direction` is the angle of the light beam measured clockwise from the vertical axis (0 = light from the top, 135 = from bottom-right). Light vector `l = (sin(dir), -cos(dir))`. Sample offsets are `+/- l * step` with `step = 1 + Pre Blur` pixels (Pre Blur 0 = +/-1 px, 16 = +/-17 px); the nearest sampler rounds each axis offset to whole pixels (at least one axis moves by >= 1 px for every direction).
- **Lighting:** `diff = clamp((h_plus - h_minus) * Intensity, -1, 1)`; `w = clamp(0.5 + 0.5 * diff + 0.5 * Highlight Balance / 100, 0, 1)`; `embossRGB = mix(Shadow Color, Highlight Color, w)`. Flat areas with Highlight Balance 0 therefore settle at the 50/50 blend of Highlight and Shadow Color (mid gray for white/black).
- **Reduce Flicker:** applied vertically inside the single shader by re-evaluating the lit emboss at `(x, y - 1)`, `(x, y)` and `(x, y + 1)` and blending the emboss RGB (weights center / up+down): Off = center only; 1-2-1 = 0.5 / 0.25; 2-3-2 = 3/7 / 2/7; 1-1-1 = 1/3 / 1/3. When Off the loop runs a single center iteration and side samples are skipped.
- **Apply Mode / Apply Mix:** the embossed RGB replaces source RGB in Normal mode (early-out: blend function not evaluated). Other modes blend straight source (backdrop) with emboss RGB (top) per channel: Add, Multiply, Screen, Overlay, Soft Light, Hard Light, Darken, Lighten, Difference. `out = mix(Normal, ApplyMode, Apply Mix / 100)`; Apply Mix has no effect when Apply Mode is Normal.
- **Mix with Original:** premultiplied blend `out = mix(filtered, source, Mix with Original / 100)`; 0 = full emboss, 100 = original source.
- **Alpha:** source alpha is preserved (presence of transparency is kept throughout; embossed RGB is multiplied by the source alpha on output).

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| `emboss_channel` | enum | "Luma" | Alpha, Luma, Red, Green, Blue | Effect Controls | Channel that is embossed: Alpha, Luma (Rec.709 luma of straight RGB, default), Red, Green or Blue. |
| `direction` | float | 135 | -360..360 degrees | Effect Controls | Angle between the light beam and the vertical axis: 0 = light from the top, increasing clockwise (90 = light from the right, 135 = from bottom-right). |
| `intensity` | float | 1 | 0..4 x | Effect Controls | Brightness/strength of the embossed edge lighting: multiplies the directional channel gradient (0 = flat blend of Shadow and Highlight colors, 4 = very strong relief). |
| `pre_blur` | float | 0 | 0..16 px | Effect Controls | Amount of softening applied while sampling the channel before edge detection: sampling offset along the light direction = 0.5 + 0.5 * Pre Blur pixels. Higher values reduce fine detail and noise. |
| `highlight_color` | color | #ffffff | #ffffff | Effect Controls | Color of the lit highlight side of the embossed edges. |
| `shadow_color` | color | #000000 | #000000 | Effect Controls | Color of the shaded shadow side of the embossed edges and of the flat mid-tone blend. |
| `highlight_balance` | float | 0 | -100..100 percent | Effect Controls | Shifts the balance between highlight and shadow areas: positive values add highlights and brighten the result, negative values add shadows and darken it. |
| `reduce_flicker` | enum | "Off" | Off, 1-2-1, 2-3-2, 1-1-1 | Effect Controls | Vertical deflicker applied to the lit emboss result after lighting: Off (default), 1-2-1 (center weight 0.5, neighbors 0.25), 2-3-2 (center 3/7, neighbors 2/7), 1-1-1 (center 1/3, neighbors 1/3). |
| `apply_mode` | enum | "Normal" | Normal, Add, Multiply, Screen, Overlay, Soft Light, Hard Light, Darken, Lighten, Difference | Effect Controls | How the lit emboss result is composited with the straight source colors: Normal (emboss replaces RGB), Add, Multiply, Screen, Overlay, Soft Light, Hard Light, Darken, Lighten or Difference. |
| `apply_mix` | float | 100 | 0..100 percent | Effect Controls | Blend of the selected Apply Mode with Normal: 0 = Apply Mode has no effect (Normal), 100 = full selected Apply Mode. No effect when Apply Mode is Normal. |
| `mix_with_original` | float | 0 | 0..100 percent | Effect Controls | Blends the filtered result (0 = full effect) with the original source (100 = original source). Animatable for transitions. |

## Presets

| Preset | Description |
| --- | --- |
| `classic_emboss` | Neutral gray emboss with white highlights and black shadows from luma. |
| `soft_relief` | Warm, soft, slightly bright relief with pre-blur. |
| `gold_emboss` | Gold-toned emboss overlaid via Overlay blend. |
| `metallic_screen` | High-contrast metallic silver emboss screened over the source. |
| `deflicker_1_2_1` | Emboss with 1-2-1 vertical deflicker. |
| `alpha_emboss` | Emboss the alpha channel with cool colors from the upper right. |
| `half_mix` | Half-strength emboss blended with the original. |
| `top_light` | Light from the top at double intensity. |

## Clean-room defaults, limits and approximations

- **Defaults** (undocumented officially, chosen here): `emboss_channel = "Luma"`, `direction = 135` deg, `intensity = 1`, `pre_blur = 0` px, `highlight_color = #ffffff`, `shadow_color = #000000`, `highlight_balance = 0`, `reduce_flicker = "Off"`, `apply_mode = "Normal"`, `apply_mix = 100`, `mix_with_original = 0`.
- **Ranges** (undocumented officially, chosen here): direction -360..360 deg, intensity 0..4, pre_blur 0..16 px, highlight_balance -100..100, apply_mix and mix_with_original 0..100 %.
- **Pre Blur** is approximated by widening the nearest-sample stencil step along the light direction (`1 + Pre Blur` px) instead of a separate Gaussian pre-blur pass; this suppresses fine detail and noise with zero extra taps. Offsets are rounded to whole pixels, so diagonal relief is quantised to 1 px diagonal steps.
- **Highlight Balance** shifts the highlight/shadow mix weight by `0.5 * balance/100`; **Intensity** scales the directional gradient (and clamps to [-1, 1]). The documented 'brightness of the effect' is therefore expressed through edge lighting strength.
- **Apply Mode options** are not enumerated in the public control list for this filter; the 10 modes follow sibling BCC / MainFX conventions. Soft Light is the standard formula (darken branch `s - (1 - 2t) s (1 - s)`, lighten branch `s + (2t - 1)(sqrt(s) - s)`).
- **Reduce Flicker** is evaluated inside the single shader by recomputing the lit emboss at dy = -1, 0, +1 (source nearest samples clamp at frame edges); there is no pass.
- **Not implemented:** Mocha/Pixel Chooser masks, Compare Mode, Beat Reactor, GPU Rendering selector, host Preserve Alpha checkbox (alpha is always preserved), Continuum factory presets. **Fidelity:** clean-room approximation; not pixel-identical to Boris FX Continuum.
- **Performance / fuel:** single shader, no passes, nearest taps only. Reducing colour channels/luma uses 6 source fetches (Luma, default) or 2 fetches (Alpha, Red, Green, Blue) per evaluated vertical position; Reduce Flicker Off evaluates 1 position, On evaluates 3 positions (18 fetches for Luma, 6 for a single channel). **Verified with SDK 1.8.0 CLI:** default renders OK at 64x64; at 512x288 and 1920x1080 the default exhausts the per-call fuel budget (`min(2,000,000,000, 200,000,000 + width * height * 1024)`; 351M at 512x288, 2B hard cap). The fixed shader/parameter overhead plus 6 nearest taps exceeds 2,380 fuel per pixel, so the default fits the scaled budget only at smaller frames/regions (roughly up to ~300-400 px on a side); single-channel Emboss Channel settings and smaller node-effect regions are cheaper. Deterministic, no temporal state, RGBA8 same-size output, 32-bit float math.

## Usage

```powershell
# Validate and build
& 'D:\fx\inocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_emboss' --check --json
& 'D:\fx\inocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_emboss' --out 'D:\fx\ninocut-fx-test\wave2\bcc_emboss\plugin.wasm' --json

# Apply with the default parameters or a preset
ninocut render start project.json --output out.mp4 --frames 0:60 `
  --effect-plugin com.themikudev.mainfx.bcc_emboss --session-id <ID> --json
ninocut render start project.json --output out.mp4 --frames 0:60 `
  --effect-plugin com.themikudev.mainfx.bcc_emboss --effect-preset classic_emboss --session-id <ID> --json
```

Preset parameter sets:

```text
  --effect-preset classic_emboss --effect-params '{"emboss_channel":"Luma","direction":135,"intensity":1,"pre_blur":0,"highlight_color":"#ffffff","shadow_color":"#000000","highlight_balance":0,"reduce_flicker":"Off","apply_mode":"Normal","apply_mix":100,"mix_with_original":0}'
  --effect-preset soft_relief --effect-params '{"pre_blur":3,"intensity":1.5,"highlight_color":"#fff6e0","shadow_color":"#3a2a1a","highlight_balance":10}'
  --effect-preset gold_emboss --effect-params '{"highlight_color":"#ffe08a","shadow_color":"#4a2c0a","intensity":2,"highlight_balance":20,"apply_mode":"Overlay","apply_mix":80}'
  --effect-preset metallic_screen --effect-params '{"highlight_color":"#ffffff","shadow_color":"#1b1b1b","intensity":2.5,"apply_mode":"Screen","apply_mix":70}'
  --effect-preset deflicker_1_2_1 --effect-params '{"reduce_flicker":"1-2-1","intensity":1.2}'
  --effect-preset alpha_emboss --effect-params '{"emboss_channel":"Alpha","direction":45,"intensity":1.5,"highlight_color":"#e8f4ff","shadow_color":"#0a1020"}'
  --effect-preset half_mix --effect-params '{"mix_with_original":50}'
  --effect-preset top_light --effect-params '{"direction":0,"intensity":2}'
```

## Compatibility

- Schema `ninocut.plugin/v3`, ABI `ninocut.effect/v2`, output `rgba8`, dimensions `same`, no extra inputs, no persistent state.
- Deterministic, non-temporal; animatable float/color parameters accept keyframes in `--effect-params` (global plugin renders) or scene generic channels (node plugin effects: `plugin_effect.<index>.<param>`).
- Standalone WASM payload is built outside the repository (for example `D:\fx\ninocut-fx-test\wave2\bcc_emboss\plugin.wasm`); no binaries are checked into `plugins/bcc_emboss/`.
