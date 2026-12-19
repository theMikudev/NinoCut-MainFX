---
name: mainfx-tone
description: Usage notes for the Tone (native After Effects Audio effect) audio generator in the NinoCut MainFX suite.
---

Use `com.themikudev.mainfx.tone` to synthesize audio from up to five tone generators instead of processing the input. The dry input audio is ignored; output replaces it with the synthesized tones on every channel.

- Parameters: `waveform` (enum: Sine, Square, Triangle, Saw, White Noise; default Sine), `frequency_1`..`frequency_5` (float Hz, 0..20000; default 440, 0, 0, 0, 0; 0 turns a tone off), `level` (float %, 0..100, default 20; amplitude of all tones together).
- Presets: `submarine_rumble` (Sine 40+60 Hz, 40%), `telephone_ring` (Sine 440+480 Hz, 40%), `siren` (Triangle 660+880+1100 Hz, 30%), `laser_blast` (Square 900+1400+2200+3300 Hz, 20%), `a_major_chord` (Sine 440+554.37+659.25+880+1108.73 Hz, 20%), `white_noise_hiss` (White Noise, tone 1 enabled at 440 Hz, 20%), `saw_chord` (Saw 220+330+440+660 Hz, 20%).
- Formula: per active tone k, wrapped phase advances by `f_k / sample_rate` (stored in 20 bytes of state); Sine = `sin(2*pi*phi)`, Square = `phi < 0.5 ? 1 : -1`, Triangle = `1 - 4*abs(phi - 0.5)`, Saw = `2*phi - 1`, White Noise = `2*hash2(mod(n,65536), floor(n/65536) + 17*k) - 1`; `out = (level / 100) * sum(active waveforms)`.
- Keep `level <= 100 / (number of active frequencies)` (20% for five tones) to avoid clipping; Level 0 or all frequencies 0 gives silence. To fade a tone out without clicks, end with Level 0 (the audio host compiles parameters at frame 0, so bake fades into the source arrangement).
- Apply with `ninocut audio effect input.wav output.wav --plugin com.themikudev.mainfx.tone --effect-preset a_major_chord --session-id <ID> --json` or `--effect-params '{"waveform":"Square","frequency_1":220,"frequency_2":330,"level":40}'`.
- Limits: 1-8 channels, 8-192 kHz, up to 16,000,000 interleaved samples; state 20 bytes (5 floats); no buffers; deterministic hash noise; all channels carry the identical tone signal.
