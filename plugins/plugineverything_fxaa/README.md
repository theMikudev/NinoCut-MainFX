# FXAA

NinoCut MainFX clean-room effect `com.themikudev.mainfx.plugineverything_fxaa` (Plugin Everything FXAA approximation, slug `plugineverything_fxaa`, type effect).

## Clean-room note

Plugin Everything's FXAA (v1.1, May 2022: MFR + Apple Silicon; v1.0 Apr 2020) is a free After Effects post-process anti-aliasing plug-in. The vendor page describes it only as applying Timothy Lottes' fast approximate anti-aliasing algorithm to remove jagged, "crunchy" edges in renders, especially motion trails and smears from Echo or Cartoon Moblur, and explicitly documents no user-facing parameters, defaults, ranges, bit depth or alpha behaviour. Every parameter, constant, formula, range and preset here is an original clean-room choice; no vendor code, presets or assets were used.

## Behaviour

- **Kernel**: 5 unique nearest texel taps: the centre pixel C (initial channels) and N/S/W/E via `sample_r/g/b/a(0,-1)`, `(0,1)`, `(-1,0)`, `(1,0)`, clamped to the source at borders. Output keeps source dimensions and premultiplied RGBA8.
- **Luma**: `L = 0.2126 R + 0.7152 G + 0.0722 B` on premultiplied RGB, so soft alpha edges also contribute to edge detection and are smoothed in alpha.
- **Early-outs**: `strength = 0` returns the source untouched. If the local luma range `range = max(L) - min(L)` over the 5 taps is 0 or `<= threshold/100`, the pixel is returned unchanged with no gradient work.
- **Edge direction**: `gx = LE - LW`, `gy = LS - LN`. The dominant gradient axis selects the blend pair: N/S when `|gy| > |gx|`, otherwise E/W. The target is the 0.5 average of that pair (RGB and alpha) — the blend across the detected edge, not along it. `dir = max(|gx|,|gy|) / (|gx|+|gy|)` is 0.5 on balanced 45-degree gradients and approaches 1 on axis-aligned edges.
- **Blend weight**: `ew = (range - threshold/100) / range` (0 at threshold, rising toward 1); `dev = clamp(|LC - mean(LN,LS,LE,LW)| / range, 0, 1)`; `w = clamp(strength/100 * ew * (0.35 + 0.65*dir) * (1 - subpixel/100 * dev^2), 0, 1)`. Final channels are `mix(C, target, w)`, clamped to 0..1. `subpixel` therefore protects isolated 1-pixel detail (high `dev`) from being washed out, while `threshold` keeps flat and low-contrast areas intact.
- **Parameters**: `strength` 0..100% (default 100), `threshold` 0..50% (default 10), `subpixel` 0..100% (default 50); all animatable. No extra inputs.
- **Limitations / approximation**: the vendor publishes no algorithm details or controls, so this is an FXAA-style 5-tap edge-directed luma smoother rather than Lottes' exact FXAA: there are no diagonal corner taps, no iterative long-edge search, no explicit subpixel-aliasing term and no 32 bpc float path. It does not reconstruct geometry; it softens existing pixels and can slightly blur very fine detail at high Strength with low Subpixel. RGBA8 only, same dimensions, deterministic.

## Fuel

Per pixel: 5 unique nearest texel taps (centre + 4 neighbours), 5 luma dot products; gradient, target and mix only when `strength > 0` and `range > threshold`. No loops, no passes, no state, no extra inputs. SDK 1.8.0, `--check` and build verified.

## Presets

| Preset | Strength | Threshold | Subpixel | Use |
| --- | --- | --- | --- | --- |
| `standard` | 100 | 10 | 50 | Balanced default |
| `subtle` | 55 | 9 | 70 | Live footage and fine texture |
| `strong` | 100 | 5 | 15 | Low-resolution CG renders |
| `motion_trails` | 100 | 12 | 55 | Echo / Cartoon Moblur smears (vendor's stated use) |
| `text_and_graphics` | 70 | 16 | 85 | Protects small type and vector detail |
