---
name: mainfx-bass-treble
description: mainfx-bass-treble usage notes for the NinoCut MainFX suite (audio effect Bass & Treble).
---

# Bass & Treble (audio)

Use `com.themikudev.mainfx.bass_treble` as an audio effect (`ninocut audio effect` or `render start --audio-effect-plugin`) to boost or cut low and high frequencies with a clean-room two-band first-order TPT shelving EQ.

- `bass` (dB, -24..24, default 0) low-shelf gain; `bass_frequency` (Hz, 60..600, default 200) low-shelf corner.
- `treble` (dB, -24..24, default 0) high-shelf gain; `treble_frequency` (Hz, 1500..12000, default 4000) high-shelf corner.
- `output_gain` (dB, -24..24, default 0) post-filter trim; lower it if boosts clip.
- Presets: `flat`, `bass_boost`, `treble_boost`, `loudness`, `warm`, `bright`, `tone_cut`.
- Example: `--effect-preset warm` or `--effect-params '{"bass":6,"treble":-3}'`.
- Stereo/multichannel safe (per-channel filter state, 1..8 channels), 64 bytes persistent state; corner frequencies clamp to 20 Hz..0.45 x sample rate. Flat 0/0 dB is an exact identity; single-band settings skip the idle shelf. Broad 6 dB/oct shelves - for surgical multi-band work use a parametric EQ instead.
