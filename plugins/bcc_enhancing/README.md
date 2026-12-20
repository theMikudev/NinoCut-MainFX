# BCC+ Enhancing

NinoCut MainFX clean-room effect `com.themikudev.mainfx.bcc_enhancing`, a reimplementation of **BCC+ Enhancing** in Boris FX Continuum 2027, category **BCC Color and Tone**.

Independent clean-room remake based only on public research documentation (`research/parts/third_continuum.md` and `research/docs/bcc/bcc-enhancing.md`). No vendor source, binaries, presets or assets are used; not affiliated with or endorsed by Boris FX. Product names describe compatibility intent only.

## Documented behavior
Public documentation describes selectively enhancing any color so it pops with little or no effect on other colors. Controls: View (Output / Gradient matte preview), Enhancing (adjusts saturation of red, green or blue hues), Matte Presets (Red, Green, Blue, Custom), Hue color picker (active for Custom), Range (narrow to wide hue matte), Blur (softens the matte), Mix with Original and GPU Rendering. Vendor numeric defaults, ranges, matte formulas and presets are not published.

## Clean-room formula
1. **Unpremultiply** and clamp RGB 0..1. Compute HSV saturation `sat = (max - min) / max` and HSL-style hue `H` in degrees.
2. **Matte center.** Red = 0, Green = 120, Blue = 240 degrees; Custom = HSL hue of the `hue` color parameter.
3. **Circular hue distance.** `d = |mod(H - center + 180, 360) - 180|` in 0..180 degrees.
4. **Matte range.** `half_width = 8 + 112 * range/100` degrees (8..120 degrees).
5. **Matte blur approximation.** The vendor uses a spatial matte blur; this clean-room shader stays direct per-pixel and instead reshapes the hue-matte feather: `inner = half_width * mix(0.65, 0.05, blur/100)`. The matte is `1 - smoothstep(inner, half_width, d)`, so higher Blur makes the hue falloff progressively softer without sampling neighbors.
6. **Achromatic fade.** Multiply by `smoothstep(0.03, 0.18, sat)` so near-gray pixels, whose hue is unstable, barely respond.
7. **Output view.** Let `e = enhancing/100`. For pixels with matte > 0, scale chroma around Rec.709 luma `L`:
   - positive `e`: `scale = 1 + 2 * e * matte` (up to 3x at +100 with matte 1);
   - negative `e`: `scale = 1 + e * matte` (down to 0, fully desaturating fully matched pixels at -100).
   `out = clamp(L + (rgb - L) * scale, 0, 1)`, then blend with source by Mix with Original. Pixels with matte 0 stay untouched.
8. **Gradient view.** Output grayscale matte `(matte, matte, matte)`; Mix is ignored.

Defaults (Output, Enhancing 0) are an exact identity. Output early-outs when Enhancing is 0 or Mix is 100. `gpu_rendering` is accepted for parity only.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| view | enum | Output | Output, Gradient | Result or grayscale matte preview. |
| enhancing | float | 0 | -100..100 % | Saturation change for matched hues; positive boosts, negative mutes. |
| matte_preset | enum | Red | Red, Green, Blue, Custom | Matte hue preset. |
| hue | color | #ff3b30 | color | Custom matte center color (used only when presets = Custom). |
| range | float | 40 | 0..100 % | Hue matte half-width 8..120 degrees. |
| blur | float | 0 | 0..100 % | Softness of the matte feather (per-pixel approximation). |
| mix_with_original | float | 0 | 0..100 % | Output view: 0 = full effect, 100 = original. |
| gpu_rendering | enum | Default | Default, 16 Bit Float, 32 Bit Float, Disabled | Compatibility only. |

All float controls and the hue color are animatable; enums are static.

## Presets
`neutral`, `red_pop`, `green_boost`, `blue_boost`, `sky_blue_selective`, `custom_orange_glow`, `custom_purple_boost`, `selective_mute_red`, `broad_color_pop`, `gradient_preview`, `half_mix_green`. Presets are NinoCut clean-room choices, not vendor factory presets.

## Alpha and color handling
RGB is processed unpremultiplied and re-premultiplied by unchanged alpha. Gradient view is also premultiplied, so transparent pixels remain transparent. Output is clamped RGBA8 at source dimensions.

## Fuel, limits and approximations
- Single-pass direct per-pixel shader: zero texture taps, zero loops, zero buffers, zero extra inputs. Fuel cost is a small constant per pixel; deterministic, non-temporal. Pixels outside the matte keep their source channels untouched.
- The real BCC+ matte blur is spatial; here Blur is a clean-room per-pixel feather control, so results are not pixel-identical to Continuum. The matte shape, achromatic fade, saturation scaling and all numeric ranges/defaults/presets are clean-room choices.
- `gpu_rendering`, Mocha/Pixel Chooser masks, FX Editor and Compare Mode are host features not implemented as visual paths.

## Build
`Build.exe --dir plugins\bcc_enhancing --check --json`, then `Build.exe --dir plugins\bcc_enhancing --out <path>\plugin.wasm --no-package --json`.

License MIT. Original NinoCut DSL v3 shader; clean-room from public documentation only.
