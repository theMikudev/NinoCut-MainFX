---
name: mainfx-stereo-mixer
description: mainfx-stereo-mixer usage notes for the NinoCut MainFX suite (audio Stereo Mixer effect).
---

Use `com.themikudev.mainfx.stereo_mixer` (audio effect, ABI `ninocut.audio-effect/v1`) to mix, balance, fold and pan stereo audio, or to invert its phase. It only works on audio inputs (one-shot `ninocut audio effect input.wav output.wav --plugin com.themikudev.mainfx.stereo_mixer` or `render start --audio-effect-plugin`), not on image inputs.

## Parameters and ranges

- `invert_phase` (bool, default false): negates both stereo channels.
- `left_level`, `right_level` (float 0..200 %, default 100): gain of each input channel before mixing.
- `mono_mix` (float 0..100 %, default 0): 0 keeps stereo, 100 puts (L+R)/2 on both channels.
- `pan` (float -100..100 %, default 0): constant-power balance pan normalized to unity at center; hard pan boosts the live side by sqrt(2) unless `output_gain` compensates.
- `output_gain` (float 0..400 %, default 100): final level after panning.

## Presets

- `center`: neutral identity mix (all defaults).
- `mono_center`: both channels = (L+R)/2.
- `hard_left` / `hard_right`: mono fold panned fully to one channel with `output_gain` 70.71 for ~unity peak.
- `phase_invert`: negated stereo at center.
- `mono_phase_flip`: negated mono sum at -3 dB.

## Recommended usage

- Use `--effect-preset center` or no preset for a no-op baseline; add `--effect-params` overrides on top of a preset, e.g. `{"pan":-40,"mono_mix":50}`.
- For mono inputs the single channel is mirrored to L/R, processed, and the average of the panned pair is written, so panning changes level (0.707x at hard pan) rather than direction.
- Channels above stereo pass through unchanged. Output is clipped to +/-1 by the PCM16 conversion; lower `output_gain` (about 70.71 for unity) when combining `mono_mix=100` with hard pan.
- To invert both channels while keeping levels: `--effect-preset phase_invert`. Avoid combining `phase_invert` with a second Stereo Mixer instance on the same channel unless cancellation is intended.
