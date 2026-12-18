# Eyedropper Fill

NinoCut MainFX effect `com.themikudev.mainfx.eyedropper_fill` (After Effects 27.0.1 Generate -> Eyedropper Fill, formerly Color Picker; catalog `fx-native-eyedropper-fill`).

Eyedropper Fill samples a color around **Sample Point** within **Sample Radius** and applies the sampled color to the layer. Adobe documents Sample Point, Sample Radius, Average Pixel Color (Skip Empty, All, All Premultiplied, Including Alpha), Maintain Original Alpha, and Blend With Original (higher values reduce the effect; 100% leaves no visible result and 0% prevents the original from showing through), but no numeric defaults or exact sampling grid.

## Behavior

- **Sampling grid (capped):** Sample Point is a normalized vec2 converted to pixels `S = (sample_point.x*width, sample_point.y*height)`. The circle of radius `R = clamp(sample_radius, 0, 512)` pixels around `S` is sampled on a **9x9 grid** (81 candidate taps; only cell centers inside the circle are used, giving 49-69 taps for typical radii and 1 center tap when R is near 0). Grid offsets are `ox = ((ix + 0.5)/9 * 2 - 1) * R`, `oy = ((iy + 0.5)/9 * 2 - 1) * R` for `ix, iy = 0..8`, kept when `ox^2 + oy^2 <= R^2`. Each tap is a bilinear source sample at `(Sx + ox, Sy + oy)` with clamped addressing. For `R = 0` only the center tap is evaluated. The 9x9 grid is a NinoCut cap that keeps sampling deterministic and cheap.
- **One-time evaluation:** Sampling is done once per frame in a preparation pass at pixel (0,0) and the resulting straight RGB + fill alpha are stored in shared buffer slots `ed_col[0..3]`; every pixel of the final shader then simply fills with that color, so render cost is independent of the number of taps.
- **Average Pixel Color modes:** Let a sample have premultiplied `(p_r, p_g, p_b, p_a)` and straight color `t = p / max(p_a, 1e-5)`. `N` is the number of samples used:
  - `Skip Empty`: taps with `p_a > 0.004` contribute their straight color `t`; transparent pixels are ignored. Sampled color = `sum(t) / N`. Fill alpha = 1 (opaque); if no sample is non-transparent the fill is transparent black (alpha 0).
  - `All`: every tap contributes its straight color `t` (transparent taps count as straight 0), sampled color = `sum(t) / N`, fill alpha = 1.
  - `All Premultiplied`: every tap contributes its premultiplied RGB `p`, sampled premultiplied color = `sum(p) / N`; stored as straight color with fill alpha = 1 (so it darkens toward transparent pixels weighted by their alpha).
  - `Including Alpha`: every tap contributes premultiplied RGB `p` and alpha `p_a`. Sampled alpha `a_s = sum(p_a) / N`, straight sampled color `sum(p) / max(sum(p_a), 1e-5)`. The sampled color therefore carries the average transparency of the area.
- **Fill, Maintain Original Alpha:** The fill layer is premultiplied `fill_pm = sampled_rgb * fill_alpha`. With Maintain Original Alpha off, `fill_alpha` is as listed above (opaque for the three non-alpha modes, `a_s` for Including Alpha). With Maintain Original Alpha on, the fill uses the original layer's alpha as a stencil: `alpha = src_a` (for Including Alpha this means the original alpha is stenciled over the sampled color, as Adobe describes). Note that for the opaque fill modes the fill color is applied to every pixel and then masked by the source alpha when Maintain Original Alpha is on.
- **Blend With Original:** `k = clamp(blend_with_original, 0, 100) / 100`. Output premultiplied RGBA = `mix(fill_pm, src_pm, k)` per channel, i.e. a linear crossfade between the effect result on top and the original image. `k = 0` shows only the fill (no original shows through, even when the fill is transparent); `k = 1` reproduces the original untouched; values in between act as the effect's transparency.
- **Output:** RGBA8, source dimensions, premultiplied, clamped 0..1. Two passes (sampling + fill); sampling loop is 9x9 = 81 iterations executed at a single pixel per frame.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| sample_point | vec2 | [0.5,0.5] | normalized vec2 (0..1 = layer) | Center of the sampled area in normalized layer coordinates (0..1 = layer width/height). |
| sample_radius | float | 8 | 0..512 (px) | Radius in pixels of the circular sampled area around Sample Point. Samples are taken on a capped 9x9 grid inside the circle; 0 samples exactly at Sample Point. |
| average_pixel_color | enum | "Skip Empty" | Skip Empty, All, All Premultiplied, Including Alpha | Which color values are averaged: Skip Empty averages straight RGB of non-transparent samples only; All averages straight RGB of every sample including transparent ones (as zero); All Premultiplied averages premultiplied RGB over all samples; Including Alpha averages RGB and alpha, so the sampled color carries the average transparency. |
| maintain_original_alpha | bool | false | bool | On: keeps the original layer alpha channel (the original alpha stencils the sampled fill). Off: the fill uses its own alpha (opaque for Skip Empty/All/All Premultiplied, average sampled alpha for Including Alpha). |
| blend_with_original | float | 0 | 0..100 (percent) | Transparency of the effect: 0% shows only the sampled fill, 100% leaves only the original image, and intermediate values linearly mix premultiplied fill and original (effect on top). |

