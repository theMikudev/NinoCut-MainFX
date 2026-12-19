# De-esser (native After Effects Audio effect)

NinoCut MainFX audio effect com.themikudev.mainfx.de_esser (catalog fx-native-de-esser).

Clean-room NinoCut audio DSL remake of After Effects' audio-only De-esser. It reduces sharp, hissy sibilant sounds ("s", "sh", "z", "t") by listening to a tunable frequency band and turning down the signal when sibilance in that band exceeds Threshold. Sibilance Only plays just the targeted band so Frequency and Bandwidth can be tuned by ear.

## After Effects reference
Adobe After Effects 27.0.1 -> Audio -> De-esser. Documented controls: Threshold (dB), Frequency (Hz, default 7000), Bandwidth (Hz, default 3000), Attack (ms, default 1), Release (ms, default 50), Sibilance Only (on/off). Documented starting points: general voiceover/narration about -20 dB, 7000 Hz, 3000 Hz, 1 ms, 50-100 ms; deeper male voice about -18 dB, 4000-5000 Hz, 2500 Hz, 2 ms, 100 ms; bright/higher voice about -20 dB, 8000-10000 Hz, 3000 Hz, 1 ms, 75 ms; very subtle de-essing about -10 dB, 7000 Hz, 2000 Hz, 1 ms, 100 ms. Internal algorithms are undocumented by Adobe; the formulas below are a documented clean-room design.

## Clean-room formulas
- Detection band: RBJ constant-0 dB-peak band-pass biquad, f0 = clamp(Frequency, 20, 0.45 * sample_rate), Q = clamp(f0 / Bandwidth, 0.1, 20), w0 = 2*pi*f0/sample_rate, alpha = sin(w0)/(2Q), a0 = 1 + alpha; b0 = alpha/a0, b1 = 0, b2 = -alpha/a0, a1 = -2*cos(w0)/a0, a2 = (1 - alpha)/a0. Run as transposed direct form II (2 state floats per channel).
- Envelope follower: detector level = abs(band-pass output); attack coefficient a_att = exp(-1/(sample_rate * attack_ms/1000)), release coefficient a_rel = exp(-1/(sample_rate * release_ms/1000)). env rises with a_att toward the detector level and falls with a_rel. attack_ms is floored at 0.05 ms, release_ms at 0.5 ms.
- Gain reduction: threshold linear = 10^(Threshold_dB/20). If env <= threshold linear, gain = 1; otherwise gain = clamp(threshold linear / env, 0.01, 1) (at most 40 dB of reduction, equivalent to clamping the detection-band envelope to Threshold). Output = input * gain for the same channel.
- Sibilance Only: output = raw band-pass signal (unattenuated), channel by channel.
- Per-channel state: 3 state arrays of 8 floats (band-pass d1, d2, envelope) = 96 bytes (effect.state_bytes = 96). Filter coefficients and the Sibilance Only flag are cached in a 7-float per-call buffer. Supports 1-8 channels and 8000-192000 Hz; runtime clamps Frequency to 0.45 * sample_rate.

## Parameters
| Name | Type | Default | Range | Description |
| --- | --- | --- | --- | --- |
| threshold | float | -20 dB | -60..0 dB | Detection level above which sibilance is turned down. |
| frequency | float | 7000 Hz | 1000..16000 Hz | Detection band center frequency. |
| bandwidth | float | 3000 Hz | 500..12000 Hz | Detection band width (Q = frequency/bandwidth). |
| attack | float | 1 ms | 0.1..100 ms | Detector clamp-down time. |
| release | float | 50 ms | 1..1000 ms | Detector recovery time. |
| sibilance_only | bool | false | false/true | Output only the targeted detection band. |

## Presets
voiceover (-20 dB, 7000 Hz, 3000 Hz, 1 ms, 75 ms), male_voice (-18 dB, 4500 Hz, 2500 Hz, 2 ms, 100 ms), bright_voice (-20 dB, 9000 Hz, 3000 Hz, 1 ms, 75 ms), subtle (-10 dB, 7000 Hz, 2000 Hz, 1 ms, 100 ms), sibilance_only (monitor band, default timing).

## Limits
Audio-only (effect.media = "audio", ninocut.audio-effect/v1); no inputs/output. State 96 bytes (24 floats). Host audio limits: at most 16,000,000 interleaved samples, 1-8 channels, 8000-192000 Hz. Deterministic; no randomness.

## Build
Build.exe --dir plugins\de_esser --check --json ; Build.exe --dir plugins\de_esser --json
License MIT. Original NinoCut DSL v3 audio implementation, no third-party assets.
