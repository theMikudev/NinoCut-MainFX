# TextureNeurons

NinoCut MainFX clean-room effect `com.themikudev.mainfx.sapphire_textureneurons` (catalog `fx-sapphire_textureneurons`, vendor Boris FX Sapphire 2027, category Procedural Textures, plug-in id `S_TextureNeurons`). Built only from the public Boris FX documentation summary, documented inputs and documented control table. No Sapphire source code was copied; every internal formula is a clean-room definition documented below.

## Behaviour

Creates an abstract texture resembling moving nerve-cell tendrils. A bounded 3x3 hashed grid locates neuron centres; each centre emits Arms radial tendrils with programmable edge Softness and Thickness, enlarged at the centre and scaled away from it by Outer Bright. Phase Start/Speed rotate arms, Twist rotates by radius, Morph Speed moves the noise field along Morph, and bounded Wiggle fBm noise (Wiggle Amp/Freq/Octaves) makes tendrils undulate. A sharp line field plus an analytic per-channel glow halo (Glow Brightness/Color/Width and Red/Grn/Blue widths) is coloured, combined with the Background, opacity-processed and masked; same-size premultiplied RGBA8 output.

## Algorithm (clean-room)

- **Coordinates**: frame-centred units (1 = smaller frame dimension), shifted by Shift, multiplied by Frequency * Frequency Rel X in X and Frequency in Y. The resulting grid has one neuron centre per cell.
- **Neuron centres**: a bounded 3x3 neighbour search over hashed cells finds the nearest jittered centre (±0.4 cell). The cell's third hash seeds arm orientation (`+ hash * 2π`). Exactly 3 `hash2` calls per neighbour (27 max) and no image sampling.
- **Tendrils**: from the nearest centre, radius `r` and angle `θ = atan2(dy, dx)`. The arm phase is `θ + Twist * r * 1.2 + Wiggle + (PhaseStart + PhaseSpeed*time) * 2π + orientationHash`; the angular lobe is `cos(arms * phase)`. An arm exists where the lobe exceeds `cos(w)`, `w = clamp(0.26 * Thickness * (0.25 + Softness), 0.02, 2.95)`, shaped with smoothstep for antialiased edges. Larger Softness widens the transition; larger Thickness widens and strengthens the line; Thickness 0 or Arms 0 removes the arms. Smooth analytically blends the sharp lobe with a wider lobe `w * (1 + 0.9*Smooth)`. A compact Gaussian core `exp(-9 r²)` brightens the centre star.
- **Outer Bright**: a radial region weight `mix(OuterBright, 1, exp(-1.4 r²))` is 1 at the centre and approaches OuterBright far away, so lowering OuterBright leaves only star shapes near centres.
- **Wiggle fBm**: when Wiggle Amp > 0, a bounded 1..10-octave 3D `noise3` fBm (amplitude 0.5 per octave) is evaluated at grid coordinates shifted by `Morph * MorphSpeed * time`, scaled by Wiggle Freq Rel, with its third axis advancing with `MorphSpeed * time`. The zero-centred result perturbs the angular phase by `±WiggleAmp` radians. Amp 0 skips the loop (early-out).
- **Glow**: analytic halo with the same angular alignment, broader width `w_g = clamp(0.30 * max(Thickness, 0.15) * (0.35 + 1.25*Softness) * GlowWidth, 0.02, 2.95)`, per-channel multiplier `0.08 + 1.7 * GlowWidthChannel`, and radial falloff `exp(-0.55 r)` times the Outer Bright region. Glow brightness/colour add `0.65 * GlowBrightness * GlowColor * halo` to the body colour; GlowBrightness 0, Arms 0 or Thickness 0 disables the halo.
- **Colour**: final straight texture RGB = `clamp(line * Brightness * Color + glow, 0, 1)`, then Background combine, opacity and mask.

## Inputs, output and compositing

- **background** (optional, role `background`): when supplied it replaces the implicit source as the Background layer; ignored in Texture Only mode. Missing input or missing clip falls back to the source layer.
- **mask** (optional, role `matte`): active only when `use_mask` is on and the input exists. `mask_use` Luma uses Rec.709 luminance of straight RGB, Alpha uses mask alpha. `blur_mask` applies the fixed 5-tap separable Gaussian (sigma in pixels, clamped 0..100; < 0.0001 selects the bypass copy). `invert_mask` flips the matte. White areas use the texture result, black areas keep the source.
- **Combine**: `Texture Only` ignores the Background; `Mult`, `Add`, `Screen`, `Difference` and `Overlay` (background as base) blend straight channels after scaling the background by `bg_brightness`.
- **Opacity**: `input_opacity` = All Opaque / Normal / As Premult controls how the background/source is interpreted; `output_opacity` = All Opaque forces alpha 1, Copy From Input copies source alpha (All Opaque input mode also forces opaque output).
- **Output**: `rgba8`, dimensions `same`, premultiplied RGB (straight RGB multiplied by output alpha).

## Parameters

