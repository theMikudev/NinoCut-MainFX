# Bass & Treble

NinoCut MainFX audio effect `com.themikudev.mainfx.bass_treble` (catalog id `fx-native-bass-treble`).

Clean-room remake of the native After Effects audio effect "Bass & Treble". Adobe documents only the overall behavior: the effect boosts (increases) or cuts (decreases) the low frequencies (bass) and the high frequencies (treble) of layer audio, and recommends Parametric EQ for finer frequency shaping. Individual controls and internal formulas are undocumented, so this implementation uses a documented clean-room design: two cascaded first-order tone shelves (low shelf then high shelf) built from TPT / bilinear one-pole lowpass sections with exact prewarped corner frequencies, plus a post-filter output trim.

## After Effects reference
After Effects 27.0.1 -> Audio Effects -> Bass & Treble. Research status: DOCUMENTED (overall boost/cut behavior only). Audio-only; no image channels, alpha, or color space behavior. "Multi-frame rendering" flags from Adobe's effect list do not apply to NinoCut's audio WASM effect.

## Parameters
| Name | Type | Default | Range | Description |
| --- | --- | --- | --- | --- |
| bass | float | 0.0 dB | -24..24 dB | Low-frequency shelf gain (boost/cut). |
| treble | float | 0.0 dB | -24..24 dB | High-frequency shelf gain (boost/cut). |
| bass_frequency | float | 200 Hz | 60..600 Hz | Low-shelf corner frequency (clamped to 20 Hz..0.45 x sample rate). |
| treble_frequency | float | 4000 Hz | 1500..12000 Hz | High-shelf corner frequency (clamped to 20 Hz..0.45 x sample rate). |
| output_gain | float | 0.0 dB | -24..24 dB | Post-filter output trim. |

All parameters are fixed for one `audio effect` run (the CLI compiles params at frame 0). Channels are processed independently with identical coefficients.

## Clean-room formulas
Let `Fs` be the sample rate in Hz. Corner frequencies are clamped to `[20, 0.45*Fs]` so the bilinear prewarp stays stable for every supported rate (8000..192000 Hz).

Coefficient precompute (once per `process_audio` call, on frame 0 channel 0):

- `w = pi * fc / Fs`, `g = tan(w)`, `c = g / (1 + g)` for each band (`c_lo`, `c_hi`).
- Gain offsets: `g_lo = 10^(bass/20) - 1 = exp(bass * 0.11512925464970229) - 1`, `g_hi = 10^(treble/20) - 1` (same constant).
- Output trim: `G_out = 10^(output_gain/20) = exp(output_gain * 0.11512925464970229)`.

TPT one-pole lowpass (per channel, state `s`; input `u`, output `y_lp`):

- `v = (u - s) * c`
- `y_lp = v + s`
- `s <- y_lp + v`

This is the exact bilinear one-pole `H_lp(z) = c * (1 + z^-1) / (1 - (1 - 2c) * z^-1)` with its -3 dB corner at `fc` (magnitude 1 at DC, 0 at Nyquist).

Signal path (states `lp_lo` and `lp_hi` per channel):

- Low shelf: `y_lo = LP_lo(x)`, `y_mid = x + g_lo * y_lo`. Gain is `1 + g_lo = 10^(bass/20)` at DC (0 Hz), 0 dB at Nyquist, broad 6 dB/oct transition.
- High shelf: `y_hp = LP_hi(y_mid)`, `y_out = (y_mid + g_hi * (y_mid - y_hp)) * G_out`. The highpass remainder `y_mid - y_hp` has gain 1 at Nyquist, so the shelf reaches `10^(treble/20)` at Nyquist, 0 dB at DC.
- Flat fast path: when `bass == 0` and `treble == 0`, no filter state is touched and `out = x * G_out` (exact identity for 0 dB output trim). When only one band is 0 dB, its shelf is skipped because `g = 0` is an exact identity.

The host clamps f32 output to [-1, 1] and converts with `round(clamp(x,-1,1)*32767)` to PCM16 on `audio effect`; boost presets can therefore clip on hot material, so trim with `output_gain` or use moderate boosts.

## State, buffers, and limits
- Persistent `state` (64 bytes, 16 floats): `lp_lo[8]` and `lp_hi[8]` hold one lowpass state per channel per band across `process_audio` calls (host supports 1..8 channels). Fresh instances start zeroed.
- `buffer kbuf[8]`: zeroed per `process_audio` call; stores `c_lo`, `g_lo`, `c_hi`, `g_hi`, `G_out` computed once on frame 0 channel 0 so per-sample coefficient reads stay cheap.
- Host audio limits: up to 16,000,000 interleaved samples per call, 1..8 channels, 8000..192000 Hz. The audio fuel budget is 200,000,000 per call; measured on the 0.5 s stereo 48 kHz test file, cost is about 110 fuel per interleaved sample for the flat bypass, about 250 for a single active band, and about 388 for both bands. Within one 200M-fuel call that covers roughly 19 s (flat), 8 s (single band) or 5 s (both bands) of 48 kHz stereo, about double for mono, so longer files should be split into chunks.
- Audio-only DSL: no inputs/output/passes/shaders; no image channels or color spaces.

## Presets
| Preset | bass | treble | bass_frequency | treble_frequency | output_gain |
| --- | --- | --- | --- | --- | --- |
| flat | 0 | 0 | 200 | 4000 | 0 |
| bass_boost | +8 | 0 | 200 | 4000 | 0 |
| treble_boost | 0 | +9 | 200 | 4000 | 0 |
| loudness | +6 | +6 | 150 | 5000 | 0 |
| warm | +4 | -3 | 250 | 3500 | 0 |
| bright | -2 | +7 | 200 | 6000 | 0 |
| tone_cut | -9 | -9 | 200 | 4000 | 0 |

## Build and use
```powershell
Build.exe --dir plugins\bass_treble --check --json
Build.exe --dir plugins\bass_treble --json
ninocut audio effect input.wav output.wav --plugin com.themikudev.mainfx.bass_treble --effect-preset bass_boost --session-id <ID> --json
```

License MIT. Original NinoCut DSL v3 audio implementation from public documentation; no third-party assets or source code.
