---
name: mainfx-de-esser
description: mainfx-de-esser usage notes for the NinoCut MainFX suite.
---

Use com.themikudev.mainfx.de_esser (audio-only, effect.media="audio") to reduce sibilance ("s", "sh", "z", "t"). Params: threshold -60..0 dB (default -20), frequency 1000..16000 Hz (default 7000), bandwidth 500..12000 Hz (default 3000), attack 0.1..100 ms (default 1), release 1..1000 ms (default 50), sibilance_only bool (default false; outputs only the detection band). Presets: voiceover, male_voice, bright_voice, subtle, sibilance_only. Apply with `ninocut audio effect in.wav out.wav --plugin com.themikudev.mainfx.de_esser --effect-preset voiceover --session-id <ID> --json`. State 96 bytes; 1-8 channels, 8000-192000 Hz, max 16M interleaved samples.
