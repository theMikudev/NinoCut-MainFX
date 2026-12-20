# TextureNoiseEmboss

NinoCut MainFX clean-room effect `com.themikudev.mainfx.sapphire_texturenoiseemboss` (catalog `fx-sapphire_texturenoiseemboss`, vendor Boris FX Sapphire 2027, category Procedural Textures, plug-in id `S_TextureNoiseEmboss`). Built only from the public Boris FX documentation summary, documented inputs and documented control table. No Sapphire source code was copied; every internal formula is a clean-room definition documented below.

## Behaviour

Generates an embossed relief from a deterministic fractal noise height field (Frequency, Frequency Rel X, Octaves 1..10, Seed, Shift). Bumps Scale amplitudes the relief, Bumps Threshold creates flat lake areas and Bumps Smooth analytically tames fine octaves. Finite-difference normals are lit by a directional light (Light Dir) with diffuse Surface Color/Light Color shading and Blinn-style specular highlights (Hilight Brightness/Size). The result is brightness-scaled, combined with the Background, opacity-processed and masked; same-size premultiplied RGBA8 output.

## Algorithm (clean-room)

- **Coordinates**: frame-centred units (1 = smaller frame dimension), shifted by Shift, scaled by Frequency * Frequency Rel X horizontally and Frequency vertically.
- **Bounded height field**: Octaves (1..10) of deterministic `noise3` with frequency doubling and 0.5 amplitude decay (fractal 1/f). Bumps Smooth analytically attenuates octave k by `1 / (1 + 0.65 * BumpsSmooth * k^2)` (spectral low-pass, no blur taps). The height is evaluated at the pixel and at two neighbouring points offset by 0.75 pixels in noise space inside the same octave loop (three noise3 samples per octave, 30 worst case).
- **Bumps Scale / Threshold**: heights are averaged by the amplitude sum. Bumps Threshold is subtracted and clamped at 0 at all three sample points before the finite-difference slopes are taken, so regions under the threshold become flat "lakes" with zero relief. Bumps Scale and an octave-count normalisation `1/(1 + 0.45*(Octaves-1))` scale the slopes into tilt `(tx, ty) = -gain * (dh/du, dh/dv)`; the normal is `normalize(tx, ty, 1)`.
- **Lighting**: Light Dir X/Y defines the light vector; its Z is `sqrt(max(1 - X² - Y², 0.05))` and the vector is normalised. Diffuse shading is `clamp(0.30 + 0.70 * N·L / Lz, 0, 2.2)` (flat surface = 1.0, slopes darken toward shadow or lift toward light). Specular is Blinn-style `pow(max(N·H, 0), 4/HilightSize²) * HilightBrightness` with `H = normalize(L + (0,0,1))`. Final texture = `(SurfaceColor * LightColor * diffuse + LightColor * spec * 0.85) * Brightness`, clamped 0..1.
- **Show Light Dir** is accepted for host compatibility and has no pixel effect.

## Inputs, output and compositing

- **background** (optional, role `background`): when supplied it replaces the implicit source as the Background layer; ignored in Texture Only mode. Missing input or missing clip falls back to the source layer.
- **mask** (optional, role `matte`): active only when `use_mask` is on and the input exists. `mask_use` Luma uses Rec.709 luminance of straight RGB, Alpha uses mask alpha. `blur_mask` applies the fixed 5-tap separable Gaussian (sigma in pixels, clamped 0..100; < 0.0001 selects the bypass copy). `invert_mask` flips the matte. White areas use the texture result, black areas keep the source.
- **Combine**: `Texture Only` ignores the Background; `Mult`, `Add`, `Screen`, `Difference` and `Overlay` (background as base) blend straight channels after scaling the background by `bg_brightness`.
- **Opacity**: `input_opacity` = All Opaque / Normal / As Premult controls how the background/source is interpreted; `output_opacity` = All Opaque forces alpha 1, Copy From Input copies source alpha (All Opaque input mode also forces opaque output).
- **Output**: `rgba8`, dimensions `same`, premultiplied RGB (straight RGB multiplied by output alpha).

## Parameters

