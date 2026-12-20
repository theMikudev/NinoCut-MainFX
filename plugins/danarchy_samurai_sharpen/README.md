# Samurai Sharpen

NinoCut MainFX clean-room effect `com.themikudev.mainfx.danarchy_samurai_sharpen` (Digital Anarchy Samurai Sharpen approximation, slug `danarchy_samurai_sharpen`, type effect).

## Clean-room note

Digital Anarchy Samurai Sharpen is an edge-aware sharpening plug-in. The public 2016 manual documents Amount, Radius, Edge Mask Strength, Show Sharpening, Shadow Mask (Black Level, Black MidPoint, White MidPoint, White Level), Highlight Mask (same four controls), Show Mask, Layer As Mask, Blend Shadow Opacity and Blend Highlight Opacity. Edges gain a lighter side and a darker side; the masks restrict sharpening to significant edges and protect dark/noisy shadows and bright highlights. The manual explicitly says specific kernels, formulas, thresholds, defaults and ranges are not published ("really a modified Curves filter" describes the mask section). Every kernel, curve, constant, range, default, preset and view behavior here is an original clean-room choice; no vendor code, presets or assets were used.

## Behavior

- **Kernel (5 taps, nearest sampling)**: center pixel plus four nearest neighbors at `(-r, 0), (+r, 0), (0, -r), (0, +r)` with `r = radius` clamped 0.5..4 px. All neighbors are unpremultiplied by their own sampled alpha before computing straight RGB and Rec.709 luma (`0.2126 R + 0.7152 G + 0.0722 B`); transparent neighbors contribute straight RGB 0. The center is unpremultiplied by source alpha `sa`. Per-channel detail is `delta_c = (amount/100) * (center_c - average4_c)`.
- **Edge Mask Strength**: edge magnitude `e = hypot((luma_right - luma_left)*0.5, (luma_down - luma_up)*0.5)`. If `edge_mask_strength <= 0.25`, edge mask `em = 1` (flat and noisy areas sharpen). Otherwise `thr = edge_mask_strength*0.015` (strength 10 -> 0.15, 15 -> 0.225, 20 -> 0.30) and `em = smoothstep(thr, thr + 0.10, e)`; areas without significant edges are masked out.
- **Shadow and Highlight Mask curves (inverted U)**: when no optional `mask` input is connected, each enabled curve is evaluated on center luma `L` with four controls (Black Level `bl`, Black MidPoint `bm`, White MidPoint `wm`, White Level `wl`):
  `curve = (bm > bl ? smoothstep(bl, bm, L) : step(bl, L)) * (wl > wm ? 1 - smoothstep(wm, wl, L) : 1 - step(wm, L))`.
  Below `bl` the curve is 0 (protected), it ramps to 1 at `bm`, stays 1 through `wm`, then falls to 0 at `wl`. Shadow Mask (enabled by default: bl 0.06, bm 0.16, wm 0.80, wl 0.98) protects dark/noisy areas; Highlight Mask (enabled by default: bl 0.02, bm 0.20, wm 0.80, wl 0.94) protects bright highlights. Enabled curves multiply into the luminance mask `lm`; if both are disabled, `lm = 1`. Degenerate parameter orderings fall back to steps.
- **Layer As Mask**: if the optional `mask` input is connected, its nearest-sampled premultiplied Rec.709 luma at `(x,y)` replaces both built-in curves (`lm = clamp(luma(mask_premul), 0, 1)`): white = full sharpening, black = none, gray = proportional.
- **Asymmetric halo blending**: the final weight is `gain = em * lm`. For each channel `delta = (amount/100) * (center - average4) * gain`; if `delta > 0` (center lighter than neighbors: bright highlight-side halo) it is scaled by `blend_highlight_opacity/100`; if `delta <= 0` (center darker: dark shadow-side halo) it is scaled by `blend_shadow_opacity/100`. Output straight RGB is `clamp(center + delta, 0, 1)`, premultiplied by source alpha `sa`, alpha unchanged.
- **Views**: `show_mask` outputs `lm` as opaque grayscale (white = full sharpening) with zero neighbor taps. `show_sharpening` outputs the edge mask `em` as opaque grayscale (black = no sharpening, brighter = stronger edge) and takes precedence when both view checkboxes are on. Following the manual, Show Sharpening reflects the Sharpen-section edge mask; the Mask section still gates actual sharpening.
- **Early-outs**: normal sharpening skips all 4 neighbor taps when `amount <= 0.0001`, `sa <= 0.0001`, or `lm <= 0.0001` (returns clamped source). `show_mask` alone needs 0 neighbor taps. Border pixels use clamped `sample_*` coordinates. Deterministic; no loops, state or clock.

## Parameters

