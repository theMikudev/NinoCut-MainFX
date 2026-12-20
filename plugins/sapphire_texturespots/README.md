# TextureSpots

NinoCut MainFX clean-room effect `com.themikudev.mainfx.sapphire_texturespots` (catalog `fx-sapphire_texturespots`, vendor Boris FX Sapphire 2027, category Procedural Textures, plug-in id `S_TextureSpots`). Built only from the public Boris FX documentation summary, documented inputs and documented control table. No Sapphire source code was copied; every internal formula is a clean-room definition documented below.

## Behaviour

Creates a field of soft spots on a jittered procedural grid. Frequency sets spot count, Radius size without changing count, and Seed varies placement. Rand Warp Amp/Freq distort the spot domain with bounded fBm noise moving at Warp Speed from Warp Start, making spots bubble and wiggle; Shift translates the seamless texture. The spot scalar passes Pre Tone, a five-stop ramp (Color0 -> Mid Color3/2/1 -> Color1), Scale Lights/Offset Darks/Hue Shift/Saturation, optional Invert, Combine, opacity and Mask; same-size premultiplied RGBA8 output.

## Algorithm (clean-room)

- **Coordinates**: frame-centred units with 1 = smaller frame dimension, shifted by Shift and multiplied by Frequency. The cell grid has one cell per spot.
- **Bubble warp**: when Rand Warp Amp > 0, two independent bounded 3-octave fBm fields (`fbm3`, z advancing slowly with time) are evaluated at `u * RandWarpFreq + WarpStartX + WarpSpeedX*time` and shifted for Y. Their zero-centred values displace the domain by `±RandWarpAmp` spot cells, so spots bubble and wiggle without seams. Amp 0 skips the warp entirely (early-out, no noise cost).
- **Spot field**: the warped domain is searched over the bounded 3x3 neighbouring cells. Each cell holds a hashed jittered centre (±0.36 cell) and a per-cell brightness hash (0.82..1.0). With `rad = 0.45 * Radius` (max 0.9 cell, jitter ±0.36 keeps all contributions inside 3x3), each spot has the smooth radial profile `1 - smoothstep(0.25, 1, dist/rad)`; overlapping spots combine with max. Radius 0 returns early with an empty field.
- **Tone**: the scalar goes through Pre Scale Lights, then Pre Offset Darks weighted by `1 - t`, then the five-stop ramp Color0 (0) -> Mid Color3 (0.25, optional) -> Mid Color2 (0.5, optional) -> Mid Color1 (0.75, optional) -> Color1 (1, × Brightness1); Color0 gets + Offset0. Grade then applies Scale Lights, Offset Darks weighted by `1 - luma`, a Rodrigues hue rotation around the neutral axis, and Saturation around Rec.709 luma. Invert flips the final texture RGB channels (1 - rgb).

## Inputs, output and compositing

- **background** (optional, role `background`): when supplied it replaces the implicit source as the Background layer; ignored in Texture Only mode. Missing input or missing clip falls back to the source layer.
- **mask** (optional, role `matte`): active only when `use_mask` is on and the input exists. `mask_use` Luma uses Rec.709 luminance of straight RGB, Alpha uses mask alpha. `blur_mask` applies the fixed 5-tap separable Gaussian (sigma in pixels, clamped 0..100; < 0.0001 selects the bypass copy). `invert_mask` flips the matte. White areas use the texture result, black areas keep the source.
- **Combine**: `Texture Only` ignores the Background; `Mult`, `Add`, `Screen`, `Difference` and `Overlay` (background as base) blend straight channels after scaling the background by `bg_brightness`.
- **Opacity**: `input_opacity` = All Opaque / Normal / As Premult controls how the background/source is interpreted; `output_opacity` = All Opaque forces alpha 1, Copy From Input copies source alpha (All Opaque input mode also forces opaque output).
- **Output**: `rgba8`, dimensions `same`, premultiplied RGB (straight RGB multiplied by output alpha).

## Parameters

