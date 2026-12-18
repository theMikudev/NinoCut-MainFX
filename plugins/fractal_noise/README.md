# Fractal Noise

NinoCut MainFX effect `com.themikudev.mainfx.fractal_noise`, ported from After Effects 27.0.1 Noise & Grain -> Fractal Noise (catalog `fx-native-fractal-noise`). Output is `rgba8`, same dimensions, premultiplied RGBA.

Fractal Noise generates grayscale fractal noise from a seeded grid for organic backgrounds, textures, luma mattes and displacement maps. NinoCut implements the documented controls (Fractal Type, Noise Type, Invert, Contrast, Brightness, Overflow, Transform with Perspective Offset, Complexity, Sub Influence, Sub Scaling, Sub Rotation, Sub Offset, Center Subscale, Evolution, Cycle Evolution, Cycle, Random Seed, Opacity, Blending Mode) on top of the DSL v3 deterministic hash noise. Adobe does not publish the internal grid algorithm, numeric defaults, or the option names of Fractal Type / Noise Type; the formulas and option lists below are the explicit NinoCut definitions.

## Behavior and formulas

- **Noise grid (`noise_type`):** Every layer is a 3D value-noise field built from `hash3` at the eight integer cell corners, interpolated with the chosen fade curve: **Linear** `t`, **Soft Linear** `t^2(3-2t)`, **Spline** `t^3(t(6t-15)+10)`, **Anti-aliased** average of Soft Linear evaluated at `(u-0.15, v-0.15)` and `(u+0.15, v+0.15)`. The third axis `z` is required for smooth Evolution.
- **Transform:** With `C = ((W-1)/2, (H-1)/2)`, the pixel offset is `(x - Cx - offsetX*W, y - Cy - offsetY*H)`. Uniform Scaling on uses `Scale` for both axes; off uses `Scale Width` and `Scale Height`. One base noise cell spans `100 px * Scale/100` (i.e. `Scale` pixels at 100%; 100 = 100 px cells). The sample coordinate is rotated by `Rotation + layerRotation` around the layer center and divided by the layer cell size. With **Perspective Offset** on, layer `k` multiplies the base offset by `1 + 0.65*k`, so a non-zero Offset separates layers in apparent depth.
- **Complexity and Sub Settings:** `octs = clamp(round(complexity), 1, 6)` (capped at 6 octaves for the 200M fuel budget). Layer `k = 0..octs-1` has cell scale `(sub_scaling/100)^k` (default 50% -> each layer is half the size of the previous), rotation `Rotation + k*Sub Rotation`, and offset `k*Sub Offset` (normalized layer coordinates) added to the base offset; **Center Subscale** on disables the accumulated Sub Offset so layers stack on the same center. Layer weights are `w_k = (sub_influence/100)^k`; the combined value is `sum(w_k*v_k)/sum(w_k)`. Sub Influence 100% gives all layers equal weight, 50% halves each successive layer, 0% collapses to Complexity 1.
- **Fractal Types (per-layer value `v` from the base grid `n` in 0..1):**
  - **Basic:** `v = n` (smooth clouds).
  - **Turbulent Smooth:** `v = (1 - |2n - 1|)^1.15` (soft bright veins where the grid crosses 0.5).
  - **Turbulent Sharp:** `v = (1 - |2n - 1|)^2.6` (thin, sharp bright filaments).
  - **Dynamic:** two half-frequency warp samples offset the domain before sampling: `v = n(u + 1.1*(wx-0.5), v + 1.1*(wy-0.5))` (3 grid evaluations per layer).
  - **Dynamic Twist:** the domain is rotated by `(n_low - 0.5)*4 rad` around the layer origin before sampling (2 evaluations per layer).
  - **Max:** `v = max(n(u, v), n(1.37u + 31.7, 1.37v + 11.3))`.
  - **Smeary:** anisotropic sample at `(0.32u + 13.1, 1.75v + 5.7)` creating horizontal streaks.
  - **Rocker:** `v = 0.5 + 0.5*sin((n - 0.5)*6)`, banded wave folds.
  - **Rocker Bumpy:** Rocker plus `0.22*(2n_hf - 1)` high-frequency bumps at 4.1x frequency, clamped 0..1.
  - **Subscale:** `v = 0.5*n(u,v) + 0.5*n(2u + 31.3, 2v + 17.9)` (self-similar double scale inside each layer).
  - **Small Bumps:** `v = clamp(n + 0.30*(|2n_hf - 1| - 0.35), 0, 1)` with a 3.3x high-frequency grid.
  Every fractal type evaluates the chosen Noise Type, layer seed `random_seed*7.13 + 11 + k*13.37`, and the shared Evolution axis.