| Name | Type | Default | Bounds | Group |
| --- | --- | --- | --- | --- |
| `frequency` | float | 2 | 0.1..100 | Pattern |
| `frequency_rel_x` | float | 1.5 | 0.01..100 | Pattern |
| `octaves` | int | 5 | 1..10 | Pattern |
| `seed` | float | 0.23 | 0..10000 | Pattern |
| `bumps_scale` | float | 2.5 | -8..8 | Bumps |
| `bumps_threshold` | float | 0 | 0..4 | Bumps |
| `bumps_smooth` | float | 0 | 0..8 | Bumps |
| `shift` | vec2 | [0,0] | — | Transform |
| `light_dir` | vec2 | [0.389,0.33] | — | Lighting |
| `hilight_brightness` | float | 0.5 | 0..1 | Lighting |
| `hilight_size` | float | 0.5 | 0.1..8 | Lighting |
| `brightness` | float | 1 | 0..8 | Colour |
| `surface_color` | color | [0.75,0.75,0.75] | — | Colour |
| `light_color` | color | [1,1,1] | — | Colour |
| `show_light_dir` | bool | true | — | Lighting |
| `bg_brightness` | float | 1 | 0..8 | Composite |
| `combine` | enum | "Texture Only" | — | Composite |
| `input_opacity` | enum | "Normal" | — | Alpha |
| `output_opacity` | enum | "Copy From Input" | — | Alpha |
| `use_mask` | bool | false | — | Mask |
| `mask_use` | enum | "Luma" | — | Mask |
| `blur_mask` | float | 0.05 | 0..100 | Mask |
| `invert_mask` | bool | false | — | Mask |

Defaults: `frequency` 2, `frequency_rel_x` 1.5, `octaves` 5, `seed` 0.23, `bumps_scale` 2.5, `bumps_threshold` 0, `bumps_smooth` 0, `shift` [0, 0], `light_dir` [0.389, 0.33], `hilight_brightness` 0.5, `hilight_size` 0.5, `brightness` 1, `surface_color` [0.75, 0.75, 0.75], `light_color` [1, 1, 1], `show_light_dir` on, `bg_brightness` 1, `combine` Texture Only, `input_opacity` Normal, `output_opacity` Copy From Input, `use_mask` off, `mask_use` Luma, `blur_mask` 0.05, `invert_mask` off.

## Presets

| Preset | Description |
| --- | --- |
| `classic_emboss` | Documented Sapphire defaults: 5-octave noise bumps at Frequency 2 / Rel X 1.5, Bumps Scale 2.5, default upper-left light and neutral grey surface. |
| `rough_stone` | Deeply embossed rough stone with nine octaves, high bump scale, a lake threshold and warm raking light. |
| `liquid_chrome` | Smooth low-octave chrome-like relief with strong smoothing, cool metal colours and a tight bright specular. |
| `gold_leaf` | Fine hammered gold leaf with seven octaves, warm specular highlights and a slightly right-leaning light. |
| `embossed_paper` | Subtle, broad embossing of off-white paper with low bump scale, threshold lakes and a large soft highlight. |
| `screen_macro` | Cool blue-grey embossed macro texture screened over the source or background as an opaque overlay. |

## Approximations, bounds and fuel

- Sapphire's exact bump normalisation, light Z convention, diffuse/specular model and internal smoothing are not publicly documented; this is a clean-room closed-form emboss using the documented controls.
- Clean-room bounds: Frequency 0.1..100, Frequency Rel X 0.01..100, Octaves 1..10, Seed 0..10000, Bumps Scale ±8, Bumps Threshold 0..4, Bumps Smooth 0..8, Shift ±100, Light Dir ±8, Hilight Brightness 0..1, Hilight Size 0.1..8, Brightness 0..8, Bg Brightness 0..8, Blur Mask 0..100.
- No sampling loops are used for the emboss: the height loop is capped at 10 octaves and takes exactly three `noise3` samples per octave (max 30); no image blur passes. Optional mask blur adds three fixed 5-tap separable passes only when enabled. Cost is constant per pixel, independent of time (the texture is static) and resolution.

Per-pixel work: 3 noise3 calls × Octaves (3..30 calls), finite-difference normal, lighting, compositing; deterministic fuel well below 1024 units/pixel at default 5 octaves.

## Usage

```powershell
ninocut render start project.json --output out.mp4 --effect-plugin com.themikudev.mainfx.sapphire_texturenoiseemboss --effect-preset classic_emboss --json
```

Pass typed overrides with `--effect-params '{"octaves":{"keyframes":[{"frame":0,"value":3},{"frame":60,"value":8}],"interpolation":"ease"},"light_dir":[0.5,0.35]}'`, an optional background with `--effect-input background=bg.png`, and an optional matte with `--effect-input mask=matte.png` together with `"use_mask":true`.

## Compatibility notes

- Clean-room port; numerical output will not be bit-identical to Boris FX Sapphire.
- No `version` field is declared in the manifest; package versioning is supplied by the release tag/packager.
- Manifest schema `ninocut.plugin/v3`, single effect, skills `SKILL.md`, 6 named presets applying parameter subsets over defaults.
