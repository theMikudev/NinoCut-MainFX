# Stereo Mixer

NinoCut MainFX audio effect `com.themikudev.mainfx.stereo_mixer` (catalog `fx-native-stereo-mixer`). Clean-room NinoCut DSL v3 audio remake of the After Effects 27.0.1 native Audio effect **Stereo Mixer** (`effect.media = "audio"`, ABI `ninocut.audio-effect/v1`, `process_audio`).

## After Effects reference

The official After Effects audio-effects documentation states: the Stereo Mixer effect mixes the left and right channels of layer audio and pans the entire signal from one channel to the other. **Invert Phase** inverts the phase of both channels of the stereo signal (to prevent two sounds at the same frequency from canceling each other out). Official docs name no other individual controls and publish no internal formulas; the remaining controls below are a documented clean-room model of the described mixing/panning behavior ("stereo channel level/pan mixing, audio-only DSP").

## Clean-room signal model (per sample frame)

Inputs: `L = input_at(0, frame)`, `R = input_at(1, frame)` (for mono input, `L = R = sample`).

1. Channel gains: `a = left_level / 100`, `b = right_level / 100`
   `L1 = L * a`, `R1 = R * b`
2. Stereo-to-mono blend: `m = mono_mix / 100`, `M = 0.5 * (L1 + R1)`
   `Lm = mix(L1, M, m)`, `Rm = mix(R1, M, m)`
3. Constant-power balance pan: `p = pan / 100` (clamped -1..1), `theta = (p + 1) * pi / 4`
   `gL = sqrt(2) * cos(theta)`, `gR = sqrt(2) * sin(theta)` (gL = gR = 1 at center, 0 on the opposite side at hard pan, sqrt(2) on the panned side; `gL^2 + gR^2 = 2`)
   `Lp = Lm * gL`, `Rp = Rm * gR`
4. Output gain and phase: `g = output_gain / 100`, `s = invert_phase ? -1 : +1`
   `out_left = Lp * g * s`, `out_right = Rp * g * s`

Channel handling:

- **Stereo or wider (channels >= 2):** output channels 0 (left) and 1 (right) are computed as above using `input_at`. Channels 2..7 pass through unchanged. Channel 0 uses the left path, channel 1 the right path.
- **Mono (1 channel):** the single input is mirrored to L and R, processed through the same stages, and the mono output is the average of the panned pair: `out = 0.5 * (Lm * gL + Rm * gR) * g * s` (identity at center with default params; 0.707x amplitude at hard pan).
- **Invert Phase** negates the stereo pair (both output channels), and with stereo content the mono sum of the inverted output is the negated mono sum.

The host converts the f32 result to PCM16 with `round(clamp(x, -1, 1) * 32767)`; values beyond +/-1 are clipped by the host.

## Parameters

| Name | Type | Default | Range | Description |
| --- | --- | --- | --- | --- |
| invert_phase | bool | false | false/true | Negates both stereo channels (phase inversion). |
| left_level | float | 100 | 0..200 (%) | Gain on the left input channel before mixing. |
| right_level | float | 100 | 0..200 (%) | Gain on the right input channel before mixing. |
| mono_mix | float | 0 | 0..100 (%) | 0 = stereo unchanged, 100 = both channels become (L+R)/2. |
| pan | float | 0 | -100..100 (%) | Balance pan: -100 hard left, 0 center, +100 hard right. |
| output_gain | float | 100 | 0..400 (%) | Final output level. |

Defaults (`invert_phase=false`, both levels 100%, mono_mix 0%, pan 0%, output_gain 100%) are the neutral identity mix.

## Presets

| Preset | Parameters | Intent |
| --- | --- | --- |
| center | defaults | Neutral center mix (identity). |
| mono_center | mono_mix=100 | Mono sum on both channels. |
| hard_left | mono_mix=100, pan=-100, output_gain=70.71 | Whole signal folded to mono and panned hard left at ~unity peak. |
| hard_right | mono_mix=100, pan=100, output_gain=70.71 | Whole signal folded to mono and panned hard right at ~unity peak. |
| phase_invert | invert_phase=true | Phase-inverted stereo at center. |
| mono_phase_flip | invert_phase=true, mono_mix=100, output_gain=70.71 | Inverted mono sum on both channels at -3 dB. |

## Limits and runtime behavior

- Stateless: no `state` arrays, no buffers, `state_bytes` = 0; output depends only on the current input frame and parameters.
- ABI `ninocut.audio-effect/v1` exports `process_audio`; one top-level `audio` block; no inputs/output/passes/shader (audio manifest).
- Audio host limits: up to 16,000,000 interleaved samples (default `max_audio_samples`), 8000..192000 Hz, 1..8 channels; PCM16 WAV output.
- Fixed per-sample work: 2 `input_at` reads (stereo), 2 trig calls, no loops, no memory besides the f32 samples.
- Parameters are compiled at frame 0 for one-shot `audio effect`; presets apply first, `--effect-params` JSON overrides on top.

## Build

`Build.exe --dir plugins\stereo_mixer --check --json` then `Build.exe --dir plugins\stereo_mixer --json`. License MIT. Original NinoCut DSL v3 audio implementation, no third-party assets or copied source code.
