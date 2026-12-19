# Compressor

NinoCut MainFX audio effect `com.themikudev.mainfx.compressor` (ABI `ninocut.audio-effect/v1`, catalog `fx-native-compressor`).

Dynamic range compressor modelled clean-room on the After Effects 27.0.1 Audio > Compressor documentation: audio above Threshold is compressed according to Ratio, Knee smooths the onset at the threshold, Attack and Release set the envelope ballistics, Auto Release calculates the release time automatically and disables manual Release, Makeup Gain restores level, and Output Limit acts as a final limiter.

## After Effects reference
After Effects 27.0.1 -> Audio -> Compressor (catalog `fx-native-compressor`). Adobe documents Threshold (-16 dB default, -60..0 dB), Ratio (3:1 default, 0.4:1..30:1), Knee (15 dB default, 0..30 dB), Attack (6 ms default, 0..400 ms), Release (440 ms default, 1..4000 ms, disabled when Auto Release is on), Auto Release (on by default), Makeup Gain (-30..+30 dB) and Output Limit (-30..0 dB). Adobe does not document defaults for Makeup Gain and Output Limit; neutral 0 dB values are chosen here. The internal Adobe algorithm is undocumented; all formulas below are this plugin's clean-room definition.

## Parameters
| Name | Type | Default | Range | Description |
| --- | --- | --- | --- | --- |
| threshold_db | float | -16 | -60..0 dB | Level where compression begins; audio below stays untouched. |
| ratio | float | 3 | 0.4..30 (x:1) | Input/output dB ratio above threshold; values below 1 boost above threshold. |
| knee_db | float | 15 | 0..30 dB | Soft-knee width around the threshold; 0 = hard knee. |
| attack_ms | float | 6 | 0..400 ms | Time constant for increasing gain reduction; 0 ms = instant. |
| release_ms | float | 440 | 1..4000 ms | Time constant for decreasing gain reduction; ignored when Auto Release is on. |
| auto_release | bool | true | on/off | Derives release time automatically from the excess level and disables manual Release. |
| makeup_gain_db | float | 0 | -30..30 dB | Output gain applied after compression. |
| output_limit_db | float | 0 | -30..0 dBFS | Final peak limiter ceiling. |

## Presets
| Name | Description |
| --- | --- |
| gentle_glue | Gentle 2:1 bus glue with slow attack and automatic release. |
| dialogue | Fast 3:1 speech compression with automatic release and modest makeup. |
| vocal_punch | 4:1 vocal compression with manual release and added presence. |
| drum_smash | Heavy 8:1 peak compression with 1 ms attack. |
| broadcast_limit | 20:1 hard-knee limiting with instant attack and -1 dB output ceiling. |
| slow_leveling | Wide-knee 2.5:1 leveling with long attack and release. |

## Clean-room formulas
Deterministic per sample buffer, per channel (channels are processed independently), frame by frame with channels inside each frame.

1. **Detector.** `L = 20*log10(max(|sample|, 1e-9)) = 8.685889638 * ln(max(|sample|, 1e-9))` dBFS; `over = L - threshold_db`.
2. **Static gain computer (branchless quadratic soft knee).** With `half = knee_db/2`, `t = clamp(over + half, 0, knee_db)` and `curve = t*t / max(2*knee_db, 1e-6) + max(over - half, 0)`, the target gain reduction is `target = (1 - 1/ratio) * curve` dB. For `|over| < half` this equals the standard `(1 - 1/ratio) * (over + half)^2 / (2*knee)`; for `over >= half` it equals `(1 - 1/ratio) * over`; below the knee it is 0. With `knee_db = 0` it reduces to `(1 - 1/ratio) * max(over, 0)` (hard knee). Ratio < 1 gives negative reduction (boost above threshold).
3. **Envelope coefficients.** `x = 1 / max(T*0.001*sr, 1e-6)` and `coef = 1 / (1 + x + 0.5*x*x)` (2nd-order rational approximation of `exp(-x)`; for `attack_ms >= 1 ms`, `x <= 0.125` across the allowed 8 kHz..192 kHz range with error < 0.05%, and smaller attack times give larger `x` with the coefficient approaching 0, i.e. nearly instant attack).
   - Attack: `T = attack_ms`; 0 ms gives `coef = 0` (instant attack).
   - Manual release: `T = release_ms`.
   - Auto Release: `b = clamp(floor(0.1714285714 * max(over, 0)), 0, 8)`, `T = 80 + 140*b` ms. This is the documented clean-room release law `T = clamp(80 + 24*max(over, 0), 80, 1200)` ms evaluated as 9 coefficient buckets at 80, 220, 360, 500, 640, 780, 920, 1060 and 1200 ms.
4. **Ballistics in gain-reduction dB.** `env` starts at 0 per channel. If `target > env`: `env += (1 - attack_coef) * (target - env)`, else `env += (1 - release_coef) * (target - env)`.
5. **Makeup gain.** Linear gain `10^((makeup_gain_db - env)/20) = exp(z/32)^32` with `z = (makeup_gain_db - env) * ln(10)/20`; `exp(z/32)` uses a degree-6 Taylor polynomial on `|z/32| <= 0.5` (max argument in range, relative error < 0.002%) followed by five squarings. Output before limiting is `y = sample * gain`.
6. **Output limiter.** Ceiling `C = 10^(output_limit_db/20)` (fast exp as above). Required reduction `r_target = max(1 - C / max(|y|, 1e-9), 0)`; instantaneous attack, 50 ms one-pole release: `x_lim = 1/(0.050*sr)`, `c_lim = 1/(1 + x_lim + 0.5*x_lim^2)`, `r_smooth = c_lim*r_prev + (1 - c_lim)*r_target`, `r = max(r_target, r_smooth)`. Final output `y * (1 - r)`. Fresh state 0 means unity gain; the result is inherently bounded by `+/-C`.

## State and limits
- Persistent state: `state env[8]; state lim[8];` = 16 floats = 64 bytes (`effect.state_bytes = 64`), well below the 1 MiB / 65,536-float / 32-array limits. `env` holds gain reduction in dB, `lim` holds limiter gain reduction 0..1, one slot per channel (host supports 1..8 channels).
- No buffers, loops, taps, extra inputs or passes; O(1) work per sample. All parameters are read directly from the typed parameter blob each sample; no parameter caching state is needed.
- Host audio limits: max 16,000,000 interleaved samples, 8,000..192,000 Hz, 1..8 channels, per-call fuel 200,000,000. Measured fuel is about 630 per interleaved sample: the 0.5 s stereo 48 kHz test file (48,000 samples) uses ~30.3M fuel, and a 3 s stereo 48 kHz file (288,000 samples) uses ~181.9M fuel and succeeds. At 48 kHz stereo the 200M fuel budget therefore allows roughly 3.3 s per call; longer files can exhaust fuel even though the host sample limit is higher.
- Output is written as PCM16 WAV by `ninocut audio effect`; Output Limit at 0 dB keeps peaks within full scale.

## Build
`Build.exe --dir plugins\compressor --check --json` then `Build.exe --dir plugins\compressor --json`. License MIT. Original NinoCut DSL v3 audio implementation, no third-party assets or source code.
