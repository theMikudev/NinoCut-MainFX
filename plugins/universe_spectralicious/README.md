# Spectralicious

NinoCut MainFX effect `com.themikudev.mainfx.universe_spectralicious` — a clean-room remake of Maxon/Red Giant **Universe — Spectralicious** (catalog `fx-rg-universe-spectralicious`, category Generators), implemented only from public documentation notes in `research/parts/redgiant_u02.md`. No Red Giant source code, binaries or presets were used.

## Behavior

A six-point, composition-wide gradient generator. Each numbered control point carries a position, color and opacity; the spectrum is evaluated per pixel, optionally dithered, post-graded and composited over the applied layer.

### Clean-room model

1. **Coordinates** — normalized frame coordinates `u = (x+0.5)/W`, `v = (y+0.5)/H` become centered aspect-corrected coordinates `px = (u-0.5)*aspect`, `py = v-0.5`. With Preview Crop on, `u`/`v` are remapped into the normalized rectangle spanned by Crop 01 and Crop 02, so the crop renders as the full frame.
2. **Point weights** — for each active point `i` (Opacity > 0), `d2_i` is the squared distance to the point in centered coordinates and `dmin` the smallest active `d2`. The spread exponent is `e = 1 / (MasterSpread/100)^0.6` (15.85 at 1%, 1 at 100%, 0.38 at 500%) and `w_i = opacity_i * (dmin / d2_i)^e`. Weights are normalized by their sum, so at a point its own color dominates. Low Master Spread gives each point a crisp, expanded region with restricted blending; high Master Spread contracts peaks and diffuses colors softly. This matches the documented direction of Master Spread.
3. **Lighten Blend** — replaces normalized blending with `max_i(color_i * opacity_i * exp(-1.25 * d2_i))`, i.e. the six radial color lobes combine in Lighten mode.
4. **Noise** — adds deterministic per-pixel grain `(hash3(...) - 0.5) * 0.3 * Noise/100` to RGB (static, covers banding).
5. **Post** — Post Saturation mixes around Rec.709 luma with factor `PostSaturation/100` (0 = gray, up to 400% = 4x); Post Exposure multiplies by `2^PostExposure` (clamped -8..4).
6. **Blend Mode / Opacity** — `None` emits the spectrum as a layer over transparency: RGB is premultiplied by Opacity and alpha = Opacity (so layers beneath show through). Other modes (Normal, Multiply, Screen, Overlay, Soft Light, Add, Darken, Lighten) blend the spectrum over the applied layer using premultiplied blend+source-over, with Opacity controlling layer coverage; over transparent source areas the spectrum shows directly.
7. **Show Overlays** — if enabled, each of the six points gets a white ring + crosshair marker sized from the frame, with 1..6 small pips above the ring encoding the point number (replacement for the numbered composition markers). Overlays are baked into the output, as documented; turn off for final renders.

Output is premultiplied RGBA8 at source dimensions.

## Parameters

29 parameters: `show_overlays`, `point_01`..`point_06`, `color_01`..`color_06`, `opacity_01`..`opacity_06`, `master_spread`, `noise`, `preview_crop`, `crop_01`, `crop_02`, `lighten_blend`, `post_saturation`, `post_exposure`, `blend_mode`, `opacity`. See `marketplace.json` for types, defaults, ranges and descriptions.

## Presets

`default`, `rainbow_dawn`, `neon_night`, `pastel_candy`, `sunset_film`, `lighten_prism`, `color_fields_crop`, `monochrome_amber`, `overlay_footage`, `three_color_trio`.

## Clean-room approximations and limitations

- Documentation names the controls (six points, colors and opacities, Master Spread, Noise, Preview Crop/Crop 01/02, Lighten Blend, Post Saturation 0..400, Post Exposure up to 4.0, Blend Mode, Opacity) and the qualitative direction of Master Spread, but publishes no blending formula, palette defaults, opacity defaults, blend-mode list or numeric ranges. The inverse-distance weight model, defaults, ranges, palette colors and 10 presets are clean-room choices.
- The numbered overlay markers are approximated by ring + crosshair + pip count (N pips = point N); numbers are not drawn as glyphs.
- Blend Mode `None` and `Normal` follow the documented distinction: None exposes layers beneath (output is a premultiplied spectrum layer with alpha = Opacity); Normal composites over the applied layer.
- Noise is a static deterministic hash grain (no temporal animation).
- Post Exposure is allowed -8..4 EV (docs cite -1 and 1 and an upward limit of 4.0).

## Build

Built with NinoCut Plugin SDK 1.8.0: `Build.exe --dir plugins/universe_spectralicious --check --json` and `--out <path>/plugin.wasm --no-package --json`.