- **Evolution:** `evolution` is in revolutions. Without Cycle Evolution the third noise axis is `z = 2 * evolution`; Evolution 0, 1 and 2 revolutions are all different, continuous states (progressive, like After Effects). With **Cycle Evolution** on, `cycle` bounds the loop: `phase = mod(evolution, max(cycle, 0.01)) / max(cycle, 0.01)`, `angle = 2*pi*phase*max(round(cycle), 1)`; each layer's noise coordinate is drifted on a circle `u += 0.75*(cos(angle)-1), v += 0.75*sin(angle)` and z = 0. State at Evolution 0 and Evolution = Cycle is identical, so keyframing Evolution 0 -> Cycle loops seamlessly; for Cycle 2 use Evolution keyframes from 0 to 2.
- **Invert, Contrast, Brightness:** combined noise `v` is inverted if requested (`v = 1 - v`), then `v = (v - 0.5) * Contrast/100 + 0.5 + Brightness/100` (Contrast default 100, range 0..400; Brightness -100..100 maps to -1..+1).
- **Overflow:** **Clip** `clamp(v,0,1)`; **Soft Clamp** `0.5 + 0.5*tanh((v-0.5)*2.5)`; **Wrap Back** `w = mod(v,2); v = w > 1 ? 2 - w : w`; **Allow HDR Results** leaves `v` unclamped. Because the NinoCut output is RGBA8, HDR values survive through opacity and blend math and are quantized to 0..1 at the final output only.
- **Opacity and Blending Mode:** generated grayscale color `Cs = v` with generated alpha `pa = opacity/100`. **None** outputs `(v*pa, v*pa, v*pa, pa)`. Other modes composite over the original premultiplied source (`ab` = source alpha, `Cb` = straight source RGB, `src` = premultiplied source):
  `co = pa*Cgen*(1-ab) + src*(1-pa) + pa*ab*B(Cb, Cgen)`, `ao = pa + ab*(1-pa)` with `Cgen = v` (grayscale) and `B` = Normal `Cs`, Add `Cb+Cs`, Screen `Cb+Cs-Cb*Cs`, Multiply `Cb*Cs`, Overlay `Cb<0.5 ? 2CbCs : 1-2(1-Cb)(1-Cs)`, Darken `min`, Lighten `max`, Soft Light (W3C pegtop/cubic), Hard Light (Overlay with Cb/Cs swapped), Difference `|Cb-Cs|`.
  **Hue** sets `Cgen = HSL(fract(v), S_src, L_src)` (noise becomes hue, source saturation and lightness kept; grayscale source with S=0 is unchanged). **Saturation** sets `Cgen = HSL(H_src, clamp(v,0,1), L_src)` when the source has saturation > 0.0001, and leaves grayscale source unchanged.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| fractal_type | enum | "Basic" | Basic, Turbulent Smooth, Turbulent Sharp, Dynamic, Dynamic Twist, Max, Smeary, Rocker, Rocker Bumpy, Subscale, Small Bumps | Fractal grid character: Basic (smooth value noise), Turbulent Smooth / Turbulent Sharp (ridged /2n-1/ folded into bright veins, softened or sharpened), Dynamic (domain-warped), Dynamic Twist (twisted domain), Max (max of two grids), Smeary (anisotropic streaks), Rocker (banded sine folds), Rocker Bumpy (Rocker plus small bumps), Subscale (mixed double-scale detail), Small Bumps (base cloud plus small bumps). |
