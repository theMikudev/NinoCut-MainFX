# TextureMoire

NinoCut MainFX clean-room effect `com.themikudev.mainfx.sapphire_texturemoire` (catalog `fx-sapphire_texturemoire`, vendor Boris FX Sapphire 2027, category Procedural Textures, plug-in id `S_TextureMoire`). Built only from the public Boris FX documentation summary, documented inputs and documented control table. No Sapphire source code was copied; every internal formula is a clean-room definition documented below.

## Behaviour

Generates rainbow or monochrome ring moire patterns from two independent radial ring systems (A and B). Each ring system has its own centre, relative frequency, horizontal width, rotation, brightness and colour; per-channel relative frequencies and phase offsets produce chromatic fringes. Phase Start/Speed, Moire Phase/Speed and Double Space Rings animate and reshape the interference. A/B coloured ring signals feed a clean-room Brightness1 ramp (Color0 -> Color1), saturation, combine and mask; same-size premultiplied RGBA8 output.

## Algorithm (clean-room)

- **Coordinates**: pixel centre is mapped to frame-centred units where 1 = smaller frame dimension (`u = (x - (w-1)/2)/minDim`, `v = (y - (h-1)/2)/minDim`). A Center and B Center are absolute offsets in these units (default centres sit near the middle, slightly left/right of centre).
- **Ring systems A and B**: for each system, the offset from its centre is divided horizontally by Rel Width (values > 1 widen rings), rotated by Rotate degrees, and measured as Euclidean distance `d = hypot(...)`. Rotation is invisible when Rel Width = 1 because the rings are circular.
- **Per-channel wave**: phase in ring cycles is `d * Frequency * RelFreqPattern * RelFreqChannel + PhaseStart + PhaseSpeed*time ± (MoirePhase + MoireSpeed*time) + PhaseChannel`, with `+` for A and `-` for B. The waveform is `sin(2π·phase)`. With Double Space Rings off the absolute value is used (two visible rings per cycle); with it on only the positive half-wave is kept (`max(sin, 0)`), doubling the ring spacing. All channel phases and frequencies are independent, producing chromatic moire fringes.
- **Colour combination**: each channel signal is `wave * Brightness * Color` for A and B, summed and scaled by 2 into an RGB ring signal `s` (so a single default grey ring peaks at 1.0). The raw peak channel `rawMax = max(s_r, s_g, s_b)` gives `t = clamp(rawMax, 0, 1)`, which drives a two-stop ramp from `Color0 + Offset0` to `Color1 * Brightness1`; the normalised channel ratios `s / rawMax` (unit-hue chroma) tint that ramp, so A Color and B Color colour the rings while Color0/Color1 set the tonal palette. With the default grey A/B colours the chroma is neutral 1 and the result is the plain `Color0 -> Color1` ramp (saturated to white where A and B overlap).
- **Tone**: Colour0/Colour1 are clamped after Offset0/Brightness1; Saturation (0..10) scales chroma around Rec.709 luma. The final texture RGB is clamped 0..1.

## Inputs, output and compositing

- **background** (optional, role `background`): when supplied it replaces the implicit source as the Background layer; ignored in Texture Only mode. Missing input or missing clip falls back to the source layer.
- **mask** (optional, role `matte`): active only when `use_mask` is on and the input exists. `mask_use` Luma uses Rec.709 luminance of straight RGB, Alpha uses mask alpha. `blur_mask` applies the fixed 5-tap separable Gaussian (sigma in pixels, clamped 0..100; < 0.0001 selects the bypass copy). `invert_mask` flips the matte. White areas use the texture result, black areas keep the source.
- **Combine**: `Texture Only` ignores the Background; `Mult`, `Add`, `Screen`, `Difference` and `Overlay` (background as base) blend straight channels after scaling the background by `bg_brightness`.
- **Opacity**: `input_opacity` = All Opaque / Normal / As Premult controls how the background/source is interpreted; `output_opacity` = All Opaque forces alpha 1, Copy From Input copies source alpha (All Opaque input mode also forces opaque output).
- **Output**: `rgba8`, dimensions `same`, premultiplied RGB (straight RGB multiplied by output alpha).

## Parameters

| Name | Type | Default | Bounds | Group |
| --- | --- | --- | --- | --- |
| `a_center` | vec2 | [-0.0833,-0.0926] | — | Rings |
| `b_center` | vec2 | [0.0833,0.0926] | — | Rings |
| `frequency` | float | 20 | 0.5..200 | Rings |
| `rel_freq_red` | float | 1 | 0.1..16 | Rings |
| `rel_freq_green` | float | 1 | 0.1..16 | Rings |
| `rel_freq_blue` | float | 1 | 0.1..16 | Rings |
| `double_space_rings` | bool | false | — | Rings |
| `phase_start` | float | 0 | -100..100 | Motion |
| `phase_speed` | float | 1 | -64..64 | Motion |
| `phase_red` | float | 0.2 | -100..100 | Motion |
| `phase_green` | float | 0.1 | -100..100 | Motion |
| `phase_blue` | float | 0 | -100..100 | Motion |
| `moire_phase` | float | 0 | -100..100 | Motion |
| `moire_speed` | float | 1 | -64..64 | Motion |
| `a_brightness` | float | 1 | 0..8 | A Rings |
| `a_color` | color | [0.5,0.5,0.5] | — | A Rings |
| `a_rel_freq` | float | 1 | 0.1..16 | A Rings |
| `a_rel_width` | float | 1 | 0.2..16 | A Rings |
| `a_rotate` | float | 0 | -3600..3600 | A Rings |
| `b_brightness` | float | 1 | 0..8 | B Rings |
| `b_color` | color | [0.5,0.5,0.5] | — | B Rings |
| `b_rel_freq` | float | 1 | 0.1..16 | B Rings |
| `b_rel_width` | float | 1 | 0.2..16 | B Rings |
| `b_rotate` | float | 0 | -3600..3600 | B Rings |
| `brightness1` | float | 1 | 0..8 | Colour Ramp |
| `color1` | color | [1,1,1] | — | Colour Ramp |
| `color0` | color | [0,0,0] | — | Colour Ramp |
| `offset0` | float | 0 | -4..4 | Colour Ramp |
| `saturation` | float | 1 | 0..10 | Tone |
| `bg_brightness` | float | 1 | 0..8 | Composite |
| `combine` | enum | "Texture Only" | — | Composite |
| `input_opacity` | enum | "Normal" | — | Alpha |
| `output_opacity` | enum | "Copy From Input" | — | Alpha |
| `use_mask` | bool | false | — | Mask |
| `mask_use` | enum | "Luma" | — | Mask |
| `blur_mask` | float | 0.05 | 0..100 | Mask |
| `invert_mask` | bool | false | — | Mask |

