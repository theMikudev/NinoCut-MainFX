# BCC Caustics

NinoCut MainFX effect `com.themikudev.mainfx.bcc_caustics` — clean-room v3 implementation of **BCC Caustics** (Boris FX Continuum 2027, category *BCC Textures*).

Simulates light refracting through a moving water surface and projected onto another surface, producing pool-floor caustic light networks. It can also be used as a generator for plasma fields, smoky patterns and mattes. Built only from public documentation; no vendor code or presets were used.

## Documentation mapping

| Documented control / group | Implementation |
| --- | --- |
| View (Final Output / Wave Source / Color Source) | `view`: Final Output composites the caustics; Wave Source shows the wave height map as grayscale; Color Source shows the colorized caustic light layer over black. Diagnostics are premultiplied by source alpha. |
| Compositing (None + apply modes) | `compositing`: Normal, Add, Screen (default), Multiply, Overlay, Darken, Lighten, Soft Light, Hard Light, Difference, None. None ignores the filtered clip and screens the caustic light over a solid Color-control background. |
| Wave Source (Fractals / Filtered Layer / Aux Layer) | `wave_source`. Filtered Layer reads the source; Aux Layer reads the optional `aux_layer` input and falls back to Fractals when absent. |
| Color Source (Color Control / Filtered Layer / Aux Layer) | `color_source`. Filtered Layer tints caustics with source RGB; Aux Layer uses `aux_layer` RGB and falls back to Color control when absent or transparent. |
| Alpha Source (Unmult Image / Opaque / Filtered Layer / Aux Layer) | `alpha_source`: Opaque (default, alpha 1); Unmult Image (clamped caustic intensity becomes premultiplied alpha); Filtered Layer (source alpha); Aux Layer (`aux_layer` alpha, fallback source alpha). |
| Aux Layer | Platform mapping: the timeline layer picker becomes the optional image input `aux_layer` (`--effect-input aux_layer=<image>`). NinoCut plugins cannot enumerate timeline layers. |
| Wave Channel (Luminance / Brightness / Alpha / Red / Green / Blue) | `wave_channel` for Filtered/Aux wave sources: Rec.709 luminance, HSV value (max RGB), alpha, or R/G/B channel of straight RGB. |
| Wave Smoothing | `wave_smoothing` 0..100%: center-height 5-tap cross low-pass with radius 0.5..9.5 px. |
| Wave Height / Wave Area Scale / Projection Distance | `wave_height` 0..10, `wave_area_scale` 0.1..5, `projection_distance` 0.1..5 drive the lens focusing strength; area scale also sets fractal feature size or zooms image wave maps about the layer center. |
| Color / Brightness / Contrast | `color`, `brightness` -100..100, `contrast` 0..400% (100% neutral). |
| Wispiness / Softness / Sampling Density | `wispiness` 0..100%, `softness` 0..100% (9-tap blur when > 0.5%), `sampling_density` 0..100% (derivative stencil half-step 1..4 px). |
| Fractal Wave Generation (Frequency, Detail, X/Y Position, Mutation Rate, Random Seed) | `fractal_frequency`, `fractal_detail` (octaves rounded/capped 1..8), `x_position`, `y_position` (0..1 frame center), `mutation_rate` (3D noise evolution per second using deterministic timeline `time`), `random_seed` (int 0..10000). |
| Mix with Original | `mix_with_original` 0..100%; 0 = effect, 100 = original. |

Boris FX does not publish numeric defaults, ranges or internal formulas. Defaults, bounds, presets and formulas below are clean-room choices. Mocha/Pixel Chooser masking, layer selection, Compare Mode, FX Editor presets and host colour-management menus are omitted.

## Formulas (clean-room)

1. **Wave field** (pass `ca_wave_pass`, float RGBA32F).
   - *Fractals*: normalized centered pattern coordinates use `base = (1 + 0.9 * fractal_frequency) / wave_area_scale` and `qx = ((x+0.5)/width - x_position) * (width/height) * base * 2`, `qy = ((y+0.5)/height - y_position) * base * 2`. Evolution is `z = seed * 1.371 + time * mutation_rate * 0.45`. Two 2-octave fbm fields warp the coordinates by amplitude `0.30 + 0.55 * wispiness`. The height is `clamp(fbm3(q) + (wisp - 0.5) * 0.42 * (ridge2 - 0.45), 0, 1)`, where `ridge2 = 1 - |2*fbm3(2.3q + offsets, 2 octaves) - 1|`.
   - *Filtered Layer / Aux Layer*: the map is sampled bilinearly about the layer center at `center + (p - center) / wave_area_scale` and the Wave Channel is extracted; transparent samples unmix to straight RGB with alpha weighting (alpha channel returns raw alpha).
