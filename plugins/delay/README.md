# Delay

NinoCut MainFX audio effect `com.themikudev.mainfx.delay` (catalog `fx-native-delay`), a clean-room remake of the Adobe After Effects 27.0.1 Audio `Delay` effect. It repeats layer audio after a set delay time, feeds echoes back to create subsequent repeats, and mixes the original (dry) and delayed (wet) signals.

## After Effects reference
After Effects 27.0.1 -> Audio -> Delay. Adobe documents five controls: Delay Time, Delay Amount, Feedback, Dry Out and Wet Out. Defaults and ranges are not published by Adobe; the defaults, ranges, ring capacity and echo cap below are documented clean-room choices.

## Clean-room formula
Let Fs be the sample rate, D = floor(delay_time_ms * 0.001 * Fs + 0.5), A = delay_amount, f = feedback, gd = dry_out/100 and gw = wet_out/100.

For channels 0 and 1 (stereo/mono main channels) the effect implements the recursive feedback delay line directly in persistent state as two 32768-frame ring lines (zero-initialized by the host):

    D'  = min(D, 32768)
    pos = n mod 32768
    rd  = (D' >= 1) ? line[(pos - D') mod 32768] : 0
    line[pos] = x[n] + f * rd
    y[n] = gd * x[n] + gw * A * rd

Because `rd` is read before the write, the recurrence `rd[n] = x[n - D'] + f * rd[n - D']` produces echo k (k >= 1) with gain `gw * A * f^(k-1)`.

For channels 2..7 the same recurrence is evaluated in closed form from the input, preserving the full requested D up to 2000 ms, with the echo series truncated at K <= 32 taps:

    wet[n] = A * sum(k = 0..K-1) f^k * x[n - (k+1)*D]
    y[n]   = gd * x[n] + gw * wet[n]

Taps with a negative frame position read 0. Taps stop once the next tap gain `gw * A * f^k` is at or below 0.00003 (below one PCM16 LSB) or after 32 taps. When D < 1 frame the wet signal is 0 and only the dry signal is output. Processing is deterministic, per channel, independent across channels, and preserves channel count, sample rate and frame count. State is persistent per instance (zeroed on load/reset) and is only read/written by channels 0/1; the ring position is derived from the absolute frame index, so a fresh instance (as in `ninocut audio effect`) produces the exact impulse response.

## Parameters
| Name | Type | Default | Range | Description |
| --- | --- | --- | --- | --- |
| delay_time_ms | float | 250.0 | 0..2000 ms | Time between the dry signal and each echo. |
| delay_amount | float | 0.5 | 0..1 | Volume of the first delayed audio as a fraction of the original. |
| feedback | float | 0.35 | 0..0.9 | Fraction of each echo returned to the delay line. |
| dry_out | float | 50.0 | 0..100 % | Amount of original (dry) sound in the output. |
| wet_out | float | 50.0 | 0..100 % | Amount of delayed (wet) sound in the output. |

## Presets
| Name | delay_time_ms | delay_amount | feedback | dry_out | wet_out |
| --- | --- | --- | --- | --- | --- |
| slapback | 90 | 0.65 | 0.10 | 75 | 45 |
| eighth_note | 125 | 0.55 | 0.30 | 65 | 55 |
| quarter_note | 250 | 0.50 | 0.35 | 65 | 50 |
| dub_echo | 375 | 0.60 | 0.62 | 55 | 60 |
| long_tail | 600 | 0.45 | 0.78 | 60 | 65 |
| wet_only | 300 | 0.60 | 0.40 | 0 | 100 |

## Limits
- Audio ABI `ninocut.audio-effect/v1`, 1-8 channels, 8000-192000 Hz, host limit 16,000,000 interleaved input samples, 200M WASM fuel per call.
- Persistent state: `effect.state_bytes = 262144` (16 arrays `bufL0..bufL7`, `bufR0..bufR7` of 4096 f32 = 65536 floats = 256 KiB), within the 1 MiB / 65536-float / 32-array state limits. No transient buffers; one `audio` block.
- Ring lines hold 32768 frames per main channel: delay times above 32768 frames are clamped to 32768 frames on channels 0/1 (682.67 ms at 48 kHz, 341.33 ms at 96 kHz, 170.67 ms at 192 kHz). Channels 2..7 use up to 32 input taps for the full 0..2000 ms range, so >32 echoes at high feedback are truncated there.
- Feedback is limited to 0.9 for a bounded, non-exploding tail. No clipping stage is added inside the effect; output is quantized to PCM16 WAV by `ninocut audio effect`.
- Measured fuel for stereo 48 kHz: about 26M per second of audio (1 s = 96,000 interleaved samples), so the 200M budget covers roughly 7 s of stereo audio per call.

## Build
`Build.exe --dir plugins\\delay --check --json` ; `Build.exe --dir plugins\\delay --json`
License MIT. Original NinoCut DSL v3 audio implementation, no third-party assets or source code.
