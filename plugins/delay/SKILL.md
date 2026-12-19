---
name: mainfx-delay
description: mainfx-delay usage notes for the NinoCut MainFX audio suite.
---

Use com.themikudev.mainfx.delay (NinoCut audio effect, ABI ninocut.audio-effect/v1, state_bytes 262144) to add repeating echoes to audio: D = round(delay_time_ms * 0.001 * sample_rate). Channels 0/1 run a recursive feedback ring line (D clamped to 32768 frames): rd = line[(pos-D) mod 32768]; line[pos] = x + feedback*rd; y = dry_out/100*x + wet_out/100*delay_amount*rd. Channels 2..7 use the closed-form expansion sum(k=0..K-1) feedback^k * x[n-(k+1)*D] with K <= 32 taps and 0.00003 gain cutoff. Params: delay_time_ms 0..2000 (default 250), delay_amount 0..1 (default 0.5), feedback 0..0.9 (default 0.35), dry_out and wet_out 0..100 % (defaults 50/50). Presets: slapback, eighth_note, quarter_note, dub_echo, long_tail, wet_only. Applied via `ninocut audio effect input.wav output.wav --plugin com.themikudev.mainfx.delay [--effect-preset NAME] --session-id <ID> --json`. Fuel budget 200M allows about 7 s of 48 kHz stereo per call; stereo delay times above 32768 frames are clamped to 32768 frames.
