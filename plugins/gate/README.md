# Gate (native After Effects Audio effect)

NinoCut MainFX audio effect `com.themikudev.mainfx.gate` (catalog id `fx-native-gate`), ABI `ninocut.audio-effect/v1`.

Clean-room 1:1 remake of the documented After Effects 27.0.1 Gate audio effect. The effect silences audio that falls below a specified volume threshold, useful for cleaning up noisy recordings, removing background hiss, and creating dramatic audio cuts.

## After Effects reference
After Effects 27.0.1 -> Audio Effects -> Gate. Adobe documents four controls: Threshold (dB), Attack (ms), Hold (ms) and Release (ms). Audio below Threshold is muted; when audio exceeds Threshold the gate opens at the speed set by Attack; after the signal drops below Threshold the gate stays open for the Hold time, then closes at the speed set by Release. The effect is audio-only; Adobe documents no GPU, bit-depth, alpha or multi-frame-rendering behavior. Internal formulas are undocumented, so the clean-room math below is used.

## Parameters
| Name | Type | Default | Range | Unit | Description |
| --- | --- | --- | --- | --- | --- |
| threshold | float | -60 | -60..0 | dB | Volume level below which audio is muted. |
| attack | float | 10 | 0..1000 | ms | Time for the gate gain to ramp from 0 to 1 when the gate opens. 0 ms = immediate opening. |
| hold | float | 40 | 0..2500 | ms | How long the gate stays open after audio drops below Threshold. |
| release | float | 220 | 5..4000 | ms | Time for the gate gain to ramp from 1 to 0 after Hold expires. |

All four parameters are animatable floats with typed `min`/`max` bounds; processed audio compiles parameters at frame 0.

## Clean-room formulas
Processing runs per frame and per channel (independent channels, no stereo link; mono/stereo and 1-8 channels, 8-192 kHz supported). For each sample:

- `T = 10^(clamp(threshold, -60, 0) / 20)` is the linear peak threshold.
- `level = abs(sample)` is the instantaneous peak level detector. Hold exists to prevent on/off chatter when the signal drops below the threshold (including waveform zero crossings).
- Hold counter `H` is stored in samples: on every sample with `level > T`, `H = hold * 0.001 * sample_rate` and the gate wants to be open. Otherwise, if `H > 0`, `H` decreases by 1 sample and the gate still wants to be open.
- Gain ramp steps: `attack_step = 1 / max(1, attack * 0.001 * sample_rate)`, `release_step = 1 / max(1, release * 0.001 * sample_rate)`.
- While the gate wants to be open, `gain = min(1, gain + attack_step)`; otherwise `gain = max(0, gain - release_step)`. Each ramp is linear, so the gain traverses the full 0..1 range in exactly the Attack or Release time.
- Output sample: `out = sample * gain`.

The gate starts closed (`gain = 0`, `H = 0`) and opens with the Attack ramp when the first above-threshold sample arrives. Audio below Threshold is muted once hold and release have elapsed. Output is clamped and quantized to PCM16 by the NinoCut host.

## Persistent state and limits
- State: `gate_gain[8]` and `gate_hold[8]`, 16 floats = 64 bytes (`effect.state_bytes = 64`, limit 1 MiB / 65536 floats / 32 arrays of 4096), one slot per channel (host audio channels are 1..8). State persists across calls so split/chunked rendering keeps the gate envelope.
- No buffers are used. The host limit is 16,000,000 interleaved samples per call; processing is O(1) per sample.
- Deterministic: no randomness, no ambient clock, no sample-rate resampling; output preserves input sample rate, channel count and frame count. A 0 dB threshold means only samples with peak strictly above 1.0 open the gate, so normal full-scale material stays muted.

## Presets
| Preset | Threshold (dB) | Attack (ms) | Hold (ms) | Release (ms) | Use |
| --- | --- | --- | --- | --- | --- |
| noise_cleanup | -40 | 5 | 50 | 300 | Gentle cleanup of hiss/background noise. |
| dramatic_cut | -20 | 0 | 0 | 5 | Immediate hard gate for dramatic cuts. |
| gentle_fade | -50 | 40 | 120 | 800 | Soft fade-in and fade-out. |
| tight_gate | -30 | 2 | 25 | 90 | Drums and percussive cleanup. |
| slow_swell | -45 | 300 | 200 | 1200 | Slow swelling ambience. |

## Build
`Build.exe --dir plugins\gate --check --json` ; `Build.exe --dir plugins\gate --json`

License MIT. Original NinoCut DSL v3 audio implementation, no third-party assets or copied source code.