2. **Focusing** (pass `ca_light_pass`). Height samples come from the wave pass: the center is smoothed by a 5-tap cross (0.5 center + 0.125 at ±radius `0.5 + 9*wave_smoothing/100` px) when the radius exceeds 0.75 px. Symmetric differences at half-step `d = 1 + 3*sampling_density/100` px give normalized slope and curvature:
   `gx = (hr - hl)/(2d) * H`, `gy = (hd - hu)/(2d) * H`, `lap = (hl + hr + hu + hd - 4*hc)/d² * H²`,
   with `H = height`. Frequency scale is `f = (1 + 0.9*fractal_frequency)/wave_area_scale` for Fractals and `f = 1/wave_area_scale` for image sources; `L = 0.0045 * wave_height * projection_distance / max(f², 0.001)`.
   Lens focus is `F = clamp(1 / max(1 - L*lap, 0.22), 0.25, 5.5)` (inverse area magnification), normalized slope `G = clamp(hypot(gx, gy) / max(3f, 0.001), 0, 1.5)`, and caustic intensity is
   `I = clamp((0.14 + 0.44*F + 0.16*G) * (0.72 + 0.56*wispiness/100), 0, 4)`.
3. **Softness & tone** (final shader). For `softness > 0.5%`, radius `r = 0.14 * softness` px; intensity is a 9-tap cross/Gaussian-style blur: center 0.25, four axial samples 0.15 each, four diagonal samples 0.0375 each (weights sum to 1). Then `I' = clamp((I - 0.5) * contrast/100 + 0.5 + brightness/100, 0, 4)`.
4. **Tint and caustic layer.** Base tint `T` is Color control, source straight RGB (Filtered Layer) or `aux_layer` straight RGB (Aux Layer, when available). Caustic straight layer `C = clamp(T * I', 0, 1)`.
5. **Compositing.** Straight source RGB is unpremultiplied. The selected apply mode blends base `S` (source) with layer `C` per channel: Normal → C; Add → S+C; Screen → 1-(1-S)(1-C); Multiply → S*C; Overlay → S<0.5 ? 2SC : 1-2(1-S)(1-C); Darken → min; Lighten → max; Soft Light → Pegtop formula; Hard Light → C<0.5 ? 2SC : 1-2(1-S)(1-C); Difference → |S-C|. None uses `C` as blend layer with base = Color-control RGB in Screen mode. Final `out = mix(composite, S, mix_with_original/100)`, clamped.
6. **Alpha.** `a_out` is 1 (Opaque), `clamp(I', 0, 1)` (Unmult Image), source alpha (Filtered Layer) or `aux_layer` alpha/fallback source alpha (Aux Layer). RGB is multiplied by `a_out` (premultiplied output).

## Alpha, colour and diagnostics

Source RGB is unpremultiplied when alpha > 1e-6, clamped 0..1 and re-premultiplied. View Wave Source outputs the raw height map as RGB × source alpha with source alpha; View Color Source outputs `T * clamp(I',0,1)` × source alpha with source alpha. Both views ignore compositing, alpha source and Mix with Original so the generator can be inspected.

## Caps, approximations and fuel

- **Bounded octaves**: fractal detail is rounded and clamped 1..8; domain-warp and wisp fields use 2 octaves each. Worst case per wave pixel is 14 octave-noise evaluations (8 base + 2 wisp + 2×2 warp); the default detail 4 uses 10. Image wave sources skip all fractal noise.
- **Three passes**: `ca_wave_pass` (height), `ca_light_pass` (1 wave read, or 5 with smoothing; 4 derivative reads; center blur adds 4 reads when smoothing > ~2.8%), final shader (1 light read, or 9 when softness > 0.5%). No neighborhood texture taps beyond these bounded stencils.
- **Early-outs**: Final Output with `mix_with_original >= 99.999` skips fractal wave generation in `ca_wave_pass` (height fixed at 0.5, cheap lens pass) and returns the source directly in the final shader. Softness <= 0.5% takes the single-tap path; smoothing radius <= 0.75 px skips the blur reads.
- **Approximations**: the vendor's wave generator, lens model, exact defaults and apply-mode formulas are unpublished. This implementation uses a closed-form focusing estimate from normalized curvature (not ray-traced refraction), a 5-point finite-difference stencil instead of sampling density in rays, a 9-tap blur for Softness, and image-source zoom about the layer center rather than a true projection camera. None is defined here as Screen over a solid Color background because the docs only say "composites the filter over a color background".
- **Aux Layer** has no timeline layer picker; supply `--effect-input aux_layer=<image>`. Missing input falls back to Fractals for waves and Color control for color. "Unmult Image" here means the clamped caustic intensity is used as a premultiplied alpha matte.
- Fuel is dominated by fractal octaves × pixels. Default 1080p work is comfortably below the host's 2e9 cap at default detail; raising Fractal Detail to 8, Wispiness, Sampling Density and high resolutions increases fuel linearly with pixels. Prefer Filtered/Aux wave maps or lower detail for heavy timelines. There is no manifest fuel override.

