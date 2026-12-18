# Keylight (1.2)

NinoCut MainFX effect `com.themikudev.mainfx.keylight_1_2` (After Effects 27.0.1 Keying, catalog `fx-native-keylight-1-2`).

Keylight (1.2) is the Keylight chroma-keying effect included with After Effects, described by Adobe as the Academy Award-winning professional color keyer and recommended before the built-in keying effects. It heads Adobe's **Keylight + Key Cleaner + Spill Suppressor** animation preset: key with the Screen Colour eyedropper, set other Keylight settings, run Key Cleaner for alpha detail, then Advanced Spill Suppressor (switched off by default in the preset so the key colour can be sampled in Keylight first). **Indeterminate Result** makes Keylight output the full RGB result without attempting its own spill suppression, which is also the equivalent setting required from other keyers when using them with Key Cleaner and Advanced Spill Suppressor.

## After Effects reference and clean-room scope
After Effects 27.0.1 -> Keying -> Keylight (1.2) (catalog `fx-native-keylight-1-2`). The consulted official sources document only:
- **Screen Colour**: the key color sampled from the layer with the Screen Colour eyedropper; defines the screen colour that Keylight keys out. The Key Color property used for despill is expression-linked to Screen Colour, so changing despill color requires disabling/removing that expression.
- **Indeterminate Result**: outputs the full RGB result without the effect attempting its own spill suppression.
- Workflow placement (Keylight -> Key Cleaner -> Advanced Spill Suppressor), effect-list flags (8/16/32-bpc, multi-frame rendering yes, no GPU flag), and that the full control set is documented only in the plug-in folder's documentation, which was not part of the consulted sources.

Adobe's consulted sources do **not** document defaults, ranges or internal algorithms for Keylight. Accordingly **Screen Colour** and **Indeterminate Result** are the documented controls; all other parameters, their ranges/defaults and all formulas below are **clean-room NinoCut choices** implementing a deterministic chroma keyer with the documented workflow behavior. They do not claim to reproduce unpublished proprietary internals.

## NinoCut implementation and formulas
- **Input/output:** premultiplied RGBA8 source in/out, same dimensions. Single shader, no passes, no extra inputs, no buffers.
- **Straight source color:** for source alpha `a` and premultiplied `P`, `S = P / a` when `a > 0` (clamped 0..1); 0 when `a = 0`. Key colour `K = screen_color` RGB.
- **Chroma residual distance:** `t = max(dot(S, K) / max(dot(K, K), 0.0001), 0)`; residual `R = S - t*K`. Pure screen colour (at any brightness) lies on the K axis and has `R = 0`, so dark/shadowed green screen also keys out. Let `d` be the channel of the largest K component and `first, second` the other two channels in channel order: red screen -> (G, B); green screen -> (R, B); blue screen -> (R, G). With `b = screen_balance / 100`, weights are `w1 = 1.5 - b` (first), `w2 = 0.5 + b` (second), and 1 for the dominant channel. Then `q = sqrt(R_d^2 + w1*R_first^2 + w2*R_second^2)`. At Screen Balance 50 both weights are 1; lower values weight the first non-dominant channel more, higher values weight the second.
- **Raw matte:** `core = clamp(q / max(key_tolerance, 0.001), 0, 1)`; `matte = core * (screen_gain / 100)`. `key_tolerance` (default 0.20) is the residual distance for full opacity; `screen_gain` (0..200%) scales key aggressiveness.
- **Screen Pre-blur:** when `screen_pre_blur > 0`, the straight analysis color used for the matte is `0.36*S + 0.16*(S_left + S_right + S_up + S_down)`, with the four neighbours sampled bilinearly at offsets `+/- screen_pre_blur` px and unpremultiplied. The output color itself is not pre-blurred.
- **Screen Shrink/Grow and Screen Softness:** when either is non-zero, eight neighbour mattes are computed on a 3x3 grid at radius `r = max(1, |screen_shrink_grow|, screen_softness)` from bilinearly sampled, unpremultiplied source colours (no pre-blur on neighbour taps). The center has weight 4 and each neighbour weight 1 (sum 12). `morph = max(all 9)` if screen_shrink_grow > 0 (grow opaque matte), `morph = min(all 9)` if < 0 (shrink opaque matte), else the center matte. `softness blend = mix(morph, weighted neighbour mean, 0.75 * clamp(screen_softness, 0, 1))`. When both are 0, the base matte is used.
- **Matte finishing:** `m = clamp(m + alpha_bias, 0, 1)`. Then levels remap `m = clamp((m - clip_black) / (clip_white - clip_black), 0, 1)` when `clip_white > clip_black + 0.0001`, otherwise a hard threshold at `clip_black` (1 if m > clip_black else 0).
- **Final alpha:** `A = clamp(m * source_alpha, 0, 1)`, preserving any existing source transparency.
- **Indeterminate Result:** when true, the final output is the **full original straight source color** `S` re-premultiplied by the keyed alpha (`RGB = S * A`, alpha `A`). No despill and no edge color correction are applied, matching the documented workflow of leaving spill removal to Advanced Spill Suppressor after Key Cleaner. When false, the despill stage below applies.
- **Despill (Indeterminate Result off):** neutral reference `ref = mix(min(other1, other2), max(other1, other2), screen_balance / 100)`, where the two other channels are the non-dominant channels of K. `target = min(dominant, ref)` so despill never increases the screen channel. Effective amount `amt = clamp(despill_amount/100 + edge_color_correction/100 * (1 - A), 0, 1)`: Edge Color Correction adds extra despill on semi-transparent edges. Dominant channel becomes `mix(dominant, target, amt)`. Output `RGB = despilled straight color * A`.
- **View:** `Final Output` writes premultiplied keyed RGBA; `Screen Matte` writes the combined final alpha `A` as opaque grayscale `(A, A, A, 1)`.