| Name | Type | Default | Range | Group | Description |
| --- | --- | --- | --- | --- | --- |
| `amount` | float | `80` | 0..300 % | Sharpen | Strength of the high-pass detail delta. 0% early-outs to source. |
| `radius` | float | `1.0` | 0.5..4 px | Sharpen | Neighbor tap distance for the 5-tap cross kernel (nearest sampling). |
| `edge_mask_strength` | float | `5` | 0..20 | Sharpen | Edge threshold; higher values sharpen only stronger edges; <= 0.25 gives edge mask 1. |
| `show_sharpening` | bool | `false` | true/false | Sharpen | Opaque grayscale edge-mask view; takes precedence over Show Mask. |
| `enable_shadow_mask` | bool | `true` | true/false | Shadow / Highlight Mask | Enables the shadow inverted-U curve. |
| `shadow_black_level` | float | `0.06` | 0..1 | Shadow / Highlight Mask | Dark-end protection level (0 in mask at/below this luma). |
| `shadow_black_midpoint` | float | `0.16` | 0..1 | Shadow / Highlight Mask | Luma where the ramp reaches full white. |
| `shadow_white_midpoint` | float | `0.80` | 0..1 | Shadow / Highlight Mask | Luma where the upper falloff begins. |
| `shadow_white_level` | float | `0.98` | 0..1 | Shadow / Highlight Mask | High-end protection level (0 at/above this luma). |
| `enable_highlight_mask` | bool | `true` | true/false | Shadow / Highlight Mask | Enables the highlight inverted-U curve. |
| `highlight_black_level` | float | `0.02` | 0..1 | Shadow / Highlight Mask | Dark-end level of the highlight mask. |
| `highlight_black_midpoint` | float | `0.20` | 0..1 | Shadow / Highlight Mask | Luma where its ramp reaches full white. |
| `highlight_white_midpoint` | float | `0.80` | 0..1 | Shadow / Highlight Mask | Luma where highlight protection starts. |
| `highlight_white_level` | float | `0.94` | 0..1 | Shadow / Highlight Mask | Luma where highlight protection reaches full black. |
| `show_mask` | bool | `false` | true/false | Shadow / Highlight Mask | Opaque grayscale view of the combined luminance/layer mask. |
| `blend_shadow_opacity` | float | `100` | 0..100 % | Blend | Scales negative (darkening) detail deltas. |
| `blend_highlight_opacity` | float | `100` | 0..100 % | Blend | Scales positive (brightening) detail deltas. |

## Presets

| Preset | Description |
| --- | --- |
| `subtle_detail` | Amount 45%, Radius 1, Edge Mask Strength 6, both built-in masks on, 100/100 halo blend. |
| `portrait_skin` | Amount 65%, Radius 1.5, Edge Mask Strength 12, Shadow blend 50%, Highlight blend 75%. |
| `crisp_edges` | Amount 110%, Radius 1, Edge Mask Strength 4, 100/100 halo blend. |
| `clarity_large` | Amount 55%, Radius 4, Edge Mask Strength 2, built-in masks off (local-contrast look). |
| `halo_guard` | Amount 90%, Radius 2, Edge Mask Strength 8, Shadow/Highlight blend 45% each. |
| `show_edges` | Show Sharpening view, Amount 80%, Radius 1, Edge Mask Strength 5. |

## Inputs and output

Implicit `source` plus optional `mask` (`role: matte`, nearest sampled, `--effect-input mask=<image>`). When connected, `mask` luma replaces both built-in Shadow/Highlight curves. Output is `rgba8`, dimensions `same`, premultiplied RGBA.

## Approximations, caps and fuel

- **Kernel cap**: the vendor supports radii well beyond normal sharpening (its manual mentions Radius 15 as clarity-like). This NinoCut SDK port caps `radius` to 0.5..4 px and uses one 4-neighbor cross (5 taps total including center, nearest sampling only) so per-pixel fuel stays bounded; there are no diagonals, Gaussian pre-blur or multi-pass blurs. Fractional radii select nearest pixel cells. Large-radius clarity is approximated by Radius 4 + low Edge Mask Strength.
- **Edge mask**: the manual compares Edge Mask Strength to an unsharp threshold and notes values 0, 10, 15 and 20; this port uses the luma-gradient curve with `thr = strength*0.015` and a fixed 0.10 transition, and treats values <= 0.25 as edge mask 1 (flat/noisy areas sharpen).
- **Shadow/Highlight masks**: the manual says the mask section is "really a modified Curves filter" on grayscale with inverted-U ends at black (protected) and white mid-tones (sharpened) and calls the four controls Levels and Mid-Points. This port models each as a smoothstep low ramp + smoothstep high falloff and multiplies enabled masks. Defaults, parameter ordering, degenerate fallbacks and the fact that Highlight uses the same inverted-U formula are clean-room choices. Layer As Mask is the optional `mask` input luma.
- **Halo blend**: independent highlight/shadow opacity is approximated by branching on the sign of each channel's detail delta (positive brightening = highlight halo, negative darkening = shadow halo). The manual describes this control as subtle and does not publish a formula.
- **Views**: Show Mask shows the combined luminance/layer mask; Show Sharpening takes precedence and shows the edge mask alone. The manual does not state precedence, and only says masked-out areas receive no sharpening even if Show Sharpening indicates an edge.
- **Fuel**: normal path ≤4 nearest neighbor taps (each 4 channel reads; center already loaded) plus optional 1 layer-mask tap set; zero loops. Early-outs: amount 0, alpha 0, or luminance/layer mask 0 skip all neighbor taps (0 extra taps); Show Mask alone uses 0 extra taps (or 1 mask tap when a layer mask is connected). Show Sharpening uses 4 neighbor taps. Low bounded cost at any frame size within host limits.
- **SDK**: built with NinoCut plugin SDK 1.8.0.
