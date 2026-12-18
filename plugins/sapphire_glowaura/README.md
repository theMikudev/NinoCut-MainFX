# GlowAura

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_glowaura` (catalog `fx-sapphire-glowaura`, vendor Boris FX Sapphire 2027, category Glow Effects, plug-in id S_GlowAura, menu Lighting).

Clean-room 1:1 remake built only from the public Boris FX research notes (product summary, documented inputs and the documented control table). The vendor does not publish internal formulas, so the radial aura gather, spectrum mapping and compositing math below are explicit clean-room definitions that honour every documented control, default and mode.

## Inputs

- **source** (implicit): current layer; determines glow locations, glow colours and gradient directions.
- **background** (optional image, `--effect-input background=<png>`): clip the glows are combined with. Defaults to None: an omitted input samples as all-zero, which is treated as transparent, so the source acts as the background and Bg Brightness has no effect.
- **matte** (optional matte, `--effect-input matte=<png>`): sampled premultiplied RGB scales the source glow colours before thresholding and glow generation. A monochrome matte selects which source areas generate glows; a colour matte adjusts glow colours per region. The matte is applied before the glows are generated, so it never clips the resulting glows. Omitted matte samples as all-zero and is treated as identity (no scaling). An opaque black matte (RGB 0, alpha 1) is present and mutes glows; with Invert Matte on, each channel becomes `1 - m`.

## Behaviour and formulas

Three stages: `aura_prep` (rgba32f), `aura_glow` (rgba32f), final shader (rgba8, premultiplied). Inputs are premultiplied RGBA8.

### 1. Preparation (`aura_prep`)

- **Opacity mode** (`Normal` / `All Opaque` / `As Premult`): straight colour is `rgb / alpha` (clamped 0..1) in Normal and All Opaque, and the stored RGB unchanged in As Premult. Generation alpha is source alpha in Normal/As Premult and 1 in All Opaque. Output alpha is forced to 1 in All Opaque.
- **Matte**: sampled `m = (r, g, b, a)` clamped 0..1. Present when `r + g + b + a > 0.0001`; absent gives `m_rgb = (1, 1, 1)`. With `invert_matte`, each channel becomes `1 - m_c`.
- **Glow source colour**: `sc_c = straight_c * m_c`; with `gfa = glow_from_alpha` and `m_avg = (m_r + m_g + m_b) / 3`, the generation colour is `c_c = mix(sc_c, generation_alpha * m_avg, gfa)`. At `gfa = 1` all channels equal, so glows pick up no source colour.
- **Threshold**: brightness `v = max(c_r, c_g, c_b)`; threshold addition `t_add = c_r * tac_r + c_g * tac_g + c_b * tac_b` (Threshold Add Color suppresses areas containing that colour); `e = clamp((v - threshold - t_add) / max(1 - threshold, 0.001), 0, 1)`. Threshold 0 passes every non-black value linearly; threshold 0.9 keeps only values above 0.9, normalized to 1.
- **Emission**: stored RGB = `c_c * e`, alpha = `e`. **Show: Threshold** outputs exactly this emission image as the final result.

### 2. Radial aura gather (`aura_glow`)

- **Glow radius**: `R = glow_width * min(width, height) * 0.5` pixels. Glow Width 0 gives `R = 0` (all taps at the pixel itself, still enhancing bright areas, as documented).
- **Taps**: closed 12-iteration loop, 3 rings × 4 directions. Ring radius factors `rf = 0.32, 0.66, 1.00`; directions are 45° + k·90° for rings 0 and 2 and k·90° for ring 1. Offset `rf * R * (cos θ, sin θ)`, sampled bilinearly from `aura_prep` with clamped edges. With **Subpixel** off each offset component is rounded to a whole pixel.
- **Weights**: `w_j = exp(-2.2 * rf^2) * mix(1, outer_brightness, rf)`; **Outer Brightness** therefore scales the outer rings relative to the inner ring. Results are normalized by `sum(w_j)`: gathered emission colour `G_c = sum(w_j * E_c) / sum(w_j)` and density `D = sum(w_j * e) / sum(w_j)`.

### 3. Spectrum, colour and composite (final shader)

- **Direction**: gradient of the density field `(gx, gy)` from four bilinear taps at offsets `±s` with `s = max(1, R / 8)`; unit vector `u = normalize(gx, gy)`. If `|(gx, gy)| < 1e-6` (e.g. flat source) the direction falls back to the radial vector from the frame centre, or `(1, 0)` at the exact centre.
- **Spectral phase**: `turn = atan2(u_y, u_x) / 2π`; `base = turn + 0.25 * twist * (1 - clamp(D, 0, 1))` (Twist spirals the lines radially because density decreases away from the source); for channel c: `u_c = frequency * frequency_c * base + phase + phase_speed * time + phase_c`.
- **Aura lines**: `h_c = (0.5 + 0.5 * sin(2π * u_c))^2`; premultiplied glow colour starts as `g_c = G_c * h_c`.
- **Colour**: Rec.709 luma `L = 0.2126 g_r + 0.7152 g_g + 0.0722 g_b`; `g_c = mix(L, g_c, glow_saturation)` (0 = monochrome); `glow_c = clamp(g_c * color_c * brightness, 0, 4)`.
- **Glow alpha**: `ga = clamp(max(glow_r, glow_g, glow_b) * affect_alpha, 0, 1)`.
- **Layers**: `S` = source premultiplied × Source Opacity (All Opaque unpremultiplies first and treats alpha as 1); `BG` = background premultiplied × Bg Brightness clamped to background alpha, or 0 when absent. **Combine** on straight base channel `b` and glow channel `g`: Mult `b*g`, Add `b+g`, Screen `b+g-b*g`, Difference `|b-g|`, Overlay `2bg` (b<0.5) else `1-2(1-b)(1-g)` (g clamped 0..1), each clamped 0..1. **Light Background** `ll` mixes that result with pure lighting `clamp(b + b*g, 0, 1)`: at `ll = 1` Combine has no effect.
- **Result A (Glow Under Source = 0)**: base = S over BG (`base_c = S_c + BG_c*(1-S_a)`, `base_a = S_a + BG_a*(1-S_a)`); straight base combines with the glow: `oA_c = blend(straight_base_c, glow_c)`; alpha `aA = base_a + ga*(1-base_a)`; premultiplied `pA_c = oA_c * aA`.
- **Result B (Glow Under Source = 1)**: glow is combined under the source: `U_c = blend(straight_BG_c, glow_c)`, `uA = BG_a + ga*(1-BG_a)`, then Source over it: `pB_c = S_c + U_c*uA*(1-S_a)`, `aB = S_a + uA*(1-S_a)`.
- **Final**: result = `mix(A, B, glow_under_source)` (continuous layer-order blend); output alpha `clamp(a, 0, 1)` (exactly 1 in All Opaque), RGB clamped to `[0, alpha]`, premultiplied RGBA8.

**Alpha summary:** the glow contributes opacity `max(glow RGB) * affect_alpha` unioned with the background/base alpha; opacity mode All Opaque forces output alpha 1; the matte never clips the glow alpha, only the generation source; fully transparent pixels stay transparent unless the glow reaches them.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| brightness | float | 0.8 | 0..8 (x) | Scales the brightness of the glows. At 0 the glow layer vanishes and the source/background composite passes through. |
| color | color | "#ffffff" | color | Scales the color of the glows (RGB multiplier, documented default [1 1 1] = #ffffff). |
| outer_brightness | float | 1 | 0..8 (x) | Scales the brightness of glows at further distances from the source: radial tap weights are mixed from 1 (inner rings) toward this value (outer ring). |
| glow_saturation | float | 1 | 0..4 (x) | Scales saturation of the glow colors around Rec.709 luma. 0 = monochrome, 1 = unchanged, above 1 = more intense colors. |
| threshold | float | 0 | 0..1 | Glows are generated only from source locations brighter than this value (brightness = max RGB channel, normalized above the threshold). 0 = every non-black area glows; 0.9 = only the brightest spots. |
| threshold_add_color | color | "#000000" | color | Raises the threshold by dot(source color, this RGB), suppressing glows in areas containing that color. |
| glow_width | float | 0.4 | 0..4 (x min dimension) | Scales the glow distance: radius R = glow_width * min(width, height) * 0.5 pixels. Zero width still enhances bright areas. |
| subpixel | bool | true | bool | On: continuous subpixel tap offsets (bilinear). Off: tap offsets rounded to whole pixels. |
| frequency | float | 8 | 0..64 (cycles/turn) | Frequency of the color pattern: cycles through the spectrum per full turn around the gradient direction. |
| frequency_red | float | 1 | 0..8 (x) | Scales the red pattern frequency. |
| frequency_green | float | 1 | 0..8 (x) | Scales the green pattern frequency. |
| frequency_blue | float | 1 | 0..8 (x) | Scales the blue pattern frequency. |
| phase | float | 0 | -16..16 (cycles) | Shifts the color pattern. |
| phase_speed | float | 1 | -8..8 (cycles/s) | Automatically animates the color phase over time at this speed (cycles per second); 0 disables the flow. |
| phase_red | float | 0.2 | -4..4 (cycles) | Shifts the red phase. |
| phase_green | float | 0.1 | -4..4 (cycles) | Shifts the green phase. |
| phase_blue | float | 0 | -4..4 (cycles) | Shifts the blue phase. |
| twist | float | 1 | -8..8 (x) | Adjusts the spiral direction of the radial lines: adds 0.25 * twist * (1 - glow density) turns to the pattern angle. |
| show | enum | "Result" | Result, Threshold | Result shows the final composite; Threshold shows the thresholded emission image used to generate the glow. |
| combine | enum | "Screen" | Mult, Add, Screen, Difference, Overlay | How the glow is combined with the source/background base. Has no effect when Light Background is 1. |
| affect_alpha | float | 1 | 0..4 (x) | Glow opacity: max(glow RGB) * affect_alpha is combined with the base alpha as a union. |
| glow_from_alpha | float | 0 | 0..1 | 0 = generate glows from RGB; 1 = generate from source alpha (no source color picked up, typically brighter); intermediate values interpolate. |
| glow_under_source | float | 0 | 0..1 | 1 = composite the Source input over the glows; 0 = combine the glow over the Source/Background base. Intermediate values blend the two layer orders. |
| light_background | float | 0 | 0..1 | Increases the look of the glow casting light onto the background: replaces Combine with base + base * glow, mixed by this amount. |
| source_opacity | float | 1 | 0..1 | Scales the opacity of the Source input when combined with the glows; does not affect glow generation. |
| bg_brightness | float | 1 | 0..8 (x) | Scales the brightness of the optional Background input. Has no effect when no background input is supplied. |
| invert_matte | bool | false | bool | Inverts the optional Matte input (m -> 1 - m per RGB channel) so the effect applies where the matte was black. |
| opacity | enum | "Normal" | Normal, All Opaque, As Premult | Normal: unpremultiply inputs, process opacity normally. All Opaque: treat the source as fully opaque and force output alpha to 1. As Premult: use stored RGB as premultiplied colors without unpremultiplying. |

## Presets

| Preset | Description |
| --- | --- |
| classic_aura | Sapphire default look: 8-cycle spectral aura lines, width 0.4, brightness 0.8, Screen combine. |
| neon_spiral | Bright wide aura with faster 12-cycle spectrum, strong outer glow and a tight spiral twist. |
| soft_halo | Gentle low-frequency pastel halo with soft outer falloff and slow phase drift. |
| solar_flare | Hot orange additive flare that suppresses red-area glows via Threshold Add Color (#ff0000) and lights the background slightly. |
| bg_aura | Removes the source from the composite (source_opacity 0) so the aura is screened directly over the optional background input. |
| alpha_burst | Generates glows from source alpha only, with boosted glow opacity and 10-cycle spectrum. |
| backlit_source | Puts the glow under the source, lights the background and dims the background slightly. |
| threshold_view | Shows the thresholded emission image used to generate the glow. |

## Defaults, caps and approximations

- **Documented defaults kept:** brightness 0.8, color #ffffff, outer_brightness 1, glow_saturation 1, threshold 0, threshold_add_color #000000, glow_width 0.4, subpixel on, frequency 8, frequency_red/green/blue 1, phase 0, phase_speed 1, phase_red 0.2, phase_green 0.1, phase_blue 0, twist 1, show Result, combine Screen, affect_alpha 1, glow_from_alpha 0, glow_under_source 0, light_background 0, source_opacity 1, bg_brightness 1, invert_matte off, opacity Normal.
- **Output:** `rgba8`, dimensions `same`, premultiplied RGBA.
- **Cost:** 2 passes + final shader; 12-tap gather loop + 4-tap gradient + 1 previous-pass centre tap + source/matte/background samples = about 20 tap positions per pixel (plus 1 for Show Threshold), constant time independent of width/frequency; far inside the 200M fuel budget.
- **Clean-room choices (docs sparse):** the vendor documents the control names, defaults, modes and the description "generates radial colored aura lines following the gradient of the source clip", but not the aura kernel, spectrum formula, tap count/falloff, gradient step or layer compositing algebra. Those are defined above. Frequencies above 64, per-channel frequency above 8, twist beyond ±8, saturation outside 0..4, phases beyond ±16 (main) / ±4 (channel), brightness/outer/bg brightness above 8, affect alpha above 4 and glow width above 4 are clamped by declared bounds and shader clamps.
- **Approximations / omissions:** Mocha mask and tracking controls, Load/Save Preset, Show Glow Width (host UI widget only) and Expand Borders (output dimensions are fixed to `same`) are not implemented. Absence of the optional background/matte inputs is detected per pixel from the all-zero sample because the DSL exposes no input-presence query. The aura orientation uses the gradient of the gathered density field (with frame-centre radial fallback for flat fields) rather than a vector field stored per source pixel, and the radial variation used by Twist is the normalized glow density, not an exact source distance. Subpixel off rounds tap offsets to integer pixels.
