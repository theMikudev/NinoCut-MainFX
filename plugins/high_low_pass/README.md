# High-Low Pass (native After Effects Audio effect)

NinoCut MainFX audio effect `com.themikudev.mainfx.high_low_pass` (catalog id `fx-native-high-low-pass`), a clean-room remake of the Adobe After Effects 27.0.1 Audio effect High-Low Pass. Audio-only: `effect.media = "audio"`, ABI `ninocut.audio-effect/v1`, no image inputs/output.

## After Effects reference
After Effects 27.0.1 -> Audio -> High-Low Pass. Adobe documents four controls: Filter Options (High Pass / Low Pass), Cutoff Frequency (animatable), Dry Out (%) and Wet Out (%). High Pass lets frequencies above the limit pass and blocks those below; Low Pass lets frequencies below the limit pass and blocks those above. Adobe recommends 0% Dry Out and 100% Wet Out for frequency removal, and switching Filter Options to the opposite value to preview the frequencies that are filtered out. Adobe does not publish the internal filter topology, formula, ranges, or defaults.

## Clean-room DSP (formulas)
This remake uses a standard textbook filter, chosen clean-room where Adobe's internals are undocumented:

- Topology: per-channel 2nd-order (12 dB/oct) state-variable filter in topology-preserving-transform (TPT) form with Butterworth damping k = 1/Q = sqrt(2) = 1.4142135623730951, giving simultaneous high-pass and low-pass outputs.
- Coefficients from clamped cutoff fc and sample rate fs:
  - g = tan(pi * fc / fs)
  - a1 = 1 / (1 + g * (g + k))
  - a2 = g * a1
  - a3 = g * a2
- Per sample x with per-channel integrator state ic1, ic2:
  - v3 = x - ic2
  - v1 = a1 * ic1 + a2 * v3
  - v2 = ic2 + a2 * ic1 + a3 * v3
  - ic1' = 2 * v1 - ic1 ; ic2' = 2 * v2 - ic2
  - Low Pass output = v2 ; High Pass output = x - k * v1 - v2
- Output mix: out = (Dry Out / 100) * x + (Wet Out / 100) * filtered.
- Cutoff clamp: fc = clamp(Cutoff Frequency, 20 Hz, min(20000 Hz, 0.45 * sample_rate)) so g stays finite and the filter stable at any supported host sample rate.
- Coefficients a1..a3 are recomputed at the start of every `process_audio` call (frame index 0), so an animated Cutoff Frequency takes effect each audio block, while the two integrator states per channel persist in host state across calls for a continuous, click-free tail.

## Parameters
| Name | Type | Default | Range | Animatable | Description |
| --- | --- | --- | --- | --- | --- |
| filter_options | enum | High Pass | High Pass, Low Pass | no | Pass band selection. |
| cutoff_frequency | float | 1000 Hz | 20..20000 Hz | yes | Cutoff limit; effective value clamped to 0.45 * sample rate. |
| dry_out | float | 0 % | 0..100 % | yes | Original unprocessed signal amount. |
| wet_out | float | 100 % | 0..100 % | yes | Filtered signal amount. |

Adobe does not document defaults, so the clean-room defaults are High Pass, 1000 Hz, Dry Out 0 %, Wet Out 100 % (the common frequency-removal setting named by Adobe).

## Presets
- `rumble_cut`: High Pass 80 Hz, dry 0 %, wet 100 % (remove traffic/rumble).
- `voice_clarity`: High Pass 150 Hz, dry 0 %, wet 100 % (thin bass for speech).
- `hiss_reduction`: Low Pass 6000 Hz, dry 0 %, wet 100 % (remove hiss/static).
- `subwoofer`: Low Pass 120 Hz, dry 0 %, wet 100 % (isolate deep bass).
- `low_pass_1000`: Low Pass 1000 Hz, dry 0 %, wet 100 % (opposite-Option preview of the highs a 1000 Hz High Pass removes).
- `parallel_blend`: Low Pass 1000 Hz, dry 50 %, wet 50 %.

## Limits / state
- Persistent state: one `state dsp[19]` array = 19 floats = 76 bytes (manifest `effect.state_bytes = 76`): slots 0..2 hold cached a1, a2, a3; slots 3..18 hold integrator states (ic1, ic2) for up to 8 channels (`3 + channel * 2`). Zero-initialized on load, retained after successful calls.
- No `buffer` arrays, no loops, no per-sample trig: 3 cached coefficient reads + 2 integrator reads + 2 integrator writes and 3 parameter reads per sample (about 355 fuel per interleaved sample, so roughly 5.9 s of 48 kHz stereo audio fits the host's 200,000,000 fuel budget).
- Channels 1..8, sample rate 8000..192000 Hz, up to 16,000,000 interleaved samples per host limits. Output is linear f32 (unclipped; 100 % dry + 100 % wet can exceed full scale and is clamped by PCM encoding). Fully deterministic, single `audio` block, 28 statements, 21 locals.

## Build and test
`Build.exe --dir plugins\high_low_pass --check --json` ; `Build.exe --dir plugins\high_low_pass --json` ; apply with `ninocut audio effect input.wav output.wav --plugin com.themikudev.mainfx.high_low_pass --effect-preset rumble_cut --session-id <ID> --json`.
License MIT. Original NinoCut DSL v3 audio implementation, no third-party assets or copied source code.
