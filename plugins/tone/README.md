# Tone (native After Effects Audio effect)

NinoCut MainFX audio effect `com.themikudev.mainfx.tone` (catalog id `fx-native-tone`), a clean-room NinoCut v3 remake of the native After Effects **Tone** audio effect.

Tone synthesizes simple audio tones: the low rumble of a submarine, a telephone ringing in the background, sirens, or a laser blast. Each instance holds up to five tones that together form a chord. When applied to a layer that already has audio, the dry (original) audio is ignored and only the synthesized tones play; the effect can also generate audio on a layer without sound.

## After Effects reference

- Adobe After Effects 27.0.1 -> Audio Effects -> Tone
- Official documentation: <https://helpx.adobe.com/after-effects/desktop/apply-effects-and-animation-presets/list-of-effects/audio-effects.html> and the native effects list (<https://helpx.adobe.com/after-effects/desktop/apply-effects-and-animation-presets/effects-and-animation-presets/effect-list.html>)
- Documented behavior: **Waveform Options** (Sine, Square, Triangle, Saw, White Noise), up to five **Frequency** controls in Hz where `0.0` turns a tone off, and one **Level** control (%) for the amplitude of all tones together. Adobe recommends a Level no greater than `100 / number_of_frequencies_used` (for example 20% for all five) to avoid clipping and popping, and suggests keyframing Level down to 0.0 at the end of a tone to avoid clicks. Waveform character per Adobe: Sine is the purest; Square is the most distorted and has harmonics at odd-integer multiples of the fundamental; Triangle lies between sine and square but closer to sine; Saw lies between sine and square but closer to square; White Noise contains all frequencies at equal strength (constant hiss/static).
- Undocumented by Adobe: factory default values, numeric ranges, phase conventions, channel handling, the white-noise generator, and internal implementation. The values and formulas below are a documented clean-room design.

## Controls

| Name | Type | Default | Range | Description |
| --- | --- | --- | --- | --- |
| `waveform` | enum | `Sine` | Sine, Square, Triangle, Saw, White Noise | Waveform shared by all active tones. Not animatable (Waveform Options keyframability is not documented). |
| `frequency_1` | float | 440 Hz | 0..20000 Hz | Frequency of tone 1; 0 turns tone 1 off. |
| `frequency_2` | float | 0 Hz (off) | 0..20000 Hz | Frequency of tone 2; 0 turns tone 2 off. |
| `frequency_3` | float | 0 Hz (off) | 0..20000 Hz | Frequency of tone 3; 0 turns tone 3 off. |
| `frequency_4` | float | 0 Hz (off) | 0..20000 Hz | Frequency of tone 4; 0 turns tone 4 off. |
| `frequency_5` | float | 0 Hz (off) | 0..20000 Hz | Frequency of tone 5; 0 turns tone 5 off. |
| `level` | float | 20 % | 0..100 % | Amplitude of all tones together, in percent. |

Defaults are clean-room choices: a single 440 Hz sine tone at 20% Level makes the default configuration directly audible with headroom, and 20% is the documented safe Level for five tones. All audio parameters are compiled at frame 0 by the NinoCut audio host; the float controls are marked animatable metadata for parity with NinoCut's typed parameter model.

## Clean-room formulas

Let `sr = sample_rate`, `n = index` (0-based frame), `c = channel`, `g = clamp(level, 0, 100) / 100`, and `f_k` = Frequency k in Hz for `k = 1..5`. A tone is active when `f_k > 0`.

**Phase.** One wrapped phase `phi_k in [0, 1)` is stored per tone in persistent state (`state osc_phase[5]`, 20 bytes, zero-initialized). On channel 0 of frame `n`:

```text
phi_k = fract(phi_k + f_k / sr)
```

Every channel of frame `n` then uses that frame's updated `phi_k`, so all channels carry the same tone (center-panned, mono-compatible). Using a stateful phase accumulator keeps phase accurate in f32 over the full 16,000,000-sample audio limit, where a direct `fract(f_k * n / sr)` evaluation would lose fractional precision. Inactive tones (`f_k = 0`) do not advance.