| noise_type | enum | "Soft Linear" | Linear, Soft Linear, Spline, Anti-aliased | Interpolation between grid corner values: Linear (bilinear, creased), Soft Linear (cubic smoothstep), Spline (quintic, smoothest), Anti-aliased (2-tap average of Soft Linear at +-0.15 cells). |
| invert | bool | false | bool | Inverts the noise (black becomes white and white becomes black) before Contrast and Brightness. |
| contrast | float | 100 | 0..400 (percent) | Contrast around 0.5: v = (noise - 0.5) * Contrast/100 + 0.5 + Brightness/100. 100 leaves contrast unchanged. |
| brightness | float | 0 | -100..100 (percent) | Adds Brightness/100 to the contrasted noise value before Overflow. |
| overflow | enum | "Clip" | Clip, Soft Clamp, Wrap Back, Allow HDR Results | Overflow remaps values outside 0..1: Clip clamps to 0..1; Soft Clamp compresses smoothly with 0.5 + 0.5*tanh((v-0.5)*2.5); Wrap Back reflects values back into 0..1; Allow HDR Results leaves values unclamped (the RGBA8 output still quantizes to 0..1 at the end). |
| rotation | float | 0 | -1080..1080 (degrees) | Rotates the noise pattern counterclockwise on screen around the layer center. |
| uniform_scaling | bool | true | bool | On: Scale is used for both axes. Off: Scale Width and Scale Height are used. |
| scale | float | 100 | 1..10000 (percent) | Uniform transform scale in percent; the base noise cell is 100 px at Scale 100 (cell size in pixels = Scale at 100% height). |
| scale_width | float | 100 | 1..10000 (percent) | Horizontal noise cell size in pixels (100 = 100 px) when Uniform Scaling is off. |
| scale_height | float | 100 | 1..10000 (percent) | Vertical noise cell size in pixels (100 = 100 px) when Uniform Scaling is off. |
| offset | vec2 | [0,0] | normalized vec2 (0..1 = layer) | Shifts the noise layers in normalized layer coordinates (0..1 = layer width/height). |
| perspective_offset | bool | false | bool | Gives successive sub layers increasing offset depth (layer k offset multiplied by 1 + 0.65*k) so Offset creates parallax-like depth between layers. |
| complexity | int | 4 | 1..6 | Number of noise layers combined. Capped at 6 octaves (NinoCut fuel cap); higher values add depth and detail. |
| sub_influence | float | 75 | 0..100 (percent) | Influence ratio between successive layers: layer k has weight (Sub Influence/100)^k. 100% = equal influence, 50% = each layer half the previous, 0% = looks like Complexity 1. |
| sub_scaling | float | 50 | 1..200 (percent) | Scale of each layer relative to the previous one; 50% keeps halving the cell size for finer detail. |
| sub_rotation | float | 0 | -180..180 (degrees) | Rotation of each noise layer relative to the previous one. |
| sub_offset | vec2 | [0,0] | normalized vec2 (0..1 = layer) | Position shift of each noise layer relative to the previous one, in normalized layer coordinates. |
| center_subscale | bool | false | bool | When on, every sub layer is calculated from the same center (Sub Offset accumulation is disabled), stacking layers on top of each other. |
| evolution | float | 0 | -100..100 (revolutions) | Progressive evolution in revolutions. Without Cycle Evolution the noise morphs smoothly through a 3D noise volume (0, 1 and 2 revolutions all look different). With Cycle Evolution the state loops. |
| cycle_evolution | bool | false | bool | Forces Evolution to return to its starting state every Cycle revolutions using a circular domain orbit; keep Evolution between 0 and Cycle for a seamless loop. |
| cycle | float | 1 | 0.1..10 (revolutions) | Number of Evolution revolutions per loop when Cycle Evolution is on; Evolution is wrapped modulo Cycle and mapped onto round(Cycle) circular turns. |
| random_seed | int | 0 | 0..9999 | Reseeds every noise layer without changing Evolution timing; animating it flashes. |
| opacity | float | 100 | 0..100 (percent) | Opacity of the generated noise layer (0..100). |
| blending_mode | enum | "Normal" | None, Normal, Add, Screen, Multiply, Overlay, Darken, Lighten, Soft Light, Hard Light, Difference, Hue, Saturation | None renders the noise alone (opaque grayscale at Opacity 100). Normal, Add, Screen, Multiply, Overlay, Darken, Lighten, Soft Light, Hard Light and Difference composite the generated grayscale noise layer (generated alpha = Opacity/100) over the source; Hue renders the noise as hue while keeping source saturation and lightness; Saturation renders the noise as saturation while keeping source hue and lightness (grayscale source is unchanged). |

## Presets

