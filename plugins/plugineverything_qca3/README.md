# QCA3 (Quick Chromatic Aberration v3)

NinoCut MainFX clean-room effect `com.themikudev.mainfx.plugineverything_qca3` (Plugin Everything QCA3 / Quick Chromatic Aberration v3 approximation, slug `plugineverything_qca3`, type effect).

## Clean-room note

Plugin Everything's QCA3 is a free, GPU-accelerated, MFR-capable, 32 bpc After Effects plug-in that emulates chromatic aberration (RGB separation). Its product page lists features only: per-channel translate, rotate, scale and blur; a 360-degree hue control to "aberrate every colour"; full transparency controls; Lens Distort and Skew; variable iterations; automatic buffer expansion; infinite repeat edge pixels. No parameter table, defaults, ranges, formulas or algorithms are published (the linked Notion documentation was not consulted). Every formula, constant, range, default and preset here is an original clean-room choice; no vendor code, presets or assets were used.

## Behaviour

- **Geometry**: output pixel (`x - origin_x`, `y - origin_y`) is mapped in continuous source pixel coordinates with centre `c = ((width-1)/2, (height-1)/2)` and corner radius `rad = max(hypot(cx, cy), 1)`. One mapping iteration does `d = p - c`, `r2 = |d|^2 / rad^2`, `f = (1 + k*r2) * scale` with `k = lens_distortion/100`, then `p' = c + f * (d.x + skewK*d.y, d.y)` with `skewK = skew/100`. Positive lens distortion magnifies sampling toward the corners (pincushion-like), negative pulls inward (barrel-like); skew shears x by y. `iterations` (1..4) repeats this mapping on the coordinates before sampling.
- **Hue-weighted split**: `scaleR = 1 + (amount/rad)*cos(h)`, `scaleG = 1 + (amount/rad)*cos(h - 120deg)`, `scaleB = 1 + (amount/rad)*cos(h - 240deg)`. The three weights sum to zero (no net zoom). At hue 0 red is displaced outward by `amount` pixels at the corner and green/blue split inward by half that; hue 120 favours green, 240 favours blue; arbitrary angles mix all three. A negative lens factor can invert the split locally.
- **Sampling (nearest only)**: R is read from the source at the R coordinate, G at the G coordinate, B at the B coordinate with filter 0; alpha is read at the same three positions. `edge_pixels = Repeat` uses wrap 1 (infinite repeat edge pixels), `Clamp` uses wrap 0. That is 3 texel taps per pixel (1 unique tap when `amount = 0`, because all three coordinates then coincide).
- **Transparency controls**: `alpha_mode = Fringe` takes the maximum alpha of the three taps (fringes stay visible on transparent edges); `Source` keeps the original centre-pixel alpha; `Opaque` forces alpha 1. RGB is clamped to the chosen alpha to remain premultiplied-valid, then RGB and alpha are scaled by `opacity/100` (0% returns transparent black).
- **Early-outs**: `opacity = 0` -> transparent black before any geometry; `amount = 0` with `lens_distortion = 0` and `skew = 0` -> source passthrough with zero taps.
- **Parameters**: `amount` 0..40 px (default 3), `hue` 0..360 deg (default 0), `lens_distortion` -100..100% (default 0), `skew` -100..100% (default 0), `iterations` 1..4 (default 1, not animatable), `alpha_mode` Fringe/Source/Opaque (default Fringe), `opacity` 0..100% (default 100), `edge_pixels` Repeat/Clamp (default Repeat). All float params except iterations and enums are animatable.
- **Limitations / approximation**: no per-channel rotation or per-channel blur (the vendor lists them; this compact port keeps 3 taps and uses radial scale + shared lens distortion/skew instead), no independent per-channel translations (only hue-weighted radial displacement), no automatic buffer expansion (output is always source-sized RGBA8, so large shifts wrap or clamp rather than growing the canvas), no 32 bpc float path. All names, ranges and presets are original.

## Fuel

Per pixel: 3 channels x (1..4) mapping iterations + 3 nearest texel taps (6 input calls including alpha; 1 unique tap when unsplit). Neutral settings take zero taps; opacity 0 exits immediately. No passes, no state, no extra inputs. SDK 1.8.0, `--check` and build verified.

## Presets

| Preset | amount | hue | lens | skew | iter | alpha | opacity | edges |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `subtle_lens` | 2 | 0 | 0 | 0 | 1 | Fringe | 100 | Repeat |
| `cine_rb_split` | 6 | 0 | 5 | 0 | 1 | Fringe | 100 | Repeat |
| `vhs_fringe` | 8 | 20 | 15 | 4 | 3 | Fringe | 100 | Repeat |
| `green_magenta_split` | 4 | 120 | 0 | 0 | 2 | Fringe | 100 | Repeat |
| `blue_orange_split` | 5 | 240 | 10 | 0 | 1 | Fringe | 100 | Repeat |
| `lens_only_barrel` | 0 | 0 | -30 | 0 | 1 | Fringe | 100 | Repeat |
| `skew_glitch` | 3 | 300 | 0 | 18 | 2 | Fringe | 100 | Clamp |
| `extreme_anamorphic` | 16 | 0 | -20 | 12 | 4 | Fringe | 100 | Repeat |
