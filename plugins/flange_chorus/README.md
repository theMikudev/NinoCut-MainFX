# Flange & Chorus

NinoCut MainFX audio effect `com.themikudev.mainfx.flange_chorus` (catalog id `fx-native-flange-chorus`), a clean-room 1:1 remake of the After Effects 27.0.1 audio effect **Flange & Chorus** for the NinoCut 1.7.0 audio DSL (`effect.media = "audio"`, ABI `ninocut.audio-effect/v1`).

## After Effects reference
After Effects 27.0.1 -> Audio -> Flange & Chorus. Adobe documents nine controls: Voice Separation Time, Voices, Modulation Rate, Modulation Depth, Voice Phase Change, Invert Phase, Stereo Voices, Dry Out and Wet Out. Flange comes from mixing the original audio with copies delayed by a short, time-varying amount (short separation, 6 ms or lower); chorus uses longer delays (for example 40 ms, 4 voices, 0.1 Hz, 50% depth, 90 degree phase change, Stereo Voices on). Adobe does not publish exact internal formulas, numeric ranges or defaults, so the defaults/ranges and the DSP below are documented clean-room choices. Adobe lists multi-frame rendering "Y"; the effect is audio-only.

## Parameters
| Name | Type | Default | Range | Description |
| --- | --- | --- | --- | --- |
| voice_separation_time | float | 4.0 ms | 0..50 ms | Delay step between successive voices. <= 6 ms for flange, ~40 ms for chorus. |
| voices | int | 2 | 1..8 | Number of delayed voices in the wet signal. |
| modulation_rate | float | 0.5 Hz | 0..10 Hz | LFO sweep rate. |
| modulation_depth | float | 50 % | 0..100 % | LFO sweep depth as a percentage of Voice Separation Time (peak deviation = depth * separation). |
| voice_phase_change | float | 180 deg | 0..360 deg | LFO phase offset between successive voices (360 / Voices is optimal). |
| invert_phase | bool | false | on/off | Negates the wet signal before mixing. |
| stereo_voices | bool | false | on/off | Alternates voices between channels: voice 1 (index 0) -> left, voice 2 -> right, voice 3 -> left, ... |
| dry_out | float | 50 % | 0..100 % | Unprocessed input level in the output. |
| wet_out | float | 50 % | 0..100 % | Processed voices level in the output. |

Defaults are tuned for flange (4 ms, 2 voices, 0.5 Hz, 50% depth, 180 degrees, Dry 50%, Wet 50%).

## Clean-room formulas
- `t = index / sample_rate` (seconds), `tau = 2*PI`, `sep_frames = (voice_separation_time / 1000) * sample_rate`.
- For voice `v = 0 .. voices-1`:
  - `cycle_v(t) = fract(modulation_rate * t + v * voice_phase_change / 360)`; `lfo_v(t) = fast_sin(2*PI*cycle_v(t))`, where `x = 1 - 2*cycle`, `y = 4*x*(1-|x|)`, `fast_sin = 0.225*(y*|y| - y) + y` is a refined-parabola sine approximation (max error < 0.001) instead of a transcendental call.
  - `delay_frames_v(t) = sep_frames * (v + 1 + (modulation_depth/100) * lfo_v(t))` (clamped to >= 0)
  - `read_pos = index - delay_frames_v(t)`
  - `voice_v = input_at(channel, floor(read_pos)) * (1 - frac) + input_at(channel, floor(read_pos) + 1) * frac`, where `frac = read_pos - floor(read_pos)` (linear interpolation; `input_at` returns 0 outside the input, so the first delayed samples fade in from silence).
- Each voice is therefore delayed by `(v+1) * separation` with a bipolar sweep of +/- `depth * separation`, so the delay stays in `[v * separation, (v+2) * separation]` for depth <= 100%.
- `Invert Phase`: wet sign = -1 when on, +1 when off.
- `Stereo Voices`: when enabled and the stream has at least 2 channels, voice `v` contributes only to channels whose index parity matches `v` (even voices -> channel 0/left/even channels, odd voices -> channel 1/right/odd channels). With a mono stream all voices contribute to channel 0.
- Wet signal per channel = arithmetic mean of that channel's active voices (0 if none are active, e.g. 1 voice with Stereo Voices on has no wet on the right channel).
- Output = `dry_out/100 * sample + wet_out/100 * wet_sign * wet_mean`.
- Channels 0 and 1 (or channel 0 for mono) receive the wet path. Channels 2..7 on multichannel streams pass through the dry path only (`dry_out/100 * sample`), so the voice ring stays stereo-alternating. With `dry_out = 0` those extra channels are silent.

## Behavior and limits
- Feed-forward only (no feedback), deterministic, zero persistent state (`state_bytes` omitted); the CLI supplies the complete input buffer, so `input_at(channel, frame)` reads any delayed frame including negative indices as 0.
- The audio body executes per frame then per channel; parameters are compiled at frame 0 (typed params/presets; no keyframes).
- Loop cap: one loop over at most 8 voices per sample (at most 4 active voices per channel when Stereo Voices splits a stereo stream), 2 bilinear `input_at` reads per active voice. No buffers or state arrays; works within the 16,000,000 interleaved sample audio limit and 8000..192000 Hz / 1..8 channel host limits.
- Fuel: the audio host allows 200,000,000 fuel per `process_audio` call. Measured on a 0.5 s stereo 48 kHz clip: 27.4M (default/flange), 26.9M (chorus), 35.8M (jet_flange), 27.4M (deep_flange), 35.0M (wide_chorus), 23.2M (subtle_chorus), 41.5M (8-voice stress). Very long inputs with many voices are bounded by this fuel budget rather than by memory.
- `voices` is clamped to 1..8, scalar params are clamped to their manifest ranges inside the DSL as well.
- Output is written as PCM16 by `ninocut audio effect`; values beyond [-1, 1] are clamped by the host (set Dry Out/Wet Out <= 50% each for headroom).

## Presets
| Preset | Separation | Voices | Rate | Depth | Phase | Invert | Stereo | Dry/Wet |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| flange | 4 ms | 2 | 0.5 Hz | 50% | 180 | off | off | 50/50 |
| chorus | 40 ms | 4 | 0.1 Hz | 50% | 90 | off | on | 50/50 |
| jet_flange | 1.5 ms | 3 | 0.15 Hz | 100% | 120 | on | off | 50/50 |
| deep_flange | 3 ms | 4 | 0.25 Hz | 90% | 90 | off | on | 50/50 |
| wide_chorus | 25 ms | 6 | 0.8 Hz | 70% | 60 | off | on | 40/60 |
| subtle_chorus | 12 ms | 3 | 0.3 Hz | 35% | 120 | off | on | 70/30 |

## Build and test
```powershell
& 'D:\fx\ninocut-sdk-v1.7.0\plugin-sdk\Build.exe' --dir plugins\flange_chorus --check --json
& 'D:\fx\ninocut-sdk-v1.7.0\plugin-sdk\Build.exe' --dir plugins\flange_chorus --json
$env:NINOCUT_PLUGIN_ROOT='D:\fx\ninocut-fx-test\wave170\flange_chorus\root'
& 'D:\fx\ninocut-sdk-v1.7.0\NinoCut-Portable.exe' audio effect input.wav out.wav --plugin com.themikudev.mainfx.flange_chorus --effect-preset chorus --session-id <ID> --json
```

License MIT. Original NinoCut audio DSL v3 implementation, no third-party assets or source code.
