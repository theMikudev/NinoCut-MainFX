# BCC+ Film Grunge

NinoCut MainFX effect `com.themikudev.mainfx.bcc_film_grunge` — a clean-room procedural remake of the documented Boris FX Continuum 2027 effect **BCC+ Film Grunge** (category BCC Film Style). Implemented only from public research notes and published control descriptions in this repository; no Boris FX code, binaries, images, LUTs or presets were used.

## Behavior

BCC+ Film Grunge makes clean footage resemble damaged film by layering dirt, hair, scratches, stains, splotches, gate weave, flicker, a colored vignette and modeled grain. The WASM implementation is **one deterministic per-pixel shader** (no extra inputs or passes):

1. **Weave + source sampling** — sample `source` at `(x + dx, y + dy)` with bilinear filtering and repeat wrap. `dx`/`dy` are sums of two sines/cosines of `time` scaled by `(1 + weave_speed * k)` with amplitudes `weave/100 * min(width,height) * (0.012, 0.005 px)` horizontally and `(0.010, 0.004 px)` vertically. Weave 0 samples at `(x, y)`.
2. **Unpremultiply** the sampled RGBA to straight RGB (alpha 0 gives zero RGB).
3. **Flicker** — `flk = 1 + amount * 0.14 * rnd + amount * 0.06 * sin(...)` with `rnd = 2*hash1(step*1.731 + seed*0.37 + 0.5) - 1`, `step = floor(frame * (0.25 + speed*0.09) + 0.5) + 1`; RGB is multiplied by `flk`.
4. **Stains** — two-octave thresholded smooth value noise in aspect-corrected coordinates (`freq = 1.6 + 2.8*size`), weights 0.68/0.32. Threshold `0.96 - 0.62*amount`; `smoothstep(thr, thr + 0.13, n)` times a zero-gate at Amount 0.
5. **Splotches** — 7-unit aspect-correct cellular grid (square pixels): a hash decides presence (`h0 < amount/100`), jittered center (±0.20 cell), radius `(0.16 + 0.36*size) * (0.6 + 0.7*hash)` and a lumpy radial blob mask perturbed by smooth value noise.
6. **Dirt** — 48-unit aspect-correct cellular grid of small specks; presence `h0 < amount/100`, jittered center (±0.23 cell), radius `(0.05 + 0.26*size) * (0.45 + 0.95*hash)`, three-lobed angular boundary via `sin(3*atan2 + hash*2π)`. The dirt seed advances with `floor(frame)` so specks re-roll every frame as a film dust layer does.
7. **Hair** — up to three looping strands drawn in height-normalized coordinates (`u*aspect`, `v`). For each slot `k < amount/100 * 3` (the fractional last slot fades in): random base x, start y, length 12–42% of frame height, double-sinusoid horizontal curve (amplitudes scale with aspect and slow `time` phase), thickness `0.0006 + 0.0028*size`, smooth edge falloff, end taper `0.35 + 0.65*sin(π t)`.
8. **Scratches** — up to four vertical lines for `k < amount/100 * 4` (fractional last slot fades): static hash-chosen x, side-to-side wobble driven by `variance` and `time` plus a small per-frame hash jitter, half-width `0.30 + 2.8*width` px, length gate of `0.12 + 0.88*length` of frame height with smooth ends, and noise-based erosion `1 - smoothstep(1 - 0.58*roughness, +0.06, noise1(y*28 + ...))` which produces gaps along the line.
9. **Damage color** — each damage layer composites `mix(rgb, color, coverage * opacity/100)` in order Stains → Splotches → Dirt → Hair → Scratches, where color is 0 (black) for `Positive` or 1 (white) for `Negative`.
10. **Grain** — grain coordinates are `pixel / (1 + 4*size)` px cells. Per-channel signals are `mix(hash3(cell, seed), noise2(fine coord, seed), softness) - 0.5`. With `grain_monochrome` the red signal and `grain_red_amount` drive all channels; otherwise R/G/B use independent hashes, noises and amounts. Tonal response: `w = clamp(1 - |luma - response_position| / (0.08 + 0.62*response_range), 0, 1)`, `resp = response_minimum + (1 - response_minimum) * w`. Offsets are `signal * 2 * amount * resp * 0.16`, added to RGB. `grain_animate` advances the seed by `floor(frame) * golden ratio`; `grain_random_seed` offsets it.
11. **Vignette** — centered superellipse: `p = mix(8, 2, roundness/100)`, `d = (|Nx|^p + |Ny|^p)^(1/p)` for `N` in -1..1; mask `smoothstep(0.20 + size, 0.20 + size + 0.04 + 0.55*softness, d)`; RGB moves toward `vignette_color` by `mask * opacity/100`.
12. **Mix with Original** — `mix(grunge, straight_source, mix/100)`, premultiply by sampled alpha and clamp to RGBA8.