| Name | Type | Default | Bounds | Group |
| --- | --- | --- | --- | --- |
| `frequency` | float | 3 | 0.01..100 | Pattern |
| `frequency_rel_x` | float | 1 | 0.01..100 | Pattern |
| `arms` | int | 9 | 0..50 | Pattern |
| `softness` | float | 0.5 | 0.01..8 | Tendrils |
| `thickness` | float | 1.1 | 0..8 | Tendrils |
| `outer_bright` | float | 0.4 | 0.01..1 | Tendrils |
| `seed` | float | 1 | 0..10000 | Pattern |
| `shift` | vec2 | [0,0] | — | Transform |
| `phase_start` | float | 0 | -100..100 | Motion |
| `phase_speed` | float | 0.05 | -64..64 | Motion |
| `morph_speed` | float | 0.05 | -64..64 | Motion |
| `morph` | vec2 | [1,0] | — | Motion |
| `twist` | float | 0 | -100..100 | Tendrils |
| `wiggle_amp` | float | 0.1 | 0..8 | Tendrils |
| `wiggle_freq_rel` | float | 2 | 0..64 | Tendrils |
| `wiggle_octaves` | int | 4 | 1..10 | Tendrils |
| `smooth` | float | 0 | 0..8 | Tendrils |
| `brightness` | float | 1 | 0..8 | Colour |
| `color` | color | [1,1,1] | — | Colour |
| `glow_brightness` | float | 2 | 0..8 | Glow |
| `glow_color` | color | [1,0.8,0.8] | — | Glow |
| `glow_width` | float | 1 | 0..8 | Glow |
| `glow_width_red` | float | 0.4 | 0..4 | Glow |
| `glow_width_grn` | float | 0.6 | 0..4 | Glow |
| `glow_width_blue` | float | 0.8 | 0..4 | Glow |
| `bg_brightness` | float | 1 | 0..8 | Composite |
| `combine` | enum | "Texture Only" | — | Composite |
| `input_opacity` | enum | "Normal" | — | Alpha |
| `output_opacity` | enum | "Copy From Input" | — | Alpha |
| `use_mask` | bool | false | — | Mask |
| `mask_use` | enum | "Luma" | — | Mask |
| `blur_mask` | float | 0.05 | 0..100 | Mask |
| `invert_mask` | bool | false | — | Mask |

Defaults: `frequency` 3, `frequency_rel_x` 1, `arms` 9, `softness` 0.5, `thickness` 1.1, `outer_bright` 0.4, `seed` 1, `shift` [0, 0], `phase_start` 0, `phase_speed` 0.05, `morph_speed` 0.05, `morph` [1, 0], `twist` 0, `wiggle_amp` 0.1, `wiggle_freq_rel` 2, `wiggle_octaves` 4, `smooth` 0, `brightness` 1, `color` [1, 1, 1], `glow_brightness` 2, `glow_color` [1, 0.8, 0.8], `glow_width` 1, `glow_width_red` 0.4, `glow_width_grn` 0.6, `glow_width_blue` 0.8, `bg_brightness` 1, `combine` Texture Only, `input_opacity` Normal, `output_opacity` Copy From Input, `use_mask` off, `mask_use` Luma, `blur_mask` 0.05, `invert_mask` off.

## Presets

| Preset | Description |
| --- | --- |
| `classic_neurons` | Documented Sapphire defaults: 9-arm tendrils at Frequency 3, Softness 0.5, Thickness 1.1, pink-white glow (2, rgb 1/0.8/0.8), white on black. |
| `crimson_synapse` | Denser 13-arm red neuron network with stronger, wider glow and a warm white body colour. |
| `blue_web` | Sparse seven-arm blue web with wider soft tendrils, lively high-octave wiggle and a twist. |
| `golden_dendrites` | Large golden neuron stars with 21 thin arms, minimal outer glow and an opposite twist. |
| `soft_mist_web` | Broad, smoothed teal tendrils with a wide pale-cyan halo for a defocused, misty look. |
| `rapid_fire_network` | Faster-firing magenta network with stronger phase and morph speeds and diagonal noise undulation. |

## Approximations, bounds and fuel

- Sapphire's exact centre distribution, line kernel, twist mapping, noise lattice and glow convolution are not publicly documented; this port is a clean-room bounded procedural approximation using all documented controls.
- Clean-room bounds: Frequency 0.01..100, Frequency Rel X 0.01..100, Arms 0..50, Softness 0.01..8, Thickness 0..8, Outer Bright 0.01..1, Seed 0..10000, Shift ±100, Phase Start ±100, Phase Speed/Morph Speed ±64, Morph ±64, Twist ±100, Wiggle Amp 0..8, Wiggle Freq Rel 0..64, Wiggle Octaves 1..10, Smooth 0..8, Brightness/Glow Brightness 0..8, Glow Width 0..8, Glow channel widths 0..4, Bg Brightness 0..8, Blur Mask 0..100.
- **No sampling loops**: line smoothing and glow are analytic angular profiles rather than image blur taps. Loops are capped: 3x3 centres (9), wiggle fBm (1..10 octaves), optional mask blur (three fixed 5-tap separable passes). Fuel is deterministic and constant per pixel for a given Wiggle Octaves.

Per-pixel work: 9 hashed neighbours (3 hash2 each), Wiggle Octaves noise3 calls only when Wiggle Amp > 0 (0 at default? default Amp 0.1 so 4 calls), closed-form lobes/glow/compositing. Deterministic fuel well below 1024 units/pixel; worst case at 10 wiggle octaves still bounded.

## Usage

```powershell
ninocut render start project.json --output out.mp4 --effect-plugin com.themikudev.mainfx.sapphire_textureneurons --effect-preset classic_neurons --json
```

Pass typed overrides with `--effect-params '{"phase_start":{"keyframes":[{"frame":0,"value":0},{"frame":60,"value":1.5}],"interpolation":"linear"},"arms":13,"glow_color":[1,0.4,0.6]}'`, an optional background with `--effect-input background=bg.png`, and an optional matte with `--effect-input mask=matte.png` together with `"use_mask":true`.

## Compatibility notes

- Clean-room port; numerical output will not be bit-identical to Boris FX Sapphire.
- No `version` field is declared in the manifest; package versioning is supplied by the release tag/packager.
- Manifest schema `ninocut.plugin/v3`, single effect, skills `SKILL.md`, 6 named presets applying parameter subsets over defaults.
