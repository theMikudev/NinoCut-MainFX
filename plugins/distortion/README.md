# Distortion

NinoCut MainFX audio effect com.themikudev.mainfx.distortion (catalog id fx-native-distortion, ABI ninocut.audio-effect/v1).

Clean-room 1:1 remake of the native After Effects 27.0.1 audio effect "Distortion" (Audio category), based only on public Adobe documentation. Adobe documents six distortion types (Soft Clip, Hard Clip, Saturation 1, Saturation 2, Tube, Fuzz), Drive (0-100%, default 25%), Gain (0-300, default 25), Mix (0-100%, default 100%), Volume (0-100, default 11), bit Resolution and Downsample (lo-fi "Bitcrusher" controls); the internal waveshaper formulas, ranges and defaults for Resolution/Downsample are undocumented and are chosen here as a documented clean-room implementation.

## Controls
| Name | Type | Default | Range | Description |
|---|---|---|---|---|
| distortion_type | enum | Soft Clip | Soft Clip, Hard Clip, Saturation 1, Saturation 2, Tube, Fuzz | Distortion character (labeled "Type" in After Effects). |
| drive | float | 25 | 0..100 % | How hard the signal is overdriven. |
| gain | float | 25 | 0..300 | Pre-distortion amplification boost; pre-gain = 1 + gain/100 (0..4x). |
| mix | float | 100 | 0..100 % | Dry/wet blend; 0 = original, 100 = fully distorted. |
| volume | float | 11 | 0..100 | Final output level; output gain = volume/11 (11 = unity). |
| resolution_bits | int | 16 | 2..24 bit | Bit-depth quantization (clean-room default/range). |
| downsample | int | 1 | 1..32 x | Sample-rate reduction multiplier, sample-and-hold (clean-room default/range); 1 = off. |

## Clean-room signal chain (per sample, per channel)
1. Downsample: sample-and-hold with period N = downsample frames. Per-channel phase and held value live in persistent state arrays shold[8] and sphase[8] (16 floats = 64 bytes, effect.state_bytes = 64).
2. Bit quantization: levels = 2^(bits-1); xq = clamp(floor(clamp(held,-1,1)*levels + 0.5)/levels, -1, 1).
3. Pre-gain: u = xq * (1 + gain/100).
4. Waveshaper with d = drive/100:
   - Soft Clip: uc = clamp(u*(1+5d), -1, 1); wet = 1.5*uc - 0.5*uc^3.
   - Hard Clip: wet = clamp(u*(1+8d), -1, 1).
   - Saturation 1: wet = tanh(u*(1+6d)).
   - Saturation 2: wet = (2/pi)*atan(1.5708*u*(1+7d)).
   - Tube: b = 0.2+0.35d; wet = 0.8*(tanh(u*(1+6d)+b) - tanh(b)).
   - Fuzz: uf = u*(1+20d); wet = sign(uf)*min(|uf|,1)^0.6.
5. Mix: out = mix(sample, wet, mix/100) * (volume/11). Dry is the unprocessed input sample, so Mix 0% is a true bypass (level-scaled by Volume).

## Behavior and limits
Audio-only. Mono/stereo/multichannel (up to 8 channels), 8000-192000 Hz, up to 16,000,000 interleaved samples. Deterministic, no randomness. State is zero-initialized per instance and retained across calls; state arrays total 64 bytes. Output written as PCM16 WAV clamps to [-1, 1] at conversion. No image inputs, passes or shaders.

## Presets
subtle_warmth (Tube, drive 15, gain 15), tape_saturation (Saturation 1, drive 45, gain 35), radio_voice (Hard Clip, drive 55, gain 40, mix 55, 12 bit, downsample 2), soft_lead (Soft Clip, drive 65, gain 50), aggressive_fuzz (Fuzz, drive 90, gain 70, volume 16, 8 bit, downsample 4), lo_fi_crush (Saturation 2, drive 35, gain 25, 5 bit, downsample 6).

## Build
Build.exe --dir plugins\distortion --check --json ; Build.exe --dir plugins\distortion --json
License MIT. Original NinoCut DSL v3 implementation, no third-party assets or source code.