### Diagnostic Views

`view = Output` renders the full composite. Every other View returns that layer only, bypassing Mix with Original: Dirt, Hair, Scratches, Splotches, Stains and Vignette display grayscale coverage × opacity (white = full layer opacity); Grain displays the signed grain field around mid-gray 0.5 (monochrome or RGB according to `grain_monochrome`).

### Early-out

`view = Output` with `mix_with_original = 100` returns the source untouched without computing any procedural layer. `gpu_rendering` is a parity-only no-op.

## Parameters

| Name | Label | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- | --- |
| view | View | enum | Output | Output, Dirt, Grain, Hair, Scratches, Splotches, Stains, Vignette | Effect controls |
| randomize | Randomize | float | 0 | 0..100 | Effect controls |
| dirt_opacity | Opacity | float | 55 | 0..100 | Dirt Group |
| dirt_amount | Amount | float | 20 | 0..100 | Dirt Group |
| dirt_size | Size | float | 30 | 0..100 | Dirt Group |
| dirt_type | Type | enum | Positive | Positive, Negative | Dirt Group |
| hair_opacity | Opacity | float | 40 | 0..100 | Hair Group |
| hair_amount | Amount | float | 30 | 0..100 | Hair Group |
| hair_size | Size | float | 30 | 0..100 | Hair Group |
| hair_type | Type | enum | Positive | Positive, Negative | Hair Group |
| scratches_opacity | Opacity | float | 35 | 0..100 | Scratches Group |
| scratches_amount | Amount | float | 25 | 0..100 | Scratches Group |
| scratches_width | Width | float | 12 | 0..100 | Scratches Group |
| scratches_length | Length | float | 65 | 0..100 | Scratches Group |
| scratches_variance | Variance | float | 25 | 0..100 | Scratches Group |
| scratches_roughness | Roughness | float | 20 | 0..100 | Scratches Group |
| scratches_type | Type | enum | Positive | Positive, Negative | Scratches Group |
| stains_opacity | Opacity | float | 25 | 0..100 | Stains Group |
| stains_amount | Amount | float | 35 | 0..100 | Stains Group |
| stains_size | Size | float | 40 | 0..100 | Stains Group |
| stains_type | Type | enum | Positive | Positive, Negative | Stains Group |
| splotches_opacity | Opacity | float | 30 | 0..100 | Splotches Group |
| splotches_amount | Amount | float | 22 | 0..100 | Splotches Group |
| splotches_size | Size | float | 35 | 0..100 | Splotches Group |
| splotches_type | Type | enum | Positive | Positive, Negative | Splotches Group |
| weave_amount | Amount | float | 12 | 0..100 | Gate Weave Group |
| weave_speed | Speed | float | 25 | 0..100 | Gate Weave Group |
| flicker_amount | Amount | float | 12 | 0..100 | Flicker Group |
| flicker_speed | Speed | float | 30 | 0..100 | Flicker Group |
| vignette_opacity | Opacity | float | 40 | 0..100 | Vignette Group |
| vignette_color | Color | color | #000000 | RGB color | Vignette Group |
| vignette_size | Size | float | 60 | 0..100 | Vignette Group |
| vignette_roundness | Roundness | float | 70 | 0..100 | Vignette Group |
| vignette_softness | Softness | float | 55 | 0..100 | Vignette Group |
| grain_enable | Enable | bool | true | true / false | Grain Group |
| grain_monochrome | Monochrome | bool | true | true / false | Grain Group |
| grain_size | Size | float | 25 | 0..100 | Grain Group |
| grain_red_amount | Red Amount | float | 25 | 0..100 | Grain Group |
| grain_green_amount | Green Amount | float | 25 | 0..100 | Grain Group |
| grain_blue_amount | Blue Amount | float | 25 | 0..100 | Grain Group |
| grain_softness | Softness | float | 35 | 0..100 | Grain Group |
| grain_response_position | Response Position | float | 30 | 0..100 | Grain Group |
| grain_response_range | Response Range | float | 70 | 0..100 | Grain Group |
| grain_response_minimum | Response Minimum | float | 15 | 0..100 | Grain Group |
| grain_animate | Animate | bool | true | true / false | Grain Group |
| grain_random_seed | Random Seed | float | 0 | 0..100 | Grain Group |
| mix_with_original | Mix with Original | float | 0 | 0..100 | Grain Group |
| gpu_rendering | GPU Rendering | enum | Default | Default, 16 Bit Float, 32 Bit Float, Disabled | Grain Group |

