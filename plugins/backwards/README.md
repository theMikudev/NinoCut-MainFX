# Backwards

NinoCut MainFX audio effect `com.themikudev.mainfx.backwards` (catalog id `fx-native-backwards`), a clean-room NinoCut v3 remake of the native After Effects **Backwards** audio effect.

Backwards reverses the audio of a layer so it plays from its last frame back to its first, while the layer's frames stay in their original timeline order. Select **Swap Channels** to exchange the left and right audio channels.

## After Effects reference

- Adobe After Effects 27.0.1 -> Audio Effects -> Backwards
- Official documentation: <https://helpx.adobe.com/after-effects/desktop/apply-effects-and-animation-presets/list-of-effects/audio-effects.html>
- Documented behavior: reverse the audio from the last frame to the first; optional **Swap Channels** checkbox swaps left and right. The consulted documentation does not state the Swap Channels default, channel-count handling, or an internal reversal algorithm.

## Controls

| Name | Type | Default | Range | Description |
| --- | --- | --- | --- | --- |
| `swap_channels` | bool | `false` (off) | off / on | After reversal, swap channels 0 and 1 (left and right) when the clip has at least two channels. |

The default of `false` follows the documented option wording ("Select Swap Channels"); Adobe does not publish the factory default. The single documented control is exposed; no extra audio parameters are invented.

## Clean-room formulas

For an input clip with `F` frames and `C` channels, zero-based frame `n` and channel `c`:

```text
m(n) = F - 1 - n

s(c) = 1  if swap_channels is on and C >= 2 and c = 0
       0  if swap_channels is on and C >= 2 and c = 1
       c  otherwise

y[n, c] = x[m(n), s(c)]
```

- The whole clip is reversed sample-for-sample: the first output frame is the last input frame and the last output frame is the first input frame.
- `F`, `n`, and `m(n)` are exact in f32 for every supported clip (at most 16,000,000 interleaved samples, below 2^24).
- Swap Channels operates on mono/stereo left and right channels only. Mono clips are reversed without error and remain unchanged in channel count. For clips with more than two channels, channels 0 and 1 are exchanged and channels 2 and above are reversed in their original positions.
- The effect is deterministic, linear in sample count, stateless across calls, and does not alter duration, sample rate, channel count, or frame count.
- Output is clamped and quantized by the NinoCut CLI exactly like other audio effects: `round(clamp(y, -1, 1) * 32767)` to PCM16 WAV.

## Presets

| Preset | `swap_channels` | Purpose |
| --- | --- | --- |
| `standard` | `false` | Reverse the clip and preserve channel order. |
| `swap_channels` | `true` | Reverse the clip and swap left/right channels. |
| `voice_reverse` | `false` | Reverse dialogue or voice-over audio, preserving channels. |
| `stereo_swap_check` | `true` | Reverse stereo audio with left/right exchanged. |

## Limits and runtime

- NinoCut SDK/CLI 1.7.0 audio plugin ABI `ninocut.audio-effect/v1` (`effect.media = "audio"`).
- Host audio limits: up to 16,000,000 interleaved input samples (default `max_audio_samples`), 1-8 channels, 8,000-192,000 Hz sample rate.
- DSL resource use: one `audio` block, zero buffers, zero persistent state bytes, zero passes, zero functions. Fuel cost is one `input_at` read per output sample.
- No numeric overflow, NaN, or allocation paths are introduced; `input_at` bounds checks its arguments.

## Build

```powershell
& 'D:\fx\ninocut-sdk-v1.7.0\plugin-sdk\Build.exe' --dir plugins\backwards --check --json
& 'D:\fx\ninocut-sdk-v1.7.0\plugin-sdk\Build.exe' --dir plugins\backwards --json
```

License: MIT. Clean-room implementation written from public documentation; no third-party assets or source code.
