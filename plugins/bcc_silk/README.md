# BCC+ Silk

NinoCut MainFX effect `com.themikudev.mainfx.bcc_silk` - a clean-room remake of the documented Boris FX Continuum 2027 effect **BCC+ Silk** (category BCC Optical Diffusion), implemented only from public research notes and published control descriptions. No Boris FX source code, binaries or presets were used.

## Behavior

Part of BCC Optical Diffusion, BCC+ Silk softens wrinkles, blemishes and fine detail to produce smooth skin textures while retaining detail in coarse features such as the eyes, nose and mouth. Smoothing is edge-aware: pixels whose luminance differs strongly from the center are rejected so strong edges stay sharp. A matte (extracted from the source or supplied through the optional `matte` input) limits where smoothing occurs; the Color Correct group grades the smoothed result.

### Clean-room model and formulas

1. **Unpremultiply** the RGBA source; alpha is preserved in the output.
2. **Matte mask** `m` (0..1, 1 = smoothing allowed):
   - **Matte Enable off**: `m = 1` (whole image).
   - **Matte Enable on, optional `matte` input available**: sample the matte image nearest, rescaled to the source grid; `m = smoothstep(0, 1, luminance(matte))` (white = smoothing occurs).
   - **Matte Enable on, no matte input** ("Extract On"): compute the selected source property and its distance `d` from `Position/100`: Luminance = `|Y - Pos|`; Hue = circular hue distance * 2; Saturation = `|S - Pos|`; Average = `|(R+G+B)/3 - Pos|`; Red/Green/Blue = `|C - Pos|`; Cyan = `|(1-R)*0.5*(G+B) - Pos|`; Magenta = `|(1-G)*0.5*(R+B) - Pos|`; Yellow = `|(1-B)*0.5*(R+G) - Pos|`. Then `m = 1 - smoothstep(lo, hi, d)` with `lo = max(0, Range/100 - 0.25*Blur/100)` and `hi = Range/100 + 0.06 + 0.50*Blur/100`.
   - **Invert** returns `1 - m` in both paths.
3. **Edge-aware detail smoothing** (single shader pass, 5 nearest source taps):
   - `ds = Detail Smoothing/100`; tap radius `r = 1 + 15*ds` pixels; luma range sigma `sigma = 0.05 + 0.10*ds`.
   - Taps: center (weight 1.0) and 4 cross neighbours at `(+r, 0), (-r, 0), (0, +r), (0, -r)` (nearest samples, straight RGB). Neighbour weight `w_i = 0.9 * exp(-(Y_i - Y_center)^2 / (2*sigma^2))`, so edges with large luma differences get almost no weight and stay sharp while fine low-contrast detail is averaged.
   - Smoothed color = weighted average of center + 4 neighbours. Blend amount `amt = ds * m`: `smoothed = mix(source, bilateral, amt)`. Smoothing is skipped entirely when `amt <= 0.0001`.
4. **Color Correct Group** on the smoothed color: hue rotation around Rec.709 luma; saturation scale `1 + v/100`; brightness offset `v/100`; contrast gain `1 + v/100` around 0.5; gamma exponent `2^(-v/100)` (positive lightens midtones); temperature (+ cools/bluer, - warms/redder) per-channel gain (1-0.25t, 1+0.04t, 1+0.25t); Cyan/Magenta adds ±0.18 to R/B and ∓0.18 to G; Red/Green/Blue add 0.25*v to one channel. Values clamp to 0..1.
5. **View = Matte**: diagnostic grayscale `m * alpha`, `A = alpha` (ignores smoothing and Color Correct).
6. **Neutral early-outs** (View = Output): Detail Smoothing = 0 with a neutral Color Correct group, or a fully blocking matte (m = 0) with a neutral Color Correct group, return the source untouched.
7. **Premultiply** by preserved source alpha and clamp to RGBA8.

`gpu_rendering` is accepted for control parity only; all options run the same deterministic RGBA8 WASM path. Mocha / Pixel Chooser masks, Compare Mode and Beat Reactor are host-level Continuum features and are not implemented.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| view | enum | "Output" | Output, Matte | Output = final result; Matte = active smoothing matte (white = smoothing). |
| detail_smoothing | float | 50 | 0..100 percent | Level of fine-detail smoothing (0 = off, 100 = 16 px radius, full blend). |
| hue | float | 0 | -180..180 degrees | Hue rotation. |
| saturation | float | 0 | -100..100 percent | Saturation scale. |
| brightness | float | 0 | -100..100 percent | Additive brightness. |
| contrast | float | 0 | -100..100 percent | Contrast around 0.5. |
| gamma | float | 0 | -100..100 percent | Gamma (positive lightens). |
| temperature | float | 0 | -100..100 percent | + cooler/bluer, - warmer/redder. |
| cyan_magenta | float | 0 | -100..100 percent | + magenta, - cyan. |
| red / green / blue | float | 0 | -100..100 percent | Per-channel offsets. |
| matte_enable | bool | false | bool | Enables the matte limit (white = smoothing occurs). |
| extract_on | enum | "Luminance" | Luminance, Hue, Saturation, Average, Red, Green, Blue, Cyan, Magenta, Yellow | Source property used to extract the matte (ignored when the matte input is connected). |
| matte_position | float | 50 | 0..100 percent | Center value of the extracted matte band. |
| matte_range | float | 50 | 0..100 percent | Half-width of the matte band. |
| matte_blur | float | 10 | 0..100 percent | Softens the matte band edge. |
| matte_invert | bool | false | bool | Inverts the matte. |
| gpu_rendering | enum | "Default" | Default, 16 Bit Float, 32 Bit Float, Disabled | Documented BCC preference; no output difference in NinoCut WASM. |

### Optional input

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| matte | matte | false | Optional matte image: nearest sampled, rescaled to source dimensions, Rec.709 luminance = smoothing mask (white = smoothing occurs) when Matte Enable is on. |

## Presets

`natural_skin`, `smooth_portrait`, `bridal_silk`, `editorial_detail`, `full_silk`, `highlight_matte`, `matte_view`.

## Defaults, fidelity notes, limits and fuel

The official documentation lists the controls (View, Detail Smoothing, Color Correct Group, Matte Group) but publishes no numeric defaults, ranges or internal algorithm. All numeric defaults, the 5-tap edge-aware cross filter, the luma-range weight, the matte band extraction formulas and the Color Correct formulas are clean-room choices. A production skin-smoothing filter uses wide multi-pass edge-aware kernels; NinoCut keeps a compact single-pass 5-tap cross with luma-range rejection, documented as an approximation. `matte_blur` softens the matte ramp width rather than adding a spatial blur pass. When the optional `matte` input is connected, its luminance is used directly as the matte (Position/Range/Blur only affect the extracted-source path), which is a documented clean-room extension.

Performance: single shader pass; at most 5 nearest source taps (center + 4 cross neighbours, loop skipped when smoothing amount <= 0.0001) plus 1 nearest matte-input sample when a matte input is connected. Fuel stays well inside the SDK 1.8.0 budget (200,000,000 base + 1024 per source pixel, capped at 2,000,000,000) for all normal frame sizes.