## Presets

| Preset | Description | Key Values |
| --- | --- | --- |
| point_center | Single bilinear sample at layer center filling the layer opaquely. | sample_point=[0.5,0.5], sample_radius=1, average_pixel_color="Skip Empty", maintain_original_alpha=false, blend_with_original=0 |
| soft_average | Opaque fill from the straight RGB average of a 16 px circle at (0.4, 0.4). | sample_point=[0.4,0.4], sample_radius=16, average_pixel_color="All", maintain_original_alpha=false, blend_with_original=0 |
| premult_average_fade | All Premultiplied average at center blended 25% with the original. | sample_point=[0.5,0.5], sample_radius=12, average_pixel_color="All Premultiplied", maintain_original_alpha=false, blend_with_original=25 |
| including_alpha_stencil | Including Alpha sample stenciled over the original alpha, 15% blend. | sample_point=[0.6,0.4], sample_radius=10, average_pixel_color="Including Alpha", maintain_original_alpha=true, blend_with_original=15 |
| half_blend_original | Skip Empty sample from (0.25, 0.75) mixed 50% with the original. | sample_point=[0.25,0.75], sample_radius=6, average_pixel_color="Skip Empty", maintain_original_alpha=false, blend_with_original=50 |
| keep_alpha_fill | Opaque sampled average masked by the original alpha. | sample_point=[0.8,0.2], sample_radius=4, average_pixel_color="All", maintain_original_alpha=true, blend_with_original=0 |
| mostly_original | 80% Blend With Original keeps the original dominant. | sample_point=[0.5,0.5], sample_radius=8, average_pixel_color="Skip Empty", maintain_original_alpha=false, blend_with_original=80 |

## Defaults and fidelity notes

Adobe documents the Eyedropper Fill controls and their qualitative effects but publishes no numeric defaults, ranges or sampling grid. NinoCut defines: Sample Point `[0.5, 0.5]`, Sample Radius `8 px` (0..512), Average Pixel Color `Skip Empty` (Skip Empty, All, All Premultiplied, Including Alpha), Maintain Original Alpha off, Blend With Original `0` percent (0..100). The "Skip Empty" transparency threshold 0.004, the 9x9 grid, the 1-pixel handling of radius 0, the transparent-black result when Skip Empty finds no non-transparent samples and the linear `mix(fill, original, k)` blend (which reproduces Adobe's 0% = effect only and 100% = original only statements) are NinoCut semantics where Adobe's internals are undocumented. The original is an 8-bpc effect; NinoCut outputs RGBA8.

## Usage

```pwsh
ninocut render start project.json --output out.mp4 --frames 0:60 `
  --effect-plugin com.themikudev.mainfx.eyedropper_fill `
  --effect-preset soft_average --session-id <ID> --json
```

Reveal a solid sampled fill that fades back to the original by keyframing Blend With Original 0 -> 100:

```json
{"sample_point":[0.3,0.3],"sample_radius":12,"average_pixel_color":"Skip Empty","blend_with_original":{"keyframes":[{"frame":0,"value":0},{"frame":30,"value":100}],"interpolation":"ease"}}
```