## Alpha, color and limits
- All color operations run on unpremultiplied straight RGB; output is re-premultiplied RGBA. Existing source alpha is combined multiplicatively (`A = m * source_alpha`). Despill only reduces the dominant screen channel toward the neutral reference; it cannot boost channels.
- **Caps / approximations:** closed-form single shader; worst case 13 bilinear source taps/pixel (5 for Screen Pre-blur + 8 for the 3x3 shrink/softness grid), 1 tap when both are zero; fixed 3x3 stencils approximate variable-radius erode/dilate and Gaussian softness; neighbor taps ignore Screen Pre-blur; no Inside/Outside masks, no garbage mattes, no separate Key Color expression link (despill uses the screen_color parameter directly), no 16/32-bpc output (RGBA8 only), no temporal/multi-frame processing in this plug-in. Deterministic per-pixel math, no noise or frame dependence.
- **Defaults (NinoCut choices; AE defaults not documented):** Screen Colour `#00b140`, Indeterminate Result off, View Final Output, Screen Gain 100%, Screen Balance 50, Key Tolerance 0.20, Alpha Bias 0, Clip Black 0, Clip White 1, Despill Amount 100%, Edge Color Correction 50%, Screen Pre-blur 0 px, Screen Shrink/Grow 0 px, Screen Softness 0 px.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| screen_color | color | "#00b140" | color | Key screen colour sampled with the Screen Colour eyedropper in After Effects (documented control). Default #00b140 standard chroma green is a NinoCut choice; AE default is not documented in the consulted sources. |
| indeterminate_result | bool | false | bool | Documented Keylight setting: outputs the full original RGB result without the effect applying its own spill suppression or edge color correction, so Key Cleaner and Advanced Spill Suppressor can process detail and spill. Alpha is still keyed by the matte stage. |
| view | enum | "Final Output" | Final Output, Screen Matte | Final Output writes premultiplied keyed RGBA. Screen Matte writes the combined final alpha as opaque grayscale. |
| screen_gain | float | 100 | 0..200 (percent) | Multiplies the raw screen-distance matte before bias and clipping. Higher values key more aggressively; 100 is neutral. Clean-room NinoCut control. |
| screen_balance | float | 50 | 0..100 | Balances the two non-dominant screen-colour channels in the key distance and in the despill neutral reference. 50 weights both equally; below 50 weights the first non-dominant channel more (red for green/blue screens, green for red screens), above 50 weights the second (blue for red/green screens, green for blue screens). Clean-room NinoCut convention. |
| key_tolerance | float | 0.2 | 0.01..1 (residual distance) | Chroma residual distance from the screen-colour axis at which the matte reaches fully opaque: core = clamp(q / key_tolerance, 0, 1). Smaller values key more colors out. Clean-room NinoCut control. |
| alpha_bias | float | 0 | -1..1 (alpha) | Added to the matte after Screen Gain and before Clip Black/White; positive grows opacity, negative shrinks it. Clean-room NinoCut control. |
| clip_black | float | 0 | 0..1 (alpha) | Matte input black point: matte values at or below this become 0 and the range clip_black..clip_white is remapped to 0..1. Clean-room NinoCut control. |
| clip_white | float | 1 | 0..1 (alpha) | Matte input white point: values at or above this become 1. When clip_white <= clip_black the remap becomes a hard threshold at clip_black. Clean-room NinoCut control. |
| despill_amount | float | 100 | 0..100 (percent) | Strength of dominant-screen-channel spill removal on the straight foreground color. The dominant screen channel is reduced toward the neutral reference derived from the other two channels and Screen Balance; it is never increased. Clean-room NinoCut control. |
| edge_color_correction | float | 50 | 0..100 (percent) | Adds extra despill on semi-transparent edges: effective despill = clamp(despill_amount/100 + edge_color_correction/100 * (1 - final_alpha), 0, 1). Ignored when Indeterminate Result is on. Clean-room NinoCut control. |
| screen_pre_blur | float | 0 | 0..8 (pixels) | Blurs the source color used for matte analysis (not the output color) with a 5-tap cross at this radius (0.36 center + 0.16 per bilinear neighbor). 0 uses the unblurred source. Clean-room NinoCut control capped at 8 px. |
| screen_shrink_grow | float | 0 | -8..8 (pixels) | Morphological matte adjustment over a 3x3 grid at radius max(1, /value/, screen_softness): positive grows the opaque matte (max), negative shrinks it (min). 0 disables. Clean-room NinoCut control capped at -8..8 px. |
| screen_softness | float | 0 | 0..8 (pixels) | Softens the matte with a 3x3 weighted average (center weight 4, eight neighbors weight 1) at radius max(1, screen_softness, /screen_shrink_grow/), blended by 0.75 * clamp(screen_softness, 0, 1). 0 disables. Clean-room NinoCut control capped at 8 px. |

## Presets
| Preset | Description |
| --- | --- |
| green_screen | Standard green-screen key (#00b140) with balanced matte, full despill and default edge correction. |\n| blue_screen | Blue-screen key (#0047bb) with balanced matte and full despill. |\n| indeterminate_result | Full RGB output without Keylight spill suppression for the Keylight -> Key Cleaner -> Advanced Spill Suppressor workflow. |\n| soft_edge_key | Softer matte with slight shrink, 2 px softness and level clipping for hair and motion blur. |\n| hard_key | Tight tolerance and stronger gain for clean, evenly lit screens; levels clipped for crisp edges. |\n| heavy_despill | Green key with maximum despill and extra edge color correction with a slightly blue-weighted balance. |\n| matte_view | Show the final key matte as opaque grayscale for inspection. |\n| blue_indeterminate | Blue screen with Indeterminate Result for external Key Cleaner and spill suppression. |

## Build
```pwsh
& 'D:\fx\ninocut-sdk-v1.5.1\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\keylight_1_2' --check --json
& 'D:\fx\ninocut-sdk-v1.5.1\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\keylight_1_2' --json
```

License MIT. Original NinoCut DSL v3 clean-room implementation.
