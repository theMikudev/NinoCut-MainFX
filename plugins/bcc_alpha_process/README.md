# BCC Alpha Process

NinoCut MainFX effect `com.themikudev.mainfx.bcc_alpha_process` (catalog `fx-bcc-bcc-alpha-process`). Clean-room remake of the documented **Boris FX Continuum 2027 -> BCC Key and Blend -> BCC Alpha Process** filter, written only from public research notes (`research/docs/bcc/bcc-alpha-process.md`, `research/parts/third_continuum.md`, `research/docs/shared_bcc.md`). No vendor source code, binaries, or presets were used.

## Function (documented)

BCC Alpha Process blurs an image's alpha channel, applies levels and gamma correction to the blurred matte, composites that processed alpha with the initial alpha using an Apply Mode (with Apply Mix toward Normal), and optionally softens the result with Post Blur. It can show the matte alone through View Matte and blend the result back with the source through Mix with Original.

## Clean-room model (explicit NinoCut definition)

Vendor documentation lists the 12 controls qualitatively and publishes no formulas, numeric ranges, defaults, kernel shapes, or the list of Apply Mode options. Every numeric range/default, the kernel family, the individual Apply Mode formulas, and `Lock Blurriness` behavior below are explicit clean-room choices.

### Pipeline

1. **Pre-blur alpha** with a separable horizontal pass then vertical pass, bilinear clamped edges (no extra border alpha).
   - `sigma_x = clamp(horizontal_blur, 0, 50)` px.
   - `sigma_y = sigma_x` when `lock_blurriness` is on, else `clamp(vertical_blur, 0, 50)` px.
   - If an axis sigma is `<= 0.001`, that axis is an exact pass-through (no taps).
2. **Levels and gamma** on the pre-blurred alpha `b`:
   - `B = clamp(black_level, 0, 1)`, `W = clamp(white_level, 0, 1)`.
   - If `W > B`: `t = clamp((b - B) / (W - B), 0, 1)`; otherwise a hard threshold `t = (b >= W) ? 1 : 0`.
   - `G = clamp(gamma, 1, 400)` (percent, default 100): `p = pow(t, 100 / G)`. Gamma above 100 lightens midtones, below 100 darkens them.
3. **Apply Mode** combines processed alpha `p` (top/source) with original source alpha `o` (backdrop):
   - Normal: `p` (original alpha is not combined).
   - Add: `clamp(p + o)`; Subtract: `clamp(p - o)`; Multiply: `p*o`; Screen: `p + o - p*o`; Darken: `min(p,o)`; Lighten: `max(p,o)`; Difference: `abs(p - o)`.
   - Overlay: `o <= 0.5 ? 2*p*o : 1 - 2*(1-p)*(1-o)` (backdrop `o`).
   - Soft Light: standard W3C/Photoshop soft-light with backdrop `o`, source `p`.
   - Hard Light: `p <= 0.5 ? 2*p*o : 1 - 2*(1-p)*(1-o)`.
   - All results clamp to 0..1.
4. **Apply Mix**: `am = clamp(apply_mix, 0, 100)/100`, `a1 = mix(p, selected_mode, am)`. With Apply Mode = Normal, `a1 = p` (Apply Mix has no effect), matching the documented note.
5. **Post Blur**: separable horizontal then vertical alpha blur of `a1` with sigma `clamp(post_blur, 0, 50)` px; 0 is an exact pass-through.
6. **Output**:
   - **View Matte on:** `r = g = b = matte`, `a = 1` (opaque grayscale, Mix with Original bypassed).
   - **View Matte off:** source straight color `S = rgb/a` (0 when `a = 0`) is re-premultiplied by the final matte: filtered RGB = `S * matte`, alpha = `matte`. Then Mix with Original `m = mix_with_original/100` blends filtered premultiplied RGBA (0) with the untouched source RGBA (100).

### Blur Quality kernels (variance-matched to `sigma^2`, bilinear taps)

Let `q` be the `blur_quality` enum index and `k` the integer tap index. Each pass runs one fixed 7-iteration loop `k = -3..3` and skips taps outside the kernel support. Weights sum to 1 and offsets are `k * step(q) * sigma` so the discrete kernel variance equals `sigma^2`.

| Quality | Taps | Weights (center, ±1, ±2, ±3) | Step |
| --- | --- | --- | --- |
| Pyramid (default) | 3 (k=-1..1) | 0.5, 0.25 | 1.4142136 |
| Pyramid Smoother | 5 (k=-2..2) | 0.375, 0.25, 0.0625 | 1.0 |
| Gaussian Low | 3 (k=-1..1) | 0.4518628, 0.2740686 | 1.350689 |
| Gaussian Medium | 5 (k=-2..2) | 0.4026199, 0.2442013, 0.0544887 | 1.040138 |
| Gaussian High | 7 (k=-3..3) | 0.399051, 0.242036, 0.054005, 0.004433 | 1.002053 |
| Gaussian Higher | 7 (k=-3..3) | same 7-tap Gaussian | 1.042135 (1.002053 × 1.04) |
| Gaussian Highest | 7 (k=-3..3) | same 7-tap Gaussian | 1.082217 (1.002053 × 1.08) |

