# Turbulent Noise

NinoCut MainFX effect `com.themikudev.mainfx.turbulent_noise`, ported from After Effects 27.0.1 Noise & Grain -> Turbulent Noise (catalog `fx-native-turbulent-noise`). Output is `rgba8`, same dimensions, premultiplied RGBA.

Turbulent Noise is the modern, higher-performance sibling of Fractal Noise: it generates the same kind of seeded grayscale fractal noise for organic backgrounds, textures, luma mattes and displacement maps, but has no Cycle controls and adds **Turbulence Factor**, which makes smaller noise features move faster than larger ones. Control names and documented behavior match Fractal Noise except where noted below. Adobe does not publish the grid algorithm, numeric defaults or the Fractal Type / Noise Type option names; the formulas and option lists are explicit NinoCut definitions (identical to Fractal Noise).

## Behavior and formulas

- **Noise grid (`noise_type`):** 3D value noise from `hash3` at the eight cell corners with fade curve **Linear** `t`, **Soft Linear** `t^2(3-2t)`, **Spline** `t^3(t(6t-15)+10)`, or **Anti-aliased** (average of Soft Linear at +-0.15 cells). The third axis `z` carries Evolution.
- **Transform:** identical to Fractal Noise. `C = ((W-1)/2, (H-1)/2)`; offset is `(offsetX*W, offsetY*H)`; Uniform Scaling on uses `Scale`, off uses `Scale Width` / `Scale Height`; one base cell spans `Scale` pixels at 100% (100 px default); rotation in degrees counterclockwise on screen. Perspective Offset multiplies layer `k`'s offset by `1 + 0.65*k`.
- **Complexity and Sub Settings:** `octs = clamp(round(complexity), 1, 6)`; layer `k` cell scale `(sub_scaling/100)^k` and weight `(sub_influence/100)^k`, combined as `sum(w_k*v_k)/sum(w_k)`. As documented for Turbulent Noise, only Sub Influence and Sub Scaling are exposed (no Sub Rotation, Sub Offset or Center Subscale).
- **Fractal Types:** Basic, Turbulent Smooth, Turbulent Sharp, Dynamic, Dynamic Twist, Max, Smeary, Rocker, Rocker Bumpy, Subscale, Small Bumps - formulas are identical to Fractal Noise (see that plugin's README): Basic `n`; Turbulent Smooth `(1-|2n-1|)^1.15`; Turbulent Sharp `(1-|2n-1|)^2.6`; Dynamic domain-warped with two half-frequency grids (`1.1*(w-0.5)`); Dynamic Twist rotates the domain by `(n_low-0.5)*4 rad`; Max `max(n(u,v), n(1.37u+31.7, 1.37v+11.3))`; Smeary anisotropic `(0.32u+13.1, 1.75v+5.7)`; Rocker `0.5+0.5*sin((n-0.5)*6)`; Rocker Bumpy adds `0.22*(2n_hf-1)`; Subscale `0.5n(u,v)+0.5n(2u+31.3, 2v+17.9)`; Small Bumps adds `0.30*(|2n_hf-1|-0.35)` at 3.3x frequency.
- **Evolution and Turbulence Factor:** `evolution` is in revolutions. Layer `k` samples the noise volume at `z_k = 2 * evolution * (1 + turbulence_factor * k)`. Because `k` increases as cells get smaller (Sub Scaling < 100%), finer layers move faster when Turbulence Factor > 0; at 0 every layer evolves at the same speed like Fractal Noise. There are no Cycle Evolution or Cycle controls; Evolution is progressive (0, 1 and 2 revolutions all look different) and never returns to its start on its own.
- **Invert, Contrast, Brightness, Overflow:** identical to Fractal Noise - invert first, then `(v-0.5)*Contrast/100 + 0.5 + Brightness/100`, then Overflow: Clip, Soft Clamp `0.5+0.5*tanh((v-0.5)*2.5)`, Wrap Back `w=mod(v,2); w>1?2-w:w`, or Allow HDR Results (no remap; RGBA8 quantizes at output).
- **Opacity and Blending Mode:** identical to Fractal Noise: generated grayscale color `v`, generated alpha `pa = opacity/100`, **None** outputs the grayscale layer alone, other modes use `co = pa*Cgen*(1-ab) + src*(1-pa) + pa*ab*B(Cb, Cgen)`, `ao = pa + ab*(1-pa)`; supports Normal, Add, Screen, Multiply, Overlay, Darken, Lighten, Soft Light, Hard Light, Difference plus **Hue** (`Cgen = HSL(fract(v), S_src, L_src)`) and **Saturation** (`Cgen = HSL(H_src, clamp(v,0,1), L_src)`, grayscale source unchanged).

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
| evolution | float | 0 | -100..100 (revolutions) | Evolution of the noise in revolutions. The third noise axis is z = 2*evolution*(1 + Turbulence Factor*k) per layer, so smaller (finer) features move faster; 0, 1 and 2 revolutions all look different. |
| turbulence_factor | float | 1 | 0..5 | How much faster smaller noise features move relative to larger ones: layer k evolves at speed factor 1 + Turbulence Factor*k. 0 makes all layers move together like Fractal Noise; larger values make the noise roil. |
| random_seed | int | 0 | 0..9999 | Reseeds every noise layer without changing Evolution timing; animating it flashes. |
| opacity | float | 100 | 0..100 (percent) | Opacity of the generated noise layer (0..100). |
| blending_mode | enum | "Normal" | None, Normal, Add, Screen, Multiply, Overlay, Darken, Lighten, Soft Light, Hard Light, Difference, Hue, Saturation | None renders the noise alone (opaque grayscale at Opacity 100). Normal, Add, Screen, Multiply, Overlay, Darken, Lighten, Soft Light, Hard Light and Difference composite the generated grayscale noise layer (generated alpha = Opacity/100) over the source; Hue renders the noise as hue while keeping source saturation and lightness; Saturation renders the noise as saturation while keeping source hue and lightness (grayscale source is unchanged). |

## Presets

| Preset | Description | Key Values |
| --- | --- | --- |
| modern_clouds | Balanced smooth cloud noise rendered alone. | fractal_type="Basic", noise_type="Soft Linear", contrast=135, scale=48, complexity=4, sub_influence=75, sub_scaling=50, turbulence_factor=1, opacity=100, blending_mode="Normal" |
| roiling_turbulence | Fast-moving fine layers (Turbulence Factor 2) at 0.4 revolutions of Evolution. | fractal_type="Turbulent Smooth", noise_type="Soft Linear", contrast=140, scale=46, complexity=5, sub_influence=70, sub_scaling=55, evolution=0.4, turbulence_factor=2, random_seed=2, opacity=100, blending_mode="Normal" |
| sharp_storm | Sharp turbulent filaments with Spline interpolation and Wrap Back. | fractal_type="Turbulent Sharp", noise_type="Spline", contrast=175, overflow="Wrap Back", scale=42, complexity=4, evolution=0.15, turbulence_factor=1.5, opacity=100, blending_mode="Normal" |
| dynamic_plasma | Domain-warped Dynamic noise screened over the source at 65% opacity. | fractal_type="Dynamic", noise_type="Soft Linear", contrast=150, scale=48, complexity=4, evolution=0.5, turbulence_factor=1.25, opacity=65, blending_mode="Screen" |
| max_webbing | Max-combined grids for dense bright webbing. | fractal_type="Max", noise_type="Soft Linear", contrast=150, scale=42, complexity=4, turbulence_factor=0.75, opacity=100, blending_mode="Normal" |
| smeary_mist | Smeary anisotropic mist with lowered contrast and Screen blend. | fractal_type="Smeary", noise_type="Soft Linear", contrast=112, brightness=8, scale=62, rotation=10, complexity=3, opacity=80, blending_mode="Screen" |
| rocker_bumpy | Banded Rocker Bumpy waves with Soft Clamp overflow. | fractal_type="Rocker Bumpy", noise_type="Soft Linear", contrast=150, overflow="Soft Clamp", scale=44, complexity=3, opacity=100, blending_mode="Normal" |
| subscale_overlay | Subscale noise overlaid on the source at 70% opacity. | fractal_type="Subscale", noise_type="Soft Linear", contrast=130, scale=45, complexity=4, sub_scaling=45, opacity=70, blending_mode="Overlay" |
| small_bumps_hue | Small Bumps with seed 11 previewed as hue while keeping source saturation/lightness. | fractal_type="Small Bumps", noise_type="Spline", contrast=160, scale=38, complexity=4, sub_influence=60, random_seed=11, opacity=85, blending_mode="Hue" |
| hdr_add_detail | Allow HDR Results with high contrast added over the source. | fractal_type="Dynamic Twist", noise_type="Soft Linear", contrast=240, overflow="Allow HDR Results", scale=48, complexity=4, opacity=55, blending_mode="Add" |

## Defaults and fidelity notes

Adobe documents Contrast default 100, Overflow modes, Evolution as progressive, and Turbulence Factor 0 as the Fractal Noise-equivalent baseline; it does not publish numeric defaults for the other controls or the grid algorithm. NinoCut defaults: Fractal Type `Basic`, Noise Type `Soft Linear`, Invert off, Contrast 100, Brightness 0, Overflow `Clip`, Rotation 0, Uniform Scaling on, Scale 100, Offset [0,0], Perspective Offset off, Complexity 4 (range 1..6, capped at 6), Sub Influence 75%, Sub Scaling 50%, Evolution 0, Turbulence Factor 1 (0..5), Random Seed 0, Opacity 100, Blending Mode `Normal`. Unlike After Effects, no Cycle controls exist by design; use Fractal Noise for looping animations. The Turbulence Factor speed law `1 + factor*k` is a NinoCut definition.

## Limits and fuel

- Complexity capped at 6 octaves (single loop, at most 6 iterations; up to 3 grid evaluations per layer, Anti-aliased doubles each grid evaluation).
- No nested loops; deterministic per pixel, frame and parameter set. Output is RGBA8 premultiplied; Allow HDR Results is quantized at the output.

## Usage

```pwsh
ninocut render start project.json --output out.mp4 --frames 0:60 `
  --effect-plugin com.themikudev.mainfx.turbulent_noise `
  --effect-preset roiling_turbulence --session-id <ID> --json
```
