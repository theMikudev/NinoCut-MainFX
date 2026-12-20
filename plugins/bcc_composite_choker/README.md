# BCC Composite Choker

NinoCut MainFX effect `com.themikudev.mainfx.bcc_composite_choker` (catalog `fx-bcc-bcc-composite-choker`). Clean-room remake of the documented **Boris FX Continuum 2027 -> BCC Key and Blend -> BCC Composite Choker** filter, written only from public research notes (`research/docs/bcc/bcc-composite-choker.md`, `research/parts/third_continuum.md`, `research/docs/shared_bcc.md`). No vendor source code, binaries, or presets were used.

## Function (documented)

BCC Composite Choker contracts or expands matte edges with two Choke controls and combines them through Output: **Choke 1**, **Mix**, **Difference** (outline), **Subtract Difference**, or **Choke 2**. **Post Blur** softens the matte using a **Blur Quality** choice (Gaussian Low/Medium/High/Higher/Highest, Pyramid, Pyramid Smoother). The **Region Parameter Group** restricts the effect to a rectangle (**Region of Interest Top-Left**, **Bot-Right**, **Region Blend**) and can display the matte (**View Matte**).

## Clean-room model (explicit NinoCut definition)

The official page lists controls qualitatively and publishes no formulas, numeric defaults/ranges, or kernel weights. The following deterministic model is used.

### Pipeline

1. **Choke 1 and Choke 2 mattes.** Each choke starts from source alpha `o` and applies bounded separable cross morphology (horizontal then vertical, bilinear clamped taps). Choke `c = clamp(choke_n, -50, 50)`, radius `r = |c|` px. If `r < 0.5` the choke is an exact pass-through. Otherwise step `st = max(1, r/5)`, tap count `nt = ceil(r/st)` (at most 11 taps per axis). Positive `c` **tightens** the matte (erode = min over the cross taps); negative `c` **expands** it (dilate = max). This matches the documented "Positive Choke values tighten ... negative values pull the matte away".
2. **Output combination** for the two choked mattes `m1`, `m2` and original alpha `o`:
   - **Choke 1** (default): `m1`.
   - **Mix**: `0.5 * (m1 + m2)` (equal blend; no separate mix-amount control is documented).
   - **Difference**: `|m1 - m2|` — aligns with the documented outline effect.
   - **Subtract Difference**: `clamp(o - |m1 - m2|, 0, 1)` — the chokes' difference band is subtracted from the original alpha.
   - **Choke 2**: `m2`.
3. **Post Blur** (after combination): separable horizontal then vertical blur of the combined matte with sigma `clamp(post_blur, 0, 50)` px. `<= 0.001` is an exact pass-through and skips the tap loops. Kernels are variance-matched to sigma² and use bilinear clamped taps; weights sum to 1 (table below). Blurring is applied to the already-combined matte, so Difference/Subtract Difference outlines soften consistently.
4. **Region of Interest.** Corners are vec2 normalized frame coordinates `[x, y]` (origin top-left), clamped 0..1 and ordered by min/max, defaults `[0,0]`–`[1,1]` (whole frame). For pixel-center normalized coordinates `px=(x+0.5)/width`, `py=(y+0.5)/height`, inside distance `d = min(px-x0, x1-px, py-y0, y1-py)`. If `d < 0`: mask 0. Feather width `fw = (region_blend/100) * 0.5 * min(x1-x0, y1-y0)`; mask = 1 when `fw <= 0.000001`, else `smoothstep(0, fw, d)`. Final matte = `mix(o, combined_blurred, mask)`: outside the region the original matte is untouched.
5. **View / Output.**
   - **View Matte on:** `r = g = b = final_matte`, `a = 1` (opaque grayscale, Mix with Original bypassed).
   - **View Matte off:** straight source color `S = rgb/a` (0 when `a=0`) is re-premultiplied by `final_matte`: filtered RGBA = `(S * final_matte, final_matte)`. Then **Mix with Original** `m = mix_with_original/100` blends filtered premultiplied RGBA (0) with untouched source RGBA (100).
   - Clamp 0..1, output RGBA8, same dimensions.

### Blur Quality kernels (same clean-room family as BCC Alpha Process)

| Quality | Taps | Weights (center, ±1, ±2, ±3) | Step |
| --- | --- | --- | --- |
| Pyramid (default) | 3 (k=-1..1) | 0.5, 0.25 | 1.4142136 |
| Pyramid Smoother | 5 (k=-2..2) | 0.375, 0.25, 0.0625 | 1.0 |
| Gaussian Low | 3 (k=-1..1) | 0.4518628, 0.2740686 | 1.350689 |
| Gaussian Medium | 5 (k=-2..2) | 0.4026199, 0.2442013, 0.0544887 | 1.040138 |
| Gaussian High | 7 (k=-3..3) | 0.399051, 0.242036, 0.054005, 0.004433 | 1.002053 |
| Gaussian Higher | 7 (k=-3..3) | same 7-tap Gaussian | 1.042135 |
| Gaussian Highest | 7 (k=-3..3) | same 7-tap Gaussian | 1.082217 |