The vendor docs say Gaussian Low..Highest increase quality and cost; NinoCut keeps at most 7 taps per pass and lets the three highest tiers widen the variance-matched 7-tap footprint by 0%, 4% and 8% as a deterministic quality distinction. Pyramid is chosen as the default because the docs describe it as the fastest generally adequate option; no vendor default is published.

### Clean-room control choices / omissions

- `lock_blurriness` is documented only as "Locks the blurring to a horizontal scale." NinoCut implements it as vertical sigma following horizontal sigma; off uses `vertical_blur` independently.
- Gamma is a 1..400 percent slider defaulting to 100 per the documented description ("Increasing Gamma from the default of 100 lightens...").
- Apply Mode options are not enumerated in the consulted Alpha Process page; the 11 modes above are the clean-room subset. Mocha, Pixel Chooser, Compare Mode, FX Browser presets and other host-level Continuum features are outside a sandboxed WASM effect and not implemented. No extra image inputs are declared.
- Source RGB is treated as premultiplied input (NinoCut ABI): straight color is recovered by dividing by original alpha, then re-premultiplied by the processed alpha. Alpha is processed only from the alpha channel; RGB is not blurred or graded.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| lock_blurriness | bool | false | bool | When on, Vertical Blur follows Horizontal Blur. |
| horizontal_blur | float | 0 | 0..50 px | Horizontal alpha pre-blur sigma. |
| vertical_blur | float | 0 | 0..50 px | Vertical alpha pre-blur sigma (ignored when locked). |
| black_level | float | 0 | 0..1 | Alpha at/below this becomes 0. |
| white_level | float | 1 | 0..1 | Alpha at/above this becomes 1. |
| gamma | float | 100 | 1..400 | Gamma percent; `pow(t, 100/gamma)`. |
| apply_mode | enum | "Normal" | Normal, Add, Subtract, Multiply, Screen, Darken, Lighten, Difference, Overlay, Soft Light, Hard Light | How processed alpha combines with original alpha. |
| apply_mix | float | 100 | 0..100% | Mix selected Apply Mode (100) with Normal processed alpha (0). |
| post_blur | float | 0 | 0..50 px | Alpha blur after levels/Apply Mode. |
| blur_quality | enum | "Pyramid" | Pyramid, Pyramid Smoother, Gaussian Low, Gaussian Medium, Gaussian High, Gaussian Higher, Gaussian Highest | Kernel for pre-blur and Post Blur. |
| view_matte | bool | false | bool | Output opaque grayscale matte only. |
| mix_with_original | float | 0 | 0..100% | 0 = filtered, 100 = untouched source. |

## Presets

| Preset | Description |
| --- | --- |
| `soft_edges` | Gentle 3 px alpha soften with slightly lifted black level. |
| `choke_core` | 4 px pre-blur, raised Black Level and lowered White Level tighten the matte. |
| `expand_soft` | Screen combine and small Post Blur expand a thin matte. |
| `post_soften` | No pre-blur; levels only, then 6 px Gaussian Medium Post Blur. |
| `view_matte` | 4 px blur + contrast levels shown as opaque matte. |
| `horizontal_streak` | Horizontal-only 12 px Pyramid Smoother blur. |
| `multiply_core` | Multiply processed alpha with original alpha, 1 px Post Blur. |
| `half_mix` | Filtered alpha mixed 50% back with the original layer. |

## Performance and fuel

Four linear alpha passes (`ap_h`, `ap_v`, `ap_ph`, `ap_pv`) plus the final shader. Each pass performs at most 7 bilinear alpha taps (24 taps/pixel with Pyramid default: 3+3+3+3), and zero taps along any axis whose sigma is `<= 0.001` (early-out). Only one channel is sampled per tap. The final shader is closed-form. This is far below the host fuel formula `min(2,000,000,000, 200,000,000 + 1024 * width * height)` at any resolution. Output is RGBA8 at source dimensions, deterministic and non-temporal.

## Build

`Build.exe --dir plugins\bcc_alpha_process --check --json` then `Build.exe --dir plugins\bcc_alpha_process --out <wave6>\bcc_alpha_process\plugin.wasm --no-package --json`.

License MIT. Original NinoCut DSL v3 shader; clean-room from public documentation. Results are an approximation and not pixel-identical to Boris FX Continuum.
