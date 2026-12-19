---
name: mainfx-distortion
description: mainfx-distortion usage notes for the NinoCut MainFX suite.
---

Use com.themikudev.mainfx.distortion (audio plugin, ABI ninocut.audio-effect/v1) to clip/saturate audio or create lo-fi bit-crushed sound. distortion_type is a non-animatable enum (Soft Clip, Hard Clip, Saturation 1, Saturation 2, Tube, Fuzz); drive (0-100%, default 25), gain (0-300, pre-gain 1+gain/100, default 25), mix (0-100%, default 100), volume (0-100, gain volume/11, default 11), resolution_bits (2-24, default 16) and downsample (1-32x, default 1) are animatable. Presets: subtle_warmth, tape_saturation, radio_voice, soft_lead, aggressive_fuzz, lo_fi_crush. Chain: per-channel sample-and-hold downsample -> bit quantization -> pre-gain -> waveshaper -> dry/wet mix -> volume. State: 16 floats (shold[8], sphase[8], state_bytes 64). Limits: <=8 channels, 8000-192000 Hz, <=16M interleaved samples. Mix 0% bypasses distortion (Volume still applies).