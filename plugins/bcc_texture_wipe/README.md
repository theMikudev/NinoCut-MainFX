# BCC+ Texture Wipe

NinoCut MainFX effect `com.themikudev.mainfx.bcc_texture_wipe` — a clean-room remake of the Boris FX Continuum 2027 **BCC+ Texture Wipe** (BCC Transitions), implemented only from public control descriptions in `research/parts/third_continuum.md`. No Boris FX source code, binaries or presets were used. Boris FX and Continuum are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.

Source is the outgoing clip; the required input **`to`** is the incoming/revealed clip (`--effect-input to=shot2.png`). An optional **`texture`** map input can drive the wipe (`--effect-input texture=map.png`). Output is premultiplied RGBA8 at source dimensions.

## Behavior

1. **Exact endpoints.** In the final shader, `completion <= 0` returns source unchanged and `completion >= 100` returns nearest `to` unchanged via early-outs; the matte pass also returns immediately at both endpoints. View Matte never overrides the endpoints.
2. **Texture map (Matte group).** `texture_map = Procedural` evaluates deterministic value noise `fbm2(x/width*4.5 + 1.3, y/height*3.2 + 4.7, 23.0, 3 octaves)`, contrast-stretched to `0.5 + (fbm - 0.5)*1.8` and clamped to 0..1. `texture_map = Texture Input` reads the optional `texture` input nearest/clamped at layer coordinates when `input_available("texture")` is true, and falls back to Procedural otherwise.
3. **Channel.** Picks the matte scalar from the texture: **Luma** `0.2126R + 0.7152G + 0.0722B`, **Red Channel**, **Green Channel**, **Blue Channel** or **Alpha Channel**.
4. **Pre-smoothing Amount.** When greater than 0.02 px, applies a bounded 5-tap cross average to the texture matte: tap offset `value/2` px, weights 0.4 at center and 0.15 at each axial neighbour.
5. **Softness + Choke.** With `soft = softness/100` and `choke = choke/100`, the choke shift is `choke * (1 - soft) * 0.5` and the contrast gain is `mix(12, 1, soft)`: `adjusted = clamp((clamp(m + shift, 0, 1) - 0.5) * gain + 0.5, 0, 1)`. Softness 100 therefore disables Choke completely; Softness 0 turns Choke into a near-binary extract with hard transitions.
6. **Post Blur.** A second bounded 5-tap cross average (same 0.4 / 0.15 weights) blurs the processed matte in the final shader at radius `min(0.08 * blur/100 * shortest_side, 0.10 * shortest_side)` px; Blur 0 skips the extra pass taps.
7. **Eased threshold sweep.** `u = mix(t, t², ease_in)` then `u = mix(u, 1-(1-u)², ease_out)`. Half-width `hw = mix(0.002, 0.25, soft)` and threshold `thr = mix(1 + hw, -hw, u)`. The reveal mask is `smoothstep(thr - hw, thr + hw, matte)`: 0 everywhere as `u -> 0`, 1 everywhere as `u -> 1`, sweeping across the matte values in between. Higher matte values reveal earlier; positive Choke expands those regions.
8. **View Matte.** At intermediate progress, outputs the post-blur matte as opaque grayscale (R = G = B = matte, A = 1) and skips compositing/grading so the matte can be tuned.
9. **Composite + Color Correct.** Otherwise premultiplied RGBA is linearly mixed between `source` and `to` by the reveal mask, then the 10-control Color Correct group grades the result (channel gains, temperature, cyan/magenta, luma saturation, hue rotation, brightness/contrast, gamma). Neutral defaults skip grading.

### Clean-room approximations and limits

