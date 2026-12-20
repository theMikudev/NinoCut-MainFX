# BCC Dust and Scratches

NinoCut MainFX effect `com.themikudev.mainfx.bcc_dust_and_scratches` - a clean-room, single-pass remake of the documented Boris FX Continuum 2027 effect **BCC Dust and Scratches** (catalog `fx-bcc-bcc-image-restoration-bcc-dust-and-scratches`, category BCC Image Restoration), implemented only from public research notes and published control descriptions. No Boris FX source code, binaries or presets were used.

## Behavior

The public docs describe BCC Dust and Scratches as removing unwanted dust and scratches, with **Radius** (pixels used in the evaluation; higher values risk detail loss), **Threshold** (which pixel densities are evaluated; lower values affect a greater range, higher values reduce the effect) and **Mix with Original**. No algorithm, defaults or numeric ranges are published.

### Clean-room model

1. **Input / alpha**: RGBA8 premultiplied channels `(r,g,b,a)` are the source pixel. Alpha is preserved from the center pixel and RGB is filtered premultiplied (identical to straight RGB on opaque footage and free of color fringes on matte edges).
2. **Neutral early-outs** leave the initialized source channels untouched: `Radius < 0.5` (nearest taps collapse onto the center), `Threshold >= 1`, `Mix with Original >= 100`, or fully transparent pixels.
3. **Radius** `r = clamp(Radius, 0, 8)` sets four axial nearest-sampled neighbours at `(-r,0)`, `(+r,0)`, `(0,-r)`, `(0,+r)` with clamped frame edges. The center plus four neighbours is **5 taps total** (12 scalar RGB fetches for neighbours).
4. **Trimmed-mean background estimate**: per channel, drop the lowest and highest of the four neighbours and average the remaining two (one-outlier-resistant, cheap min/max math). For an isolated dust speck or single-pixel scratch, the four neighbours are clean background, so the estimate is clean.
5. **Threshold** `t = clamp(Threshold, 0, 1)`: compute the maximum absolute RGB difference between the center and the trimmed mean. If the difference is greater than `t`, the center is a defect and is replaced by the trimmed mean; otherwise the source pixel passes through. Lower thresholds replace more pixels; higher thresholds protect more texture.
6. **Mix with Original** `m = clamp(Mix, 0, 100)/100`: replacement `out = mix(filtered, source, m)`, so 0 = full cleanup and 100 = source.

`gpu_rendering` is accepted for control parity only; all options run the same deterministic RGBA8 WASM path. Mocha/PixelChooser masks, Compare Mode and Beat Reactor are host-level Continuum features and are not implemented.

## Clean-room approximations and limits

- The four-neighbour trimmed mean replaces a full median/order-statistic over the Radius disk. It costs 4 neighbour taps instead of a 5x5 bilinear grid (25 taps), keeping the kernel within the requested 5-tap budget.
- Neighbours are sampled at exact pixel distance `Radius` on the axes only, with nearest filtering. There are no diagonal or intermediate taps, so the filter is anisotropic and may miss diagonal-only defects; use radius 1 or 2 for dust pixels and larger radii for wider scratches.
- Threshold is a normalized 0..1 RGB difference; the docs do not publish units. Radius is capped at 8 px as a clean-room fuel bound.
- RGB is filtered premultiplied while alpha is preserved; no temporal state, extra inputs or passes are used.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| radius | float | 2 | 0..8 px | Distance to the four axial neighbours. Below 0.5 = identity; 1 = fine dust, 8 = cap. |
| threshold | float | 0.06 | 0..1 normalized | Replace center only when its RGB deviation from the trimmed mean exceeds Threshold. Lower = more effect; 1 = identity. |
| mix_with_original | float | 0 | 0..100 % | 0 = filtered result, 100 = source. |
| gpu_rendering | enum | "Default" | Default, 16 Bit Float, 32 Bit Float, Disabled | Documented rendering preference; no output difference in NinoCut WASM. |

## Presets

| Preset | Description | Radius / Threshold / Mix |
| --- | --- | --- |
| fine_dust | Tight 1 px dust cleanup. | 1 / 0.04 / 0 |
| standard_cleanup | Balanced default cleanup. | 2 / 0.06 / 0 |
| heavy_scratches | Wider scratch and speck cleanup. | 4 / 0.10 / 0 |
| fine_grain | Very selective strong-outlier cleanup. | 1 / 0.02 / 0 |
| wide_cleanup | Wide dust cleanup. | 6 / 0.08 / 0 |
| subtle_mix | Gentler 35% mix back to source. | 2 / 0.05 / 35 |
| max_radius | Maximum radius cap. | 8 / 0.12 / 0 |
| half_mix | Radius 3 mixed 50/50. | 3 / 0.06 / 50 |

## Fuel and performance

SDK 1.8.0 budget per image call is `min(2,000,000,000, 200,000,000 + width*height*1024)` (about 1195 fuel/pixel at 1080x1080). The active path is single-pass with no loops, passes, buffers or extra inputs: 4 nearest axial taps (12 scalar RGB fetches) plus a small fixed min/max/abs computation per pixel. Neutral settings (radius below 0.5, threshold 1, mix 100, transparent pixels) early-out before any sampling. As with every multi-tap nearest kernel in this plugin group, very large HD frames can approach the per-pixel fuel budget; build validation is done with SDK 1.8.0 `Build.exe --check` / build. The trimmed-mean kernel is deliberately compact to stay within the 5-tap design limit.

## Files

`marketplace.json`, `effect.ncut`, `README.md`, `SKILL.md`.
