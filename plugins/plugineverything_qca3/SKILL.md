---
name: mainfx-plugineverything-qca3
description: QCA3 (plugineverything_qca3) usage notes for the NinoCut MainFX suite.
---

# QCA3 (Quick Chromatic Aberration v3)

Use `com.themikudev.mainfx.plugineverything_qca3` to add RGB fringing, lens distortion and skew to CG or motion graphics. Animate `amount`/`hue` for hits, or `iterations`/`skew` for glitch bursts.

## Quick use

- Presets: `subtle_lens`, `cine_rb_split`, `vhs_fringe`, `green_magenta_split`, `blue_orange_split`, `lens_only_barrel`, `skew_glitch`, `extreme_anamorphic`.
- Params: `amount` (0..40 px at corner, default 3), `hue` (0..360 deg, default 0), `lens_distortion` (-100..100%, default 0), `skew` (-100..100%, default 0), `iterations` (int 1..4, default 1), `alpha_mode` (`Fringe`|`Source`|`Opaque`, default `Fringe`), `opacity` (0..100%, default 100), `edge_pixels` (`Repeat`|`Clamp`, default `Repeat`).
- Inputs: implicit `source` only; no extra inputs. Output: `rgba8`, dimensions `same`, premultiplied RGBA.

## Notes

- Coordinates: pixel centres are integers; `cx=(width-1)/2`, `cy=(height-1)/2`, `rad=max(hypot(cx,cy),1)`, `ar=amount/rad`. Each iteration maps `d = p - c`, `r2 = |d|^2/rad^2`, `f = (1 + k*r2) * scale`, `p' = c + f*(d.x + skewK*d.y, d.y)` with `k = lens_distortion/100`, `skewK = skew/100`. At the corner and 1 iteration the channel offset equals `amount` pixels.
- Hue weights: `wR = cos(h)`, `wG = cos(h-120deg)`, `wB = cos(h-240deg)`, `scale_c = 1 + ar*w_c`; they sum to zero so there is no net zoom. Hue 0 pushes red outward and splits green/blue inward; 120 green, 240 blue; intermediate angles mix.
- Taps: R sampled at its mapped coordinate (`input_r(...,0,wrap)`), G at its own, B at its own: 3 nearest taps per pixel; when `amount = 0` only 1 unique tap is taken. `Repeat` wrap = 1, `Clamp` wrap = 0.
- Alpha: `Fringe` = max of the three channel-tap alphas; `Source` = original centre alpha (RGB clamped to it); `Opaque` = 1. RGB is clamped to alpha to stay premultiplied-valid, then RGB and alpha are multiplied by `opacity/100`.
- Early-outs: `opacity = 0` -> transparent black; `amount = 0` with zero lens distortion and skew -> source passthrough with zero taps.
- Clean-room approximation: QCA3's page lists features only (360-degree hue control, per-channel translate/rotate/scale/blur, Lens Distort & Skew, variable iterations, automatic buffer expansion, repeat edge pixels, transparency controls) with no parameter table, defaults, ranges or formulas. This port uses radial hue-weighted splitting instead of arbitrary per-channel transform matrices, has no per-channel rotation or blur, outputs fixed same-size RGBA8 (no automatic buffer expansion, no 32 bpc) and invents all parameter names, ranges, defaults and presets. Rotate/blur are not included.
- Fuel: per pixel 1..4 iterations of 3 scalar maps + 3 nearest taps (1 tap when unsplit); neutral settings take 0 taps; no loops over taps, no state, no passes; deterministic RGBA8, SDK 1.8.0.