## Parameters

| Name | Type | Default | Range / options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| view | enum | Final Output | Final Output, Wave Source, Color Source | Effect Controls | Final output or diagnostic Wave/Color source views. |
| compositing | enum | Screen | Normal, Add, Screen, Multiply, Overlay, Darken, Lighten, Soft Light, Hard Light, Difference, None | Effect Controls | Apply mode; None screens caustics over a solid Color background. |
| wave_source | enum | Fractals | Fractals, Filtered Layer, Aux Layer | Effect Controls | Height map source. |
| color_source | enum | Color Control | Color Control, Filtered Layer, Aux Layer | Effect Controls | Caustic tint source. |
| alpha_source | enum | Opaque | Unmult Image, Opaque, Filtered Layer, Aux Layer | Effect Controls | Output alpha channel source. |
| wave_channel | enum | Luminance | Luminance, Brightness, Alpha, Red, Green, Blue | Effect Controls | Channel read from Filtered/Aux wave maps. |
| wave_smoothing | float | 20 | 0..100 % | Effect Controls | 5-tap center smoothing radius 0.5..9.5 px. |
| wave_height | float | 1.5 | 0..10 x | Effect Controls | Wave steepness / focusing strength. |
| wave_area_scale | float | 1 | 0.1..5 x | Effect Controls | Caustic feature/area scale. |
| projection_distance | float | 1.2 | 0.1..5 x | Effect Controls | Projection screen distance; scales focusing. |
| color | color | #a8dcff | colour | Effect Controls | Caustic light color / None background. |
| brightness | float | 0 | -100..100 % | Effect Controls | Additive caustic intensity offset. |
| contrast | float | 120 | 0..400 % | Effect Controls | Contrast around 0.5. |
| wispiness | float | 50 | 0..100 % | Effect Controls | Wispy ridged detail and ridge contrast. |
| softness | float | 12 | 0..100 % | Effect Controls | 9-tap cross blur radius 0.14 × value px. |
| sampling_density | float | 50 | 0..100 % | Effect Controls | Derivative half-step 1..4 px. |
| fractal_frequency | float | 2 | 0.1..10 x | Fractal Wave Generation | Base fractal frequency. |
| fractal_detail | float | 4 | 1..8 octaves | Fractal Wave Generation | Octave count (rounded). |
| x_position | float | 0.5 | 0..1 | Fractal Wave Generation | Horizontal pattern center. |
| y_position | float | 0.5 | 0..1 | Fractal Wave Generation | Vertical pattern center. |
| mutation_rate | float | 1 | 0..20 cycles/s | Fractal Wave Generation | Evolution speed from timeline time. |
| random_seed | int | 0 | 0..10000 | Fractal Wave Generation | Deterministic fractal seed. |
| mix_with_original | float | 0 | 0..100 % | Blend | 0 = effect, 100 = original. |

### Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| aux_layer | image | no | Optional Aux Layer image used for Aux Layer wave/color/alpha sources; deterministic fallbacks when absent. |

## Presets

| Preset | Description |
| --- | --- |
| pool_floor | Default sunlit pool-floor caustics: Screen, cyan-white fractal waves, moderate focusing and softness. |
| fine_ripples | Fine shallow-water ripple network, Add mode, smaller waves and crisp edges. |
| deep_pool | Large, soft deep-water caustics with a cooler blue tint and slower mutation. |
| plasma_add | Energetic magenta additive plasma field from high-wispiness waves. |
| pure_caustics_map | Normal-mode white caustic light map on black for mattes/light sources. |
| aux_wave_refraction | Aux Layer wave map driving blue caustics over the source. |
| wave_source_preview | Diagnostic Wave Source view of the height field. |
| color_source_preview | Diagnostic Color Source view with caustics tinted by the filtered layer. |

## Build

```pwsh
& 'D:/fx/ninocut-sdk-v1.8.0/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/bcc_caustics' --check --json
& 'D:/fx/ninocut-sdk-v1.8.0/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/bcc_caustics' --out 'D:/fx/ninocut-fx-test/wave20/bcc_caustics/plugin.wasm' --no-package --json
```

## Sources (public documentation)

- https://borisfx.com/documentation/continuum/bcc-caustics/
- https://borisfx.com/documentation/continuum/bcc-effects-list/
- https://borisfx.com/documentation/continuum/bcc-common-controls/

License: MIT. BCC and Continuum are trademarks of Boris FX; this is an independent clean-room implementation.
