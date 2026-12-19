---
name: mainfx-modulator
description: mainfx-modulator usage notes for the NinoCut MainFX audio suite.
---

Use `com.themikudev.mainfx.modulator` to add vibrato and/or tremolo to audio. It is an audio plugin (`effect.media = "audio"`) applied with `ninocut audio effect input.wav output.wav --plugin com.themikudev.mainfx.modulator --effect-preset <name>`.

Parameters (all deterministic):
- `modulation_type`: enum `Sine` (default) or `Triangle`; non-animatable.
- `modulation_rate`: 0..20 Hz, default 2.0; LFO speed.
- `modulation_depth`: 0..100 %, default 25.0; vibrato depth, 100% = 5 ms delay excursion (delay sweeps 0..10 ms, about 107 cents at 2 Hz); 0 = no pitch modulation.
- `amplitude_modulation`: 0..100 %, default 50.0; tremolo depth, gain dips from 1 to 1 - amount/100; 0 = no tremolo.

Presets: `ae_default`, `subtle_vibrato`, `classic_tremolo`, `deep_vibrato`, `wobble`. For dialogue use `subtle_vibrato`; for a tremolo-only pulse use `classic_tremolo`. Supports 1-8 channels at 8000-192000 Hz; state keeps per-channel delay lines and LFO phase continuous across chunks.