- The public research documents 22 controls across Matte group (View Matte, Texture Map, Channel, Pre-smoothing Amount, Softness, Choke, Blur), Color Correct (10 controls) and Animation Tuning (Ease In, Ease Out). Defaults, ranges, formulas and presets are not published; all numeric defaults, bounds, the procedural noise definition, Texture Input fallback, Softness/Choke equations, threshold sweep, post-blur radius and preset values are original clean-room choices.
- The original Texture Map control selects a layer/input; here it is modeled as the enum **Procedural / Texture Input** with an optional `texture` map input, so the plugin works with no map supplied and with an external map when available. Map inputs should be pre-sized to the layer dimensions (sampling is absolute nearest with clamp).
- Host-only controls **OSC Enable**, **View Ease Curve** and **GPU Rendering** are omitted, as are shared host features not in the documented control list (Mocha/Pixel Chooser masks, Compare Mode, Preserve Alpha, Mix with Original).
- **Taps / fuel:** two stages (matte pass + final shader), no loops, constant bounded work. Matte pass: 1 tap, or 5 taps when Pre-smoothing > 0 (each tap is 3-octave fbm for Procedural or one 4-channel nearest read for Texture Input). Final shader: 5 pass reads when Blur > 0 (else 1), plus one `source` and one `to` sample when not View Matte. Endpoints bypass both stages' real work. Well inside the host budget (200M + 1024 per pixel, capped at 2B).

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| completion | float | 0 | 0..100 % | Main | Transition progress; exact 0 = source, 100 = to. |
| view_matte | bool | false | bool | Matte group | Preview the processed matte as opaque grayscale at intermediate progress. |
| texture_map | enum | Procedural | Procedural / Texture Input | Matte group | Matte texture source (external input falls back to Procedural when absent). |
| channel | enum | Luma | Luma / Red Channel / Green Channel / Blue Channel / Alpha Channel | Matte group | Texture component used as the matte. |
| pre_smoothing_amount | float | 0 | 0..20 px | Matte group | 5-tap pre-smoothing of the matte before Choke/Softness. |
| softness | float | 50 | 0..100 % | Matte group | Choke influence (0 = near-binary extract, 100 = Choke disabled) and wipe-edge width. |
| choke | float | 0 | -100..100 % | Matte group | Expands (positive) or contracts (negative) opaque matte regions; scaled by (1 - softness). |
| blur | float | 8 | 0..100 % | Matte group | Post-process 5-tap cross blur of the processed matte. |
| hue | float | 0 | -180..180 deg | Color Correct Group | Hue rotation. |
| saturation | float | 100 | 0..400 % | Color Correct Group | Saturation about luma. |
| brightness | float | 0 | -100..100 % | Color Correct Group | Additive brightness. |
| contrast | float | 100 | 0..400 % | Color Correct Group | Contrast around mid-gray. |
| gamma | float | 1 | 0.1..4 | Color Correct Group | Gamma exponent. |
| temperature | float | 0 | -100..100 % | Color Correct Group | Cool to warm balance. |
| cyan_magenta | float | 0 | -100..100 % | Color Correct Group | Cyan (negative) to magenta (positive). |
| red | float | 100 | 0..400 % | Color Correct Group | Red gain. |
| green | float | 100 | 0..400 % | Color Correct Group | Green gain. |
| blue | float | 100 | 0..400 % | Color Correct Group | Blue gain. |
| ease_in | float | 20 | 0..100 % | Animation Tuning Group | Quadratic ease-in blend. |
| ease_out | float | 20 | 0..100 % | Animation Tuning Group | Quadratic ease-out blend. |

## Inputs and output

- Inputs: implicit `source` (outgoing clip A); **`to`** (role `image`, required) = incoming clip B; **`texture`** (role `map`, optional) = texture map for `texture_map = Texture Input`. Sample command: `--effect-input to=shotB.png --effect-input texture=matte.png`.
- Output: `rgba8`, same dimensions. Animate `completion` 0 -> 100.

## Presets

`procedural_clouds` (defaults), `soft_organic` (pre-smoothed, soft front, larger post blur), `hard_choke` (positive Choke, binary-ish matte, no blur), `channel_red` (red channel driver), `alpha_matte` (alpha channel driver, tight softness), `input_texture` (Texture Input mode with procedural fallback).

## Build and test

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_texture_wipe' --check --no-package --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_texture_wipe' --out 'D:\fx\ninocut-fx-test\wave19\bcc_texture_wipe\plugin.wasm' --no-package --json
```

Example: `--effect-plugin com.themikudev.mainfx.bcc_texture_wipe --effect-preset procedural_clouds --effect-params '{"completion":50}' --effect-input to=shot2.png`. MIT license.