Defaults: `a_center` [-0.0833, -0.0926], `b_center` [0.0833, 0.0926], `frequency` 20, `rel_freq_red` 1, `rel_freq_green` 1, `rel_freq_blue` 1, `double_space_rings` off, `phase_start` 0, `phase_speed` 1, `phase_red` 0.2, `phase_green` 0.1, `phase_blue` 0, `moire_phase` 0, `moire_speed` 1, `a_brightness` 1, `a_color` [0.5, 0.5, 0.5], `a_rel_freq` 1, `a_rel_width` 1, `a_rotate` 0, `b_brightness` 1, `b_color` [0.5, 0.5, 0.5], `b_rel_freq` 1, `b_rel_width` 1, `b_rotate` 0, `brightness1` 1, `color1` [1, 1, 1], `color0` [0, 0, 0], `offset0` 0, `saturation` 1, `bg_brightness` 1, `combine` Texture Only, `input_opacity` Normal, `output_opacity` Copy From Input, `use_mask` off, `mask_use` Luma, `blur_mask` 0.05, `invert_mask` off.

## Presets

| Preset | Description |
| --- | --- |
| `classic_moire` | Documented Sapphire defaults: two grey ring systems at Frequency 20, centres at [-0.0833, -0.0926] and [0.0833, 0.0926], phase and moire speeds 1, white on black. |
| `neon_opposed` | Widely separated hot-pink and cyan ring systems with opposing drifts and saturated cool blacks. |
| `double_spaced_copper` | Double-spaced copper rings with slightly detuned A/B frequencies and elliptical, rotated patterns. |
| `triple_chromatic` | Chromatic moire with detuned per-channel frequencies and phase offsets for red, green and blue fringes. |
| `single_ring_pulse` | Only the elliptical, 35-degree rotated A rings remain, expanding outward in icy blue on deep navy. |
| `screen_cyan_violet` | Fine cyan and violet rings screened over the source or background as an opaque overlay. |

## Approximations, bounds and fuel

- Sapphire's exact internal ring phase layout, chroma weighting and five-stop-style tone chain are not publicly specified; this is a clean-room closed-form reinterpretation using the documented controls. TextureMoire documents only Color0/Color1/Offset0/Brightness1/Saturation (no mid stops, Pre Tone, Offset Darks or Hue Shift), which this plugin follows.
- All numeric controls are clamped to clean-room bounds documented in the manifest (for example Frequency 0.5..200, Relative Frequencies 0.1..16, Relative Width 0.2..16, phases/speeds ±100/±64, Brightness 0..8, Offset0 ±4, Saturation 0..10). Values outside those bounds are clamped rather than unbounded.
- No sampling loops or multipass blur are used for the rings: every pixel evaluates both ring systems and both channels analytically. Only the optional mask blur runs three fixed 5-tap separable passes (25 weighted reads worst case, 1 read when blur ≈ 0). Peak cost is constant per pixel, independent of Frequency or animation time.
- The optional on-screen Light Dir-style widgets and Mocha tracking controls from the host application are not part of the NinoCut port; the NinoCut mask input replaces the matte via Use Mask Input.

Per-pixel work: two ring systems × three channels with ~10 sine/cosine/hypot calls, plus a short fixed compositing tail; mask blur adds at most 3 passes × 5 taps each side when enabled and blurred. No unbounded loops, no octave loops, constant fuel independent of time or resolution.

## Usage

```powershell
ninocut render start project.json --output out.mp4 --effect-plugin com.themikudev.mainfx.sapphire_texturemoire --effect-preset classic_moire --json
```

Pass typed overrides with `--effect-params '{"frequency":{"keyframes":[{"frame":0,"value":18},{"frame":60,"value":28}],"interpolation":"ease"},"double_space_rings":true}'`, an optional background with `--effect-input background=bg.png`, and an optional matte with `--effect-input mask=matte.png` together with `"use_mask":true`.

## Compatibility notes

- Clean-room port; numerical output will not be bit-identical to Boris FX Sapphire.
- No `version` field is declared in the manifest; package versioning is supplied by the release tag/packager.
- Manifest schema `ninocut.plugin/v3`, single effect, skills `SKILL.md`, presets are named parameter subsets over the manifest defaults.
