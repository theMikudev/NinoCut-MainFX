---
name: mainfx-sapphire_texturemoire
description: mainfx-sapphire_texturemoire usage notes for the NinoCut MainFX suite.
---

# TextureMoire

Use `com.themikudev.mainfx.sapphire_texturemoire` (catalog `fx-sapphire_texturemoire`) for a clean-room remake of Boris FX Sapphire 2027 TextureMoire (Procedural Textures, S_TextureMoire): two animated radial ring systems interfering to form monochrome or chromatic moire patterns.

## Controls

- Defaults: `a_center` [-0.0833, -0.0926], `b_center` [0.0833, 0.0926], `frequency` 20, `rel_freq_red` 1, `rel_freq_green` 1, `rel_freq_blue` 1, `double_space_rings` off, `phase_start` 0, `phase_speed` 1, `phase_red` 0.2, `phase_green` 0.1, `phase_blue` 0, `moire_phase` 0, `moire_speed` 1, `a_brightness` 1, `a_color` [0.5, 0.5, 0.5], `a_rel_freq` 1, `a_rel_width` 1, `a_rotate` 0, `b_brightness` 1, `b_color` [0.5, 0.5, 0.5], `b_rel_freq` 1, `b_rel_width` 1, `b_rotate` 0, `brightness1` 1, `color1` [1, 1, 1], `color0` [0, 0, 0], `offset0` 0, `saturation` 1, `bg_brightness` 1, `combine` Texture Only, `input_opacity` Normal, `output_opacity` Copy From Input, `use_mask` off, `mask_use` Luma, `blur_mask` 0.05, `invert_mask` off.
- 37 typed parameters across groups: `Rings`, `Motion`, `A Rings`, `B Rings`, `Colour Ramp`, `Tone`, `Composite`, `Alpha`, `Mask`.
- Optional inputs: `background` (image), `mask` (matte); output `rgba8`, same dimensions, premultiplied.
- Presets: `classic_moire`, `neon_opposed`, `double_spaced_copper`, `triple_chromatic`, `single_ring_pulse`, `screen_cyan_violet`.

## Quick recipes

- Classic interference: defaults (Frequency 20, grey A/B colours, opposing centres, Phase Speed 1, Moire Speed 1).
- Coloured rings: set `a_color` and `b_color` (they tint their own rings); `color1`/`color0` set the bright/dark tonal palette.
- Double spacing: `double_space_rings` on keeps only positive half-waves; off uses `|sin|` for twice as many rings.
- Chromatic fringing: detune `rel_freq_red/green/blue` or offset `phase_red/green/blue`.
- Ellipses: change `a_rel_width` / `b_rel_width` away from 1, then set `a_rotate` / `b_rotate` (rotation has no effect at width 1).
- Motion: `phase_start + phase_speed*time` shifts both patterns outward/inward; `moire_phase + moire_speed*time` shifts A out and B in for evolving interference.
- Over source: pick a `combine` mode and optionally `bg_brightness`; Texture Only ignores the background. Mask via `use_mask` + `mask` input, `mask_use`, `blur_mask`, `invert_mask`.

## Clean-room algorithm

- **Coordinates**: pixel centre is mapped to frame-centred units where 1 = smaller frame dimension (`u = (x - (w-1)/2)/minDim`, `v = (y - (h-1)/2)/minDim`). A Center and B Center are absolute offsets in these units (default centres sit near the middle, slightly left/right of centre).
- **Ring systems A and B**: for each system, the offset from its centre is divided horizontally by Rel Width (values > 1 widen rings), rotated by Rotate degrees, and measured as Euclidean distance `d = hypot(...)`. Rotation is invisible when Rel Width = 1 because the rings are circular.
- **Per-channel wave**: phase in ring cycles is `d * Frequency * RelFreqPattern * RelFreqChannel + PhaseStart + PhaseSpeed*time ± (MoirePhase + MoireSpeed*time) + PhaseChannel`, with `+` for A and `-` for B. The waveform is `sin(2π·phase)`. With Double Space Rings off the absolute value is used (two visible rings per cycle); with it on only the positive half-wave is kept (`max(sin, 0)`), doubling the ring spacing. All channel phases and frequencies are independent, producing chromatic moire fringes.
- **Colour combination**: each channel signal is `wave * Brightness * Color` for A and B, summed and scaled by 2 into an RGB ring signal `s` (so a single default grey ring peaks at 1.0). The raw peak channel `rawMax = max(s_r, s_g, s_b)` gives `t = clamp(rawMax, 0, 1)`, which drives a two-stop ramp from `Color0 + Offset0` to `Color1 * Brightness1`; the normalised channel ratios `s / rawMax` (unit-hue chroma) tint that ramp, so A Color and B Color colour the rings while Color0/Color1 set the tonal palette. With the default grey A/B colours the chroma is neutral 1 and the result is the plain `Color0 -> Color1` ramp (saturated to white where A and B overlap).
- **Tone**: Colour0/Colour1 are clamped after Offset0/Brightness1; Saturation (0..10) scales chroma around Rec.709 luma. The final texture RGB is clamped 0..1.

## Limits and fuel

- Closed-form per pixel: two ring systems, three channels, no sampling loops or octave loops. Optional mask blur is a capped 5-tap separable Gaussian in three passes. Fuel is constant per pixel (no dependence on Frequency or time).
- Bounds are clamped as declared in the manifest (Frequency 0.5..200, relative frequencies 0.1..16, relative widths 0.2..16, colour brightness 0..8, Offset0 ±4, Saturation 0..10, Blur Mask 0..100). Presets apply named parameter overrides on top of defaults.
- Clean-room numerical output is not bit-identical to Sapphire; no on-screen widgets or Mocha controls exist in NinoCut.
