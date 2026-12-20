# Fisheye Fixer

NinoCut MainFX effect `com.themikudev.mainfx.universe_fisheye_fixer` — clean-room remake of Maxon / Red Giant **Universe — Fisheye Fixer** (Universe | Utilities, catalog `fx-rg-universe-fisheye-fixer`). Output: source-sized premultiplied `rgba8`.

Written only from the public research notes (`research/parts/redgiant_u03.md`); no Red Giant code, binaries or presets were used. The notes document two controls, four Lens Angle settings and qualitative Fine Tune behavior, but no algorithm or numeric ranges/defaults; everything numeric below is an explicit clean-room choice.

## Formula (clean-room definition)

1. **Profile strength.** `Narrow → k0 = 0.15`, `Medium → 0.28`, `Wide → 0.42` (default), `Superview → 0.62`.
2. **Fine Tune.** `k = clamp(max(k0 * (1 + fine_tune/100), 0), 0, 0.95)`. Positive values increase correction so the image expands more toward the comp edges; −100 disables correction; documented examples are −10 and +10. If `k <= 0.0001` the shader is an identity early-out.
3. **Normalized radius.** Center `(cx, cy) = ((W-1)/2, (H-1)/2)`, `R = hypot(W/2, H/2)`, `dx = (x - cx)/R`, `dy = (y - cy)/R`, `r² = dx² + dy²` (0 at center, about 1 at corners).
4. **Radial warp.** `f = max(1 - k * r², 0.05)`; source lookup coordinate `(cx + dx * f * R, cy + dy * f * R)`. Output pixels therefore sample inward from their undistorted position, flattening barrel distortion. Radial falloff is the standard single-parameter polynomial barrel-correction model.
5. **Sampling.** One nearest lookup per channel at the continuous source coordinate, clamped edges (filter 0, wrap 0). RGB and alpha stay premultiplied.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| lens_angle | enum | Wide | Narrow, Medium, Wide, Superview | Modify the Effect | Correction profile matching the four presets; strongest on Superview. Non-animatable. |
| fine_tune | float | 0 | -100..100 (%) | Modify the Effect | Scales the profile continuously; higher values expand more toward edges. Animatable. |

## Presets

| Preset | Description |
| --- | --- |
| `narrow` | Narrow profile, Fine Tune 0. |
| `medium` | Medium profile, Fine Tune 0. |
| `wide` | Wide profile (default), Fine Tune 0. |
| `superview` | Superview profile, Fine Tune 0. |
| `wide_expand` | Wide with Fine Tune +20. |
| `superview_gentle` | Superview with Fine Tune −20. |
| `uncorrected` | Wide with Fine Tune −100 (identity). |

## Approximations and limits

- Documented: Lens Angle drop-down with Narrow / Medium / Wide / Superview (each copying one of the four presets), Fine Tune slider with examples −10 and 10, and the qualitative rule that higher values expand the image more toward comp edges. Defaults, ranges, k0 values, polynomial model and nonlinear falloff are clean-room choices.
- The warp is a single-parameter radial polynomial, not a calibrated GoPro/Superview lens model; vignette, chromatic aberration and edge stretching are not corrected.
- **Nearest sampling** (filter 0) is a deliberate clean-room choice for HD fuel safety: the whole warp uses one lookup per channel per pixel (4 nearest reads), no extra passes or inputs. Bilinear filtering would soften edges but raise cost.
- Coordinates outside the source are clamped to the edge (wrap 0), which can replicate border pixels at extreme Fine Tune values. `k` is capped at 0.95 and the radial factor at 0.05 to avoid singularities.
- Alpha is warped along with RGB; transparent outside areas are not synthesized.

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\universe_fisheye_fixer' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\universe_fisheye_fixer' --out 'D:\fx\ninocut-fx-test\wave2\universe_fisheye_fixer\plugin.wasm' --json
```

License MIT. Original NinoCut DSL v3 implementation.
