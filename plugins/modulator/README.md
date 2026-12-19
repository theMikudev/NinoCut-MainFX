# Modulator

NinoCut MainFX audio effect `com.themikudev.mainfx.modulator` (catalog `fx-native-modulator`), a clean-room remake of the After Effects 27.0.1 Modulator audio effect.

Modulator adds vibrato (frequency modulation) and tremolo (amplitude modulation) to layer audio. A single low-frequency oscillator (LFO) drives both: Modulation Type selects the Sine or Triangle waveform, Modulation Rate sets its speed, Modulation Depth sets the amount of frequency modulation, and Amplitude Modulation sets the amount of amplitude modulation.

## After Effects reference
After Effects 27.0.1 -> Audio -> Modulator. Adobe documents the four controls above (Modulation Type: Sine/Triangle; Modulation Rate in Hz; Modulation Depth; Amplitude Modulation) without publishing formulas, defaults, or ranges. The implementation, defaults and ranges below are original clean-room choices that preserve the documented behavior.

## Parameters
| Name | Type | Default | Range | Description |
| --- | --- | --- | --- | --- |
| modulation_type | enum | Sine | Sine, Triangle | LFO waveform. Sine = `cos(2*pi*phase)`; Triangle = `4*abs(phase - 0.5) - 1`, both in `[-1, 1]` starting at `+1`. |
| modulation_rate | float | 2.0 | 0..20 Hz | LFO cycles per second. Phase advances by `rate / sample_rate` each frame, wrapped to `[0, 1)`. |
| modulation_depth | float | 25.0 | 0..100 % | Vibrato amount. `A = (depth / 100) * 0.005` seconds (5 ms at 100%). |
| amplitude_modulation | float | 50.0 | 0..100 % | Tremolo amount. Gain = `1 - (amt / 100) * (0.5 - 0.5 * wave)`, dipping from 1 to `1 - amt/100`. |

## Clean-room formulas
- LFO phase `p` starts at 0 and is shared by all channels.
- Vibrato uses a per-channel fractional-delay line (ring buffer, linear interpolation). Delay in samples is `D = A * (1 + wave) * sample_rate`, clamped to `[0, 4095]`; at 100% depth the delay sweeps 0..10 ms. At depth 0 the delay is 0 and the input passes through unchanged. Maximum instantaneous pitch deviation is approximately `A * 2*pi*rate` (about 6.3% or 107 cents at 100% depth and 2 Hz).
- Tremolo multiplies the delayed sample by the gain above, so the output never exceeds the input peak.
- Processing is sample-by-sample, frames outer and channels inner; channel 0..7 each have an independent delay line, while the LFO phase updates once per frame after the last channel.

## Limits and state
- Supported audio: 1-8 channels, 8000-192000 Hz, at most 16,000,000 interleaved samples (host audio limits).
- Persistent state (`effect.state_bytes = 131108`): eight 4096-float delay lines (`dl0..dl7`), eight write positions (`widx[8]`), one LFO phase (`lfo_phase[1]`) = 32777 floats; within the 1 MiB / 65536-float / 32-array limits. State is zero-initialized and retained across calls on the same instance so chunked processing stays continuous.
- All parameters are deterministic, finite f32 values; out-of-range values are clamped at runtime.

## Presets
| Preset | Type | Rate (Hz) | Depth (%) | Amplitude (%) | Description |
| --- | --- | --- | --- | --- | --- |
| ae_default | Sine | 2.0 | 25.0 | 50.0 | Default-like Sine LFO mixing vibrato and tremolo. |
| subtle_vibrato | Sine | 5.0 | 15.0 | 0.0 | Gentle vibrato only. |
| classic_tremolo | Triangle | 4.0 | 0.0 | 50.0 | Triangle tremolo only. |
| deep_vibrato | Sine | 6.0 | 60.0 | 0.0 | Wide vibrato only. |
| wobble | Triangle | 2.0 | 40.0 | 30.0 | Slow Triangle vibrato plus tremolo. |

## Build
`Build.exe --dir plugins\modulator --check --json` ; `Build.exe --dir plugins\modulator --json`

License MIT. Original NinoCut DSL v3 audio implementation, no third-party assets.