**Waveforms** at `phi = phi_k`:

| Waveform | Formula | Notes |
| --- | --- | --- |
| Sine | `sin(2 * pi * phi)` | Pure fundamental, starts at 0 with positive slope. |
| Square | `phi < 0.5 ? +1 : -1` | 50% duty cycle; odd-integer harmonics of `f_k`. |
| Triangle | `1 - 4 * abs(phi - 0.5)` | Piecewise-linear; odd harmonics falling as `1/m^2`, closer to sine. |
| Saw | `2 * phi - 1` | Rising ramp from -1 to +1; all harmonics falling as `1/m`, closer to square. |
| White Noise | `2 * hash2(mod(n, 65536), floor(n / 65536) + 17 * k) - 1` | Deterministic uniform noise in [-1, 1) from the DSL hash; frequency only gates the tone on/off; each active tone contributes an independent noise stream. `hash2` is sampled on bounded coordinates so quality does not degrade at large `n`. |

**Mix.**

```text
acc(n, c) = sum over k = 1..5 of (f_k > 0 ? w_k(n) : 0)
y(n, c) = acc(n, c) * g
```

The dry input `sample` is ignored: `out` is overwritten with `y`, matching the documented behavior that original layer audio is not passed through. The host clamps and quantizes the result to PCM16 (`round(clamp(y, -1, 1) * 32767)`). With `N` active tones of peak magnitude 1, keeping `level <= 100 / N` guarantees `|y| <= 1`; higher Level values may clip as Adobe warns. Level 0, or all five frequencies at 0, produces digital silence.

## Presets

| Preset | Waveform | Frequencies (Hz) | Level | Purpose |
| --- | --- | --- | --- | --- |
| `submarine_rumble` | Sine | 40, 60, 0, 0, 0 | 40% | Low two-tone rumble (headroom-safe: 100/2 = 50%). |
| `telephone_ring` | Sine | 440, 480, 0, 0, 0 | 40% | Two-tone telephone ring. |
| `siren` | Triangle | 660, 880, 1100, 0, 0 | 30% | Three-tone siren cluster (100/3 = 33.3%). |
| `laser_blast` | Square | 900, 1400, 2200, 3300, 0 | 20% | Harsh four-tone square cluster (100/4 = 25%). |
| `a_major_chord` | Sine | 440, 554.37, 659.25, 880, 1108.73 | 20% | Full five-tone A major chord at the documented 100/5 recommendation. |
| `white_noise_hiss` | White Noise | 440 (enabled), 0, 0, 0, 0 | 20% | One deterministic white-noise stream as constant hiss/static. |
| `saw_chord` | Saw | 220, 330, 440, 660, 0 | 20% | Four-tone saw-wave chord. |

## Limits and runtime

- NinoCut SDK/CLI 1.7.0 audio plugin ABI `ninocut.audio-effect/v1` (`effect.media = "audio"`, no inputs/output, `process_audio` export).
- Host audio limits: up to 16,000,000 interleaved input samples (default `max_audio_samples`), 1-8 channels, 8,000-192,000 Hz sample rate. Output keeps the input channel count, frame count, and sample rate.
- DSL resources: one `audio` block, 5 state floats (20 bytes, exact match with `effect.state_bytes = 20`), zero buffers, zero functions, zero passes. Fuel is constant per sample and grows linearly with active tones (at most five).
- Determinism: identical input metadata and parameters produce identical samples; white noise is hash-based and stateless across calls in `n`, while oscillator phases persist in state. State is retained only after a successful call and reset by the host.
- Frequencies above Nyquist are not filtered or band-limited; as in Adobe's description of naive waveform shapes, Square, Triangle and Saw carry their documented harmonics and will alias near `sr / 2`.

## Build

```powershell
& 'D:\fx\ninocut-sdk-v1.7.0\plugin-sdk\Build.exe' --dir plugins\tone --check --json
& 'D:\fx\ninocut-sdk-v1.7.0\plugin-sdk\Build.exe' --dir plugins\tone --json
```

License: MIT. Clean-room implementation written from public documentation; no third-party assets or source code.
