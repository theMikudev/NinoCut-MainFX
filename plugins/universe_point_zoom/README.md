# Point Zoom

NinoCut MainFX effect `com.themikudev.mainfx.universe_point_zoom` - a clean-room remake of Maxon/Red Giant **Universe - Point Zoom** (catalog `fx-rg-universe-point-zoom`, category Blurs and Glows), implemented only from public documentation notes in `research/parts/redgiant_u01.md` / `research/docs/maxon/Blurs-and-Glows-point-zoom.md`. No third-party source code, binaries or presets were used.

## Behavior

Zoom blur with added glow for a "holographic projection" look (text or images streaming toward/from a source point). Output is premultiplied RGBA8 at source dimensions.

1. **`pz_rays` (rgba32f) - 5-tap zoom rays.** Position in pixels `P = position * (width, height)` (may lie beyond the frame). Span `s = min(clamp(length,0,500)/300, 1)`. Five bilinear taps along the line from the pixel toward P at `k_i = 1 - s * i/4`, `i = 0..4` (sample coordinates `P + (p - P) * k_i`, i.e. from the pixel itself toward P), weights `0.12, 0.20, 0.36, 0.20, 0.12`. Larger Length lengthens the rays (Length 300 reaches P; up to 500 still caps at P). Length <= 0.001 copies the source pixel exactly (early-out). With Straighten on, each tap's RGB is un-premultiplied by its alpha before averaging (straight RGB output, alpha averaged).
2. **`pz_glow` (rgba32f) - 5-tap glow halo.** 5-tap cross (center 0.36, axial 0.16 at +/- (2 + length*0.08) px) of `pz_rays` RGB. Copies `pz_rays` when Glow <= 0.01 or Length <= 0.001 (early-out).
3. **`shader`**:
   - **Effect**: `E_raw = rays + (glow/100) * (0.5 + 1.6 * luma(halo)) * halo` (negative halo values clamped to 0). Length 0 therefore returns the masked/composited source unchanged.
   - **Mask**: parametric mask spanning Point A and Point B (normalized, default [0.25,0.25]-[0.75,0.75]): half extents `|B-A|/2 + radius/200`, Ellipse distance `1 - hypot((u-cx)/hx, (v-cy)/hy)` or Rectangle distance `min((hx-|u-cx|)/hx, (hy-|v-cy|)/hy)`; `f = feather_size/100*0.5`, shifted by `(feather_direction/100)*f*0.5`, mask = `smoothstep(-f, f, d+shift)` (sharp `step(0,d)` at f=0); Invert flips it. With **Use Mask** on, the effect is gated by the mask (and by source alpha when **Mask Alpha** is on). **Visualize Mask** outputs the opaque grayscale mask; **Mask Mode** `Show Mask` outputs grayscale, `Show Red Mask` outputs red = mask * red_opacity on black, `Show Inverted Red Mask` outputs red = (1 - mask) * red_opacity on black (all opaque, override Apply).
   - **Composite**: effect alpha `Ea`: normal mode `clamp(max(ray_alpha, max(E_raw)) * gate, 0, 1)` with premultiplied effect RGB clamped to Ea; Straighten mode uses `Ea = ray_alpha * gate` and straight effect RGB * Ea as premultiplied input. Backdrop = source premultiplied RGBA (alpha As). `comp = (1-As)*E + (1-Ea)*S + As*Ea*B(S/As, E/Ea)` with Blend Mode Normal, Add (default), Screen, Overlay, Soft Light, Multiply, Lighten, Darken; `ao = Ea + As - Ea*As`. **Blend with Original** `bw`: output premult = `mix(comp, S, bw)`, alpha = `mix(ao, As, bw)` (bw 0 = full effect, 100 = untouched original). Normal output clamps RGB to [0, alpha]; Straighten divides by alpha (or 0 when alpha is 0) and clamps RGB 0..1 to show un-premultiplied color.

### Clean-room approximations and limitations

- Docs list the controls and examples (Length 100/300, Blend with Original 0/75/100, Feather Direction -100..100, Shape Ellipse/Rectangle, Mode Apply/Show Mask/Show Red Mask/Show Inverted Red Mask) but publish no kernel, defaults, glow amounts, blend-mode list, mask geometry or alpha rules. The 5-tap ray and glow-cross kernels, span = length/300, weights, glow boost (0.5 + 1.6*luma), additive glow with luminance boost, mask geometry/feather, default Position [0.5,0.5], Length 100, default blend Add, Blend with Original semantics (opacity slider toward original) and mode list are original clean-room choices.
- **Glow** (0..100%, default 35) is a clean-room extension: the docs describe "zoom blur with added glow" without listing a glow slider.
- 5 ray taps produce slightly banded/dashed rays on fine high-contrast detail at long Length; the glow halo softens this.
- Blend with Original 100 always returns the exact original; Mask Mode previews output opaque diagnostic images (black background for red modes) rather than compositing over the source.
- Mask Alpha defaults to false in this clean-room implementation (docs do not state its default); Straighten is approximated by un-premultiplying ray taps/composite and is intended for preview/inspection.
- Mask Point A/B are opposite corners of a normalized bounding box (docs describe them as top/bottom cross-hair controls).

## Parameters

| Name | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- |
| position | vec2 | [0.5,0.5] | bool | Modify the Effect |
| length | float | 100 | 0..500 | Modify the Effect |
| glow | float | 35 | 0..100 | Modify the Effect |
| blend_with_original | float | 0 | 0..100 | Modify the Effect |
| blend_mode | enum | Add | Normal / Add / Screen / Overlay / Soft Light / Multiply / Lighten / Darken | Modify the Effect |
| use_mask | bool | false | bool | Mask |
| visualize_mask | bool | false | bool | Mask |
| mask_shape | enum | Ellipse | Ellipse / Rectangle | Mask |
| mask_mode | enum | Apply | Apply / Show Mask / Show Red Mask / Show Inverted Red Mask | Mask |
| mask_invert | bool | false | bool | Mask |
| point_a | vec2 | [0.25,0.25] | bool | Mask |
| point_b | vec2 | [0.75,0.75] | bool | Mask |
| mask_radius | float | 10 | 0..100 | Mask |
| feather_size | float | 25 | 0..100 | Mask |
| feather_direction | float | 0 | -100..100 | Mask |
| red_opacity | float | 100 | 0..100 | Mask |
| mask_alpha | bool | false | bool | Mask |
| straighten | bool | false | bool | Mask |

## Inputs and output

- Implicit `source` RGBA8 premultiplied only; no extra inputs.
- Output: `rgba8`, same dimensions as the source; premultiplied RGBA8 (straight RGB when Straighten is on).

## Presets

`hologram`, `projector_beams`, `warp_speed`, `subtle_trail`, `masked_portal`, `mask_preview_red`.

## Fuel and performance

3 passes total (`pz_rays`, `pz_glow`, `shader`). Per pixel: 5 bilinear source taps x 4 channels in `pz_rays` (1 nearest copy when Length is 0), 5 bilinear 3-channel taps in `pz_glow` when Glow > 0.01 and Length > 0 (else copy), and constant work in the shader. All kernels are exactly 5 taps (ray line and glow cross); no buffers, no loops beyond 5 iterations.

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\universe_point_zoom' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\universe_point_zoom' --out 'D:\fx\ninocut-fx-test\wave8\universe_point_zoom\plugin.wasm' --no-package --json
```

License MIT.
