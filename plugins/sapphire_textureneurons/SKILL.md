---
name: mainfx-sapphire_textureneurons
description: mainfx-sapphire_textureneurons usage notes for the NinoCut MainFX suite.
---

# TextureNeurons

Use `com.themikudev.mainfx.sapphire_textureneurons` (catalog `fx-sapphire_textureneurons`) for a clean-room remake of Boris FX Sapphire 2027 TextureNeurons (Procedural Textures, S_TextureNeurons): animated nerve-cell tendrils with a soft coloured glow.

## Controls

- Defaults: `frequency` 3, `frequency_rel_x` 1, `arms` 9, `softness` 0.5, `thickness` 1.1, `outer_bright` 0.4, `seed` 1, `shift` [0, 0], `phase_start` 0, `phase_speed` 0.05, `morph_speed` 0.05, `morph` [1, 0], `twist` 0, `wiggle_amp` 0.1, `wiggle_freq_rel` 2, `wiggle_octaves` 4, `smooth` 0, `brightness` 1, `color` [1, 1, 1], `glow_brightness` 2, `glow_color` [1, 0.8, 0.8], `glow_width` 1, `glow_width_red` 0.4, `glow_width_grn` 0.6, `glow_width_blue` 0.8, `bg_brightness` 1, `combine` Texture Only, `input_opacity` Normal, `output_opacity` Copy From Input, `use_mask` off, `mask_use` Luma, `blur_mask` 0.05, `invert_mask` off.
- 33 typed parameters across groups `Pattern`, `Tendrils`, `Transform`, `Motion`, `Colour`, `Glow`, `Composite`, `Alpha`, `Mask`.
- Optional inputs: `background` (image), `mask` (matte); output `rgba8`, same dimensions, premultiplied.
- Presets: `classic_neurons`, `crimson_synapse`, `blue_web`, `golden_dendrites`, `soft_mist_web`, `rapid_fire_network`.

## Quick recipes

- Density/scale: `frequency` (default 3) and `frequency_rel_x` (anisotropic stretch); `seed` changes centre layout and arm orientations.
- Star shapes vs web: lower `outer_bright` to confine bright tendrils near centres; raise it toward 1 for longer connecting lines.
- Tendril look: `arms`, `softness`, `thickness`; `smooth` defocuses via an analytic soft lobe; `twist` curls the arms with radius.
- Motion: `phase_start + phase_speed*time` rotates arms (revolutions); `morph_speed` moves the wiggle noise along `morph`; `wiggle_amp`/frequency/octaves shape line undulation.
- Glow: `glow_brightness`, `glow_color`, `glow_width`, and per-channel `glow_width_red`/`glow_width_grn`/`glow_width_blue` create coloured halos. Body colour via `color` and `brightness`.
- Compositing: `combine` + `bg_brightness`; mask via `use_mask` + mask input, `mask_use`, `blur_mask`, `invert_mask`.

## Clean-room algorithm

- **Coordinates**: frame-centred units (1 = smaller frame dimension), shifted by Shift, multiplied by Frequency * Frequency Rel X in X and Frequency in Y. The resulting grid has one neuron centre per cell.
- **Neuron centres**: a bounded 3x3 neighbour search over hashed cells finds the nearest jittered centre (±0.4 cell). The cell's third hash seeds arm orientation (`+ hash * 2π`). Exactly 3 `hash2` calls per neighbour (27 max) and no image sampling.
- **Tendrils**: from the nearest centre, radius `r` and angle `θ = atan2(dy, dx)`. The arm phase is `θ + Twist * r * 1.2 + Wiggle + (PhaseStart + PhaseSpeed*time) * 2π + orientationHash`; the angular lobe is `cos(arms * phase)`. An arm exists where the lobe exceeds `cos(w)`, `w = clamp(0.26 * Thickness * (0.25 + Softness), 0.02, 2.95)`, shaped with smoothstep for antialiased edges. Larger Softness widens the transition; larger Thickness widens and strengthens the line; Thickness 0 or Arms 0 removes the arms. Smooth analytically blends the sharp lobe with a wider lobe `w * (1 + 0.9*Smooth)`. A compact Gaussian core `exp(-9 r²)` brightens the centre star.
- **Outer Bright**: a radial region weight `mix(OuterBright, 1, exp(-1.4 r²))` is 1 at the centre and approaches OuterBright far away, so lowering OuterBright leaves only star shapes near centres.
- **Wiggle fBm**: when Wiggle Amp > 0, a bounded 1..10-octave 3D `noise3` fBm (amplitude 0.5 per octave) is evaluated at grid coordinates shifted by `Morph * MorphSpeed * time`, scaled by Wiggle Freq Rel, with its third axis advancing with `MorphSpeed * time`. The zero-centred result perturbs the angular phase by `±WiggleAmp` radians. Amp 0 skips the loop (early-out).
- **Glow**: analytic halo with the same angular alignment, broader width `w_g = clamp(0.30 * max(Thickness, 0.15) * (0.35 + 1.25*Softness) * GlowWidth, 0.02, 2.95)`, per-channel multiplier `0.08 + 1.7 * GlowWidthChannel`, and radial falloff `exp(-0.55 r)` times the Outer Bright region. Glow brightness/colour add `0.65 * GlowBrightness * GlowColor * halo` to the body colour; GlowBrightness 0, Arms 0 or Thickness 0 disables the halo.
- **Colour**: final straight texture RGB = `clamp(line * Brightness * Color + glow, 0, 1)`, then Background combine, opacity and mask.

## Limits and fuel

- Sapphire's exact centre distribution, line kernel, twist mapping, noise lattice and glow convolution are not publicly documented; this port is a clean-room bounded procedural approximation using all documented controls.
- Clean-room bounds: Frequency 0.01..100, Frequency Rel X 0.01..100, Arms 0..50, Softness 0.01..8, Thickness 0..8, Outer Bright 0.01..1, Seed 0..10000, Shift ±100, Phase Start ±100, Phase Speed/Morph Speed ±64, Morph ±64, Twist ±100, Wiggle Amp 0..8, Wiggle Freq Rel 0..64, Wiggle Octaves 1..10, Smooth 0..8, Brightness/Glow Brightness 0..8, Glow Width 0..8, Glow channel widths 0..4, Bg Brightness 0..8, Blur Mask 0..100.
- **No sampling loops**: line smoothing and glow are analytic angular profiles rather than image blur taps. Loops are capped: 3x3 centres (9), wiggle fBm (1..10 octaves), optional mask blur (three fixed 5-tap separable passes). Fuel is deterministic and constant per pixel for a given Wiggle Octaves.

Per-pixel work: 9 hashed neighbours (3 hash2 each), Wiggle Octaves noise3 calls only when Wiggle Amp > 0 (0 at default? default Amp 0.1 so 4 calls), closed-form lobes/glow/compositing. Deterministic fuel well below 1024 units/pixel; worst case at 10 wiggle octaves still bounded.

- Clean-room numerical output is not bit-identical to Sapphire; no on-screen widgets or Mocha tracking controls exist in NinoCut. Presets apply named overrides on top of manifest defaults.