| Name | Type | Default | Bounds | Group |
| --- | --- | --- | --- | --- |
| `frequency` | float | 8 | 0.01..100 | Spots |
| `radius` | float | 1 | 0..2 | Spots |
| `seed` | float | 0.23 | 0..10000 | Spots |
| `rand_warp_amp` | float | 0.2 | 0..8 | Warp |
| `rand_warp_freq` | float | 1 | 0.01..64 | Warp |
| `shift` | vec2 | [0,0] | — | Transform |
| `warp_start` | vec2 | [0,0] | — | Warp |
| `warp_speed` | vec2 | [0.5,0] | — | Warp |
| `pre_scale_lights` | float | 1 | 0..8 | Pre Tone |
| `pre_offset_darks` | float | 0 | -8..8 | Pre Tone |
| `brightness1` | float | 1 | 0..8 | Colour Ramp |
| `color1` | color | [1,1,1] | — | Colour Ramp |
| `mid_color1_enable` | bool | false | — | Colour Ramp |
| `mid_color1` | color | [0.7,0.7,0.7] | — | Colour Ramp |
| `mid_color2_enable` | bool | false | — | Colour Ramp |
| `mid_color2` | color | [0.5,0.5,0.5] | — | Colour Ramp |
| `mid_color3_enable` | bool | false | — | Colour Ramp |
| `mid_color3` | color | [0.2,0.2,0.2] | — | Colour Ramp |
| `color0` | color | [0,0,0] | — | Colour Ramp |
| `offset0` | float | 0 | -4..4 | Colour Ramp |
| `scale_lights` | float | 1 | 0..8 | Tone |
| `offset_darks` | float | 0 | -8..2 | Tone |
| `hue_shift` | float | 0 | -8..8 | Tone |
| `saturation` | float | 1 | -2..8 | Tone |
| `invert` | bool | false | — | Tone |
| `bg_brightness` | float | 1 | 0..8 | Composite |
| `combine` | enum | "Texture Only" | — | Composite |
| `input_opacity` | enum | "Normal" | — | Alpha |
| `output_opacity` | enum | "Copy From Input" | — | Alpha |
| `use_mask` | bool | false | — | Mask |
| `mask_use` | enum | "Luma" | — | Mask |
| `blur_mask` | float | 0.05 | 0..100 | Mask |
| `invert_mask` | bool | false | — | Mask |

Defaults: `frequency` 8, `radius` 1, `seed` 0.23, `rand_warp_amp` 0.2, `rand_warp_freq` 1, `shift` [0, 0], `warp_start` [0, 0], `warp_speed` [0.5, 0], `pre_scale_lights` 1, `pre_offset_darks` 0, `brightness1` 1, `color1` [1, 1, 1], `mid_color1_enable` off, `mid_color1` [0.7, 0.7, 0.7], `mid_color2_enable` off, `mid_color2` [0.5, 0.5, 0.5], `mid_color3_enable` off, `mid_color3` [0.2, 0.2, 0.2], `color0` [0, 0, 0], `offset0` 0, `scale_lights` 1, `offset_darks` 0, `hue_shift` 0, `saturation` 1, `invert` off, `bg_brightness` 1, `combine` Texture Only, `input_opacity` Normal, `output_opacity` Copy From Input, `use_mask` off, `mask_use` Luma, `blur_mask` 0.05, `invert_mask` off.

## Presets

| Preset | Description |
| --- | --- |
| `classic_spots` | Documented Sapphire defaults: soft white spots on black at Frequency 8, Radius 1, Seed 0.23, gentle bubble warp (Amp 0.2, Warp Speed [0.5, 0]) and white Color1. |
| `bokeh_dream` | Larger, softer overlapping bokeh spots in pale cyan and lilac with stronger warping and lifted dark tone. |
| `ink_splatter` | Small, dense high-contrast dark ink splatters on off-white with inverted tone and strong distortion. |
| `gold_confetti` | Warm metallic gold spots with five-stop ramp, boosted brightness and high saturation, drifting through a lively warp. |
| `magenta_halftone` | Tiny magenta spots with crisp saturated colour, inversion off and a warm tinted background overlay via Screen. |
| `frozen_bubbles` | Broad slow-warped icy blue bubbles with saturated highlights and an inverted pale background for a frosty negative look. |

## Approximations, bounds and fuel

- Sapphire's exact spot kernel, warp noise and colour-ramp internals are not publicly specified; this port is a clean-room closed-form approximation driven by the documented controls.
- Clean-room bounds are clamped as declared in the manifest (Frequency 0.01..100, Radius 0..2, Rand Warp Amp 0..8, Rand Warp Freq 0.01..64, Shift/Warp Start ±100, Warp Speed ±64, Pre Offset ±8, colour scale/brightness 0..8, Offset0 ±4, Offset Darks -8..2, Saturation -2..8).
- No sampling loops are used. Only the spot grid search is a bounded 3x3 loop; spot centre hashing uses 3 `hash2` calls per neighbour. Warp noise is skipped when Amp is 0; spot search is skipped when Radius is 0. Optional mask blur uses three fixed 5-tap separable passes. Peak cost is about 6 fBm noise calls + 9 hashed neighbour checks per pixel, constant in resolution and time.

Per-pixel work: 2 × 3-octave fBm (warp) only when Rand Warp Amp > 0, 9 hashed cells only when Radius > 0, 9 max/smoothstep evaluations; deterministic fuel bounded under 1024 units/pixel.

## Usage

```powershell
ninocut render start project.json --output out.mp4 --effect-plugin com.themikudev.mainfx.sapphire_texturespots --effect-preset classic_spots --json
```

Pass typed overrides with `--effect-params '{"frequency":{"keyframes":[{"frame":0,"value":8},{"frame":60,"value":8}],"interpolation":"ease"}}'`, an optional background with `--effect-input background=bg.png`, and an optional matte with `--effect-input mask=matte.png` together with `"use_mask":true`.

## Compatibility notes

- Clean-room port; numerical output will not be bit-identical to Boris FX Sapphire.
- No `version` field is declared in the manifest; package versioning is supplied by the release tag/packager.
- Manifest schema `ninocut.plugin/v3`, single effect, skills `SKILL.md`, 6 named presets applying parameter subsets over defaults.
