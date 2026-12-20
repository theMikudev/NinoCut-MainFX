---
name: mainfx-bcc-blobs-wipe
description: mainfx-bcc-blobs-wipe usage notes for the NinoCut MainFX suite.
---

# BCC Blobs Wipe

Use `com.themikudev.mainfx.bcc_blobs_wipe` for a clean-room BCC organic blobby wipe. Required input: `--effect-input to=<image>`. Output rgba8, same dimensions.

## Key parameters
- `completion` 0..100 (default 0; 0 = source, 100 = `to`, exact endpoints early-out).
- Blob Animation: `flow_rate` 0..10 (default 1), `flow_direction` "Right"|"Left"|"Up"|"Down" (default "Right"), `morph_rate` 0..10 (default 1); drives the time-evolving 4-octave fbm2 field.
- Influence: `seed` 0..9999 (default 1), `noise_intensity` 0..100% (default 35, fine-grain detail), `noise_softness` 0..100% (default 25, reveal edge width), `noise_morph_rate` 0..10 (default 1).
- Gradient: `gradient_on` (default false), `gradient_amount` 0..100%, `gradient_angle` -360..360 degrees.
- Borders: `border_on` (default false), `border_thickness` 0..100% (field units), `border_softness` 0..100%, `border_color` #ffffff, `border_opacity` 0..100%. `mix_with_original` 0..100% (default 0).

## Presets
`organic_half`, `soft_gradient`, `fine_bubbles`, `bordered_blobs`, `slow_flow_up`, `full`.

## Notes
- Single pass, no loops; one fbm2 call per active pixel, optional one noise2 call, up to 4 nearest `to` taps where reveal mask is nonzero. 0/100 completion are raw source/to early-outs.
- Clean-room approximations: threshold sweep and border thickness/softness operate in normalized noise-field units, not pixels; undocumented Flow Direction options are Right/Left/Up/Down; formulas documented in README.md.