| Preset | Description | Key Values |
| --- | --- | --- |
| clouds | Classic soft grayscale cloud noise rendered alone. | fractal_type="Basic", noise_type="Soft Linear", contrast=140, brightness=0, overflow="Clip", scale=48, complexity=4, sub_influence=75, sub_scaling=50, evolution=0, random_seed=0, opacity=100, blending_mode="Normal" |
| wispy_turbulence | Soft ridged turbulence with moderate contrast. | fractal_type="Turbulent Smooth", noise_type="Soft Linear", contrast=130, scale=45, complexity=4, sub_influence=65, sub_scaling=55, opacity=100, blending_mode="Normal" |
| sharp_veins | High-contrast sharp turbulent filaments with Wrap Back detail. | fractal_type="Turbulent Sharp", noise_type="Spline", contrast=170, overflow="Wrap Back", scale=42, complexity=4, sub_influence=70, opacity=100, blending_mode="Normal" |
| dynamic_plasma | Domain-warped dynamic noise at 0.35 revolutions of Evolution. | fractal_type="Dynamic", noise_type="Soft Linear", contrast=135, scale=48, complexity=4, sub_influence=75, evolution=0.35, random_seed=3, opacity=100, blending_mode="Normal" |
| dynamic_twist | Twisted dynamic swirls previewed with Screen over the source. | fractal_type="Dynamic Twist", noise_type="Soft Linear", contrast=155, scale=52, rotation=25, complexity=4, evolution=0.2, opacity=70, blending_mode="Screen" |
| smeary_fog | Anisotropic smeary streaks with lowered contrast and raised brightness. | fractal_type="Smeary", noise_type="Soft Linear", contrast=110, brightness=12, scale=64, rotation=15, complexity=3, opacity=85, blending_mode="Screen" |
| rocker_bands | Banded sine-folded Rocker noise. | fractal_type="Rocker", noise_type="Soft Linear", contrast=130, scale=46, complexity=3, opacity=100, blending_mode="Normal" |
| small_bumps | Base clouds with small bubbles and fine detail. | fractal_type="Small Bumps", noise_type="Spline", contrast=150, scale=40, complexity=4, sub_influence=60, sub_scaling=45, opacity=100, blending_mode="Normal" |
| loop_cycle_clouds | Seamless looping Evolution cycle over 2 revolutions with seed 7. | fractal_type="Basic", noise_type="Soft Linear", contrast=135, scale=50, complexity=4, evolution=1.25, cycle_evolution=true, cycle=2, random_seed=7, opacity=100, blending_mode="Normal" |
| hdr_screen_overlay | Allow HDR Results with raised contrast screened over the source at 60% opacity. | fractal_type="Dynamic", noise_type="Soft Linear", contrast=260, brightness=5, overflow="Allow HDR Results", scale=45, complexity=4, opacity=60, blending_mode="Screen" |
| hue_recolor | Noise used as hue while keeping the source saturation and lightness. | fractal_type="Basic", noise_type="Soft Linear", contrast=180, scale=42, complexity=3, opacity=85, blending_mode="Hue" |
| soft_clamp_matte | Soft Clamp overflow useful as a subtle luma matte texture. | fractal_type="Turbulent Smooth", noise_type="Soft Linear", contrast=180, overflow="Soft Clamp", scale=45, complexity=4, opacity=100, blending_mode="None" |

## Defaults and fidelity notes

Adobe documents Contrast default 100, the Overflow modes (Clip, Soft Clamp, Wrap Back, Allow HDR Results), progressive Evolution revolutions, Cycle Evolution returning to the starting state each Cycle, and Hue/Saturation blending behavior; it does not publish numeric defaults for the other controls, the grid algorithm, or the Fractal Type and Noise Type option lists. NinoCut defaults: Fractal Type `Basic`, Noise Type `Soft Linear`, Invert off, Contrast 100, Brightness 0, Overflow `Clip`, Rotation 0, Uniform Scaling on, Scale 100, Offset [0,0], Perspective Offset off, Complexity 4 (range 1..6, capped at 6), Sub Influence 75%, Sub Scaling 50%, Sub Rotation 0, Sub Offset [0,0], Center Subscale off, Evolution 0, Cycle Evolution off, Cycle 1, Random Seed 0, Opacity 100, Blending Mode `Normal`. The fractal type formulas, the 3D hash-value-noise grid, the circular Cycle Evolution orbit and the Perspective Offset depth multiplier are NinoCut definitions. Hue/Saturation blending is implemented with source HSL as described above.

## Limits and fuel

- Complexity is capped at 6 octaves (single loop, at most 6 iterations; fractal types with domain warps evaluate up to 3 grid samples per layer, Anti-aliased uses 2 taps per grid sample).
- No nested loops; fully deterministic per pixel, frame and parameter set.
- Output is RGBA8 premultiplied; Allow HDR Results cannot return true 32-bit floats from an RGBA8 output.

## Usage

```pwsh
ninocut render start project.json --output out.mp4 --frames 0:60 `
  --effect-plugin com.themikudev.mainfx.fractal_noise `
  --effect-preset clouds --session-id <ID> --json
```
