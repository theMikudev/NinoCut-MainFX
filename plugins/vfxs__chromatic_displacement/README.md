# VFX Chromatic Displacement

NinoCut MainFX clean-room effect `com.themikudev.mainfx.vfxs__chromatic_displacement` (catalog slug `vfxs__chromatic_displacement`, type effect). Clean-room remake of Maxon Red Giant VFX Suite **Chromatic Displacement**.

## Clean-room note

Public Maxon/Red Giant help documentation (Chromatic Displacement page and the VFX Suite research notes in `redgiant_v02.md`) was consulted only for the documented controls (Displace Amount, Displacement, Displacement Map Behavior, Displacement Layer Alpha, Soften Displacement Layer, Uniform Displacement, Displace X/Y, Displace Spread, Spread Chroma, Chroma Tint, Spread Quality) and their intent. Internal algorithms, kernels, ranges and defaults are undocumented; every formula, range, default and preset here is a clean-room choice.

## Behavior and formulas

- **Displacement map**: optional image input `displacement` (role map), sampled nearest with clamp edges. Red drives X and Green drives Y centered at 0.5: `v = (map - 0.5) * 2`. Alpha is read for Displacement Layer Alpha. When the input is omitted the source layer itself supplies R/G/A.
- **Map Behavior**: `Stretch Map to Fit` maps output pixels across the full map extent (using the map input's own dimensions); `Tile Map` repeats the map with `mod(coord, mapSize)`; `Center Map` places the map 1:1 at frame center and treats pixels outside the map rect as neutral (0.5, 0.5, alpha 0).
- **Displacement Layer Alpha**: `Use` multiplies the vector by map alpha; `Ignore` leaves it untouched; `Cut Out` multiplies by `smoothstep(0, 0.05, alpha)`, removing distortion outside the opaque map area.
- **Soften Displacement Layer** (0..50 px): optional pre-pass `cd_soft` (rgba32f) runs a compact 5-tap cross blur of R/G/A in map space (weights 0.40 centre + 0.15 per axis neighbour, nearest taps). At 0 the pass writes zeros without sampling and the shader reads the map directly, so no softening cost is paid.
- **Displacement vector**: with Uniform Displacement on, `gainX = gainY = Displace Amount/100`; off, `gainX = Displace X/100`, `gainY = Displace Y/100` (Displace Amount is ignored). Then `dx = (R - 0.5) * 2 * Displace Spread * gainX * alpha` and `dy = (G - 0.5) * 2 * Displace Spread * gainY * alpha`.
- **Spread Chroma**: adds a prismatic spectrum by sampling Red, Green and Blue at different multiples of the displacement vector: with `s = Spread Chroma/100`, `t = Chroma Tint/100`, `q = Spread Quality` (1..8), noise `n = noise2(x*0.0035*q, y*0.0035*q, 23) - 0.5`:
  - `scaleQ = 0.55 + 0.09*q`, `se = s * scaleQ`, `jitter = 1 + n * s * (0.20 + 0.04*q)`, `tr = t + 0.5*n*s`
  - `fR = 1 + se*(0.65 - 0.35*tr)*jitter`, `fG = 1 + se*(0.20 - 0.05*tr)*jitter`, `fB = 1 + se*(0.45 + 0.45*tr)*jitter`
  - R is sampled at `(x + dx*fR, y + dy*fR)`, G at `(x + dx*fG, y + dy*fG)`, B at `(x + dx*fB, y + dy*fB)`; alpha comes from the green sample.
  - At `t = 0` the coefficients (0.65, 0.20, 0.45) split red and blue around green; positive tint lowers red and raises blue (cooler), negative tint raises red and lowers blue (warmer). Higher Spread Quality increases separation and raises the spatial frequency/amplitude of the organic phase detail.
- **Sampling and alpha**: nearest source sampling with edge clamp; results are clamped to [0, 1] and output premultiplied RGBA8 at source dimensions.
- **Early-outs**: zero displacement vector copies the source unchanged (no map or source reads beyond the defaults); `Spread Chroma = 0` takes the single-coordinate path (4 source reads, zero noise evaluations, no channel scaling); `Soften Displacement Layer = 0` skips map blur sampling; `Center Map` outside the map rect reads no map.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| displace_amount | float | `0` | 0..300 (%) | Displacement | Master strength for both axes when Uniform Displacement is on (0 = neutral early-out). |
| displace_spread | float | `20` | 0..200 px | Displacement | Displacement distance in pixels at full map deflection and 100% amount. |
| uniform_displacement | bool | `true` | bool | Displacement | On: Displace Amount drives both axes. Off: Displace X/Y drive each axis independently. |
| displace_x | float | `100` | -400..400 (%) | Displacement | Signed horizontal gain used when Uniform Displacement is off. |
| displace_y | float | `100` | -400..400 (%) | Displacement | Signed vertical gain used when Uniform Displacement is off. |
| spread_chroma | float | `0` | 0..200 (%) | Chroma Spectrum | Rainbow/prismatic separation of R/G/B along the displacement vector. |
| chroma_tint | float | `0` | -100..100 | Chroma Spectrum | Positive shifts cooler blue, negative shifts warmer red. |
| spread_quality | int | `4` | 1..8 | Chroma Spectrum | Separation and organic detail granularity (closed-form noise, no extra taps). |
| map_behavior | enum | `"Stretch Map to Fit"` | Center Map, Stretch Map to Fit, Tile Map | Displacement Map | Positioning of the displacement layer relative to the frame. |
| layer_alpha | enum | `"Use"` | Use, Ignore, Cut Out | Displacement Map | How map alpha affects the distortion. |
| soften_displacement_layer | float | `0` | 0..50 px | Displacement Map | Compact 5-tap cross blur of the map layer to soften distortions. |

## Presets

| Preset | Description | Parameters |
| --- | --- | --- |
| subtle_refraction | Gentle glass-like warp with slight prism separation. | `displace_amount 15, displace_spread 20, spread_chroma 20, chroma_tint 0, spread_quality 3, soften_displacement_layer 0` |
| prism_split | Strong prismatic separation along a moderate displacement. | `displace_amount 35, displace_spread 28, spread_chroma 85, chroma_tint 0, spread_quality 6, soften_displacement_layer 1` |
| warm_glass | Warm refraction dominated by red separation. | `displace_amount 40, displace_spread 24, spread_chroma 70, chroma_tint -65, spread_quality 4, soften_displacement_layer 2` |
| cool_glass | Cool refraction dominated by blue separation. | `displace_amount 40, displace_spread 24, spread_chroma 70, chroma_tint 65, spread_quality 4, soften_displacement_layer 2` |
| rainbow_haze | Wide organic rainbow haze with softened map detail. | `displace_amount 60, displace_spread 36, spread_chroma 120, chroma_tint 15, spread_quality 8, soften_displacement_layer 4` |
| soft_heat | Soft heat-haze ripple with a centered softened map. | `displace_amount 22, displace_spread 18, spread_chroma 15, chroma_tint 0, spread_quality 2, soften_displacement_layer 6, map_behavior "Center Map"` |
| x_stretch_only | Horizontal-only stretch, tiled map, cut-out alpha, chroma fringing. | `displace_amount 40, displace_spread 30, uniform_displacement false, displace_x 180, displace_y 0, spread_chroma 55, chroma_tint 10, spread_quality 5, map_behavior "Tile Map", layer_alpha "Cut Out"` |

## Inputs and output

Implicit `source` (premultiplied RGBA) plus optional `displacement` (role `map`). `rgba8`, dimensions `same`, premultiplied RGBA at source dimensions.

## Caps, approximations, and fuel

- **Defaults and ranges**: the vendor docs give no numeric ranges; defaults (Displace Amount 0, Displace Spread 20 px, Spread Chroma 0, Chroma Tint 0, Spread Quality 4, Stretch Map to Fit, Use alpha, Soften 0) and all bounds are clean-room choices. Displace Amount defaults to 0 as the guide says to drag it off 0 to see the effect.
- **Map vector convention**: Red = X and Green = Y centered at 0.5 is a clean-room convention; the vendor's channel encoding is undocumented.
- **Spread Chroma / Tint / Quality**: the rainbow spectrum is approximated by per-channel displacement-scale coefficients plus a closed-form value-noise phase jitter; Chroma Tint shifts the coefficients between warm (red-heavy) and cool (blue-heavy). Spread Quality changes separation gain and noise frequency/amplitude instead of changing a sampling kernel.
- **Soften Displacement Layer**: compact 5-tap cross blur (0.40/0.15) in map space; the vendor blur kernel is undocumented. Because the blur runs in map space, map-space tile/center addressing is preserved.
- **No displacement layer**: falls back to the source layer's own R/G/A as the map, so the effect still works without an extra input.
- **Filtering**: nearest sampling only (no supersampling, no bilinear/bicubic, no mip chain); displaced samples clamp at frame edges.
- **Fuel (SDK 1.8.0, 2,000,000,000 cap at HD)**: single final shader. Zero displacement: 0 map/source reads (early-out, default frame passthrough). Non-chroma path: 3 map reads (R, G, A at one coordinate) + 4 source reads (R, G, B, A at one shifted coordinate) = 7 reads/px. Chroma path: 3 map reads + 4 source reads at three channel-shifted coordinates (R at red scale, G and A at green scale, B at blue scale) = 7 reads/px plus 1 closed-form `noise2` evaluation per pixel. `Soften Displacement Layer > 0` adds one rgba32f pre-pass with 5 taps x 3 channels (15 nearest map reads/px); at 0 the pass writes zeros with no reads. Shader has no loops; the pass loop is a fixed 5 iterations. All active paths stay at 7 reads/px plus the optional 15-read soften pass, so full-frame HD should stay comfortably inside the 2B budget; still verify `fuel_used` in your target region when enabling map softening on very large frames.