The three highest Gaussian tiers use the 7-tap variance-matched footprint with a 0%, 4%, 8% wider step, a deterministic clean-room distinction (no vendor kernels are published). Pyramid is the default because the docs call it the fastest generally adequate option; no vendor default is published.

### Clean-room choices and omissions

- Choke range -50..50 px per choke; choke 0 defaults; Post Blur 0..50 px default 0; blur_quality default Pyramid; Region Blend 0..100% default 0; full-frame region default; Mix with Original default 0 (shared BCC control mentioned in shared notes; accepted even though the Composite Choker control table does not list it).
- Region corners are normalized `vec2` coordinates because the docs give no units. Region Blend is implemented as inward edge feathering in normalized frame units rather than a pixel blur.
- Subtract Difference is defined as `clamp(original_alpha - |m1 - m2|, 0, 1)`; Mix uses an equal 0.5 blend.
- Mocha/Pixel Chooser, Compare Mode and host-level Continuum features are not implemented. No extra inputs are declared.

## Inputs

None beyond the implicit `source` input.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| choke_1 | float | 0 | -50..50 px | First choke; positive tightens, negative expands. |
| output | enum | "Choke 1" | Choke 1, Mix, Difference, Subtract Difference, Choke 2 | How the two choke mattes are combined. |
| choke_2 | float | 0 | -50..50 px | Second choke used by Mix, Difference and Choke 2. |
| post_blur | float | 0 | 0..50 px | Separable matte blur after combination. |
| blur_quality | enum | "Pyramid" | Pyramid, Pyramid Smoother, Gaussian Low, Gaussian Medium, Gaussian High, Gaussian Higher, Gaussian Highest | Post Blur kernel. |
| region_of_interest_top_left | vec2 | [0,0] | normalized [x,y], clamped 0..1 | Top-left ROI corner. |
| region_of_interest_bot_right | vec2 | [1,1] | normalized [x,y], clamped 0..1 | Bottom-right ROI corner. |
| region_blend | float | 0 | 0..100% | Inward feather width of ROI edges. |
| view_matte | bool | false | bool | Show final region-gated matte opaque grayscale. |
| mix_with_original | float | 0 | 0..100% | 0 = filtered, 100 = untouched source. |

## Presets

| Preset | Description |
| --- | --- |
| `choke_in_2` | Tighten matte 2 px with Choke 1. |
| `choke_in_5_soft` | Tighten 5 px and Post Blur 2 px (Pyramid). |
| `expand_3` | Expand matte 3 px. |
| `mix_chokes` | Average +4 px and -4 px chokes (Mix). |
| `difference_outline` | Outline from +4/-4 difference with 1 px Post Blur. |
| `subtract_difference` | Remove 4 px difference band from original alpha. |
| `choke2_soft` | Choke 2 +6 px with 3 px Gaussian Medium Post Blur. |
| `region_choke` | 5 px choke inside normalized [0.25..0.75] with 20% Region Blend. |
| `matte_view` | 3 px tightened matte shown as opaque grayscale. |
| `half_mix` | Choked/softened result mixed 50% with original. |

## Performance and fuel

Six linear alpha passes (`cc_h1`, `cc_v1`, `cc_h2`, `cc_v2`, `cc_bh`, `cc_bv`) plus the final shader. Each choke pass uses at most 11 bilinear alpha taps and early-outs to the center value when its |choke| < 0.5; the Post Blur horizontal pass combines the two chokes and original alpha per tap with at most 7 taps (each tap reads 2 pass alpha values + source alpha), and the vertical pass uses at most 7 taps. Worst case: 4×11 + 7×3 + 7 ≈ 72 alpha reads/pixel when both chokes are active and Post Blur is nonzero; with defaults all loops are skipped (center samples only, 6 passes + closed-form shader). Well within the host fuel formula `min(2,000,000,000, 200,000,000 + 1024 * width * height)` at any resolution. Deterministic, non-temporal, RGBA8 at source dimensions.

## Build

`Build.exe --dir plugins\bcc_composite_choker --check --json` then `Build.exe --dir plugins\bcc_composite_choker --out <wave6>\bcc_composite_choker\plugin.wasm --no-package --json`.

License MIT. Original NinoCut DSL v3 shader; clean-room from public documentation. Results are an approximation and not pixel-identical to Boris FX Continuum.