## Presets

| Preset | Description |
| --- | --- |
| vintage_damage | Balanced old-film damage: moderate dirt, one hair, scratches, soft stains and splotches, light weave/flicker, vignette and mono grain. |
| clean_film_grain | Grain-only finish with no dirt, hair, scratches, stains, splotches, weave, flicker or vignette tint; ideal for clean footage. |
| battered_archive | Heavily worn archive print: dense dirt, several hairs and scratches, strong stains/splotches, pronounced weave, flicker and vignette. |
| negative_grunge | Negative-film damage: white dirt, hairs, scratches, stains and splotches over a warm dark vignette. |
| silent_era | Silent-era projection: bold vertical scratches, strong flicker and weave, heavy vignette and coarse mono grain. |
| subtle_matte | Light, low-contrast damage for subtle texture without overwhelming the image; blended 10% back toward the source. |

## Fidelity and clean-room approximations

- The official documentation lists **64 controls in 10 groups** for BCC+ Film Grunge, without numeric defaults, ranges or formulas. This implementation exposes **48** typed parameters covering all 10 groups plus Effect controls / View / Randomize and GPU Rendering.
- **Not exposed:** Vignette Position, Aspect Ratio, Rotation, Distortion, Distortion Size, Softness X/Y and Softness Gang (the remake uses a centered isotropic superellipse); Gate Weave Amount X/Y, Amount Gang, Auto-scale and Edge Mode (isotropic displacement, repeat sampling, resolution-relative amplitude); separate Red/Green/Blue grain sizes (one shared Size); Grain Red/Green/Blue Softness (one shared Softness).
- **Approximated:** dirt/hair/scratches/stains/splotches are procedural fields rather than sampled damage plates; damage opacity is a per-layer peak, View modes are diagnostic mattes; hair/scratch counts are capped at 3 strands / 4 lines; Gate Weave is a smooth frame-shift rather than true mechanical gate motion; grain is synthesized noise shaped by a tonal response curve.
- Mocha/Pixel Chooser masks, Compare Mode, Beat Reactor, Preserve Alpha and the host GPU Rendering switch are Continuum host-level features and are not implemented.
- `randomize` re-seeds every procedural field. Dirt re-rolls each frame; hair phases, scratch wobble/erosion and weave/flicker evolve with `time`/`frame`; stains and splotches are static for a given seed; grain animates only when `grain_animate` is on.

## Output and performance notes

- Output: `rgba8`, source dimensions (`same`), premultiplied RGBA with sampled source alpha preserved; no extra inputs.
- Single pass, fixed loop bounds (3 hair slots, 4 scratch slots), constant per-pixel work with early-outs for zero amounts; no passes, buffers or extra textures.
- Fuel: per pixel roughly 20–35 deterministic hash/noise evaluations in Output view (more when all layers active), well inside the per-pixel fuel budget; Views still evaluate all layers (they share the same pass), so fuel use is comparable.

## Files

- `marketplace.json` — `ninocut.plugin/v3` manifest, typed params, 6 presets.
- `effect.ncut` — DSL v3 single-shader source.
- `SKILL.md` — agent usage notes.
