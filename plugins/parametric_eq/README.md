# Parametric EQ (native After Effects Audio effect)

NinoCut MainFX audio effect `com.themikudev.mainfx.parametric_eq` (ABI `ninocut.audio-effect/v1`, catalog `fx-native-parametric-eq`).

Clean-room remake modelled on the After Effects 27.0.1 Audio > Parametric EQ documentation: audio-only equalization with up to three bands. Each band has Band Enabled, Frequency (center of the band), Bandwidth (width of the band) and Boost/Cut (positive values boost, negative values cut). The After Effects panel draws a combined frequency-response graph with band 1 red, band 2 green and band 3 blue; that graph is a UI aid and has no audio counterpart here.

## After Effects reference
After Effects 27.0.1 -> Audio -> Parametric EQ (catalog `fx-native-parametric-eq`). Adobe documents the three-band control set (Band Enabled, Frequency, Bandwidth, Boost/Cut), the boost/cut sign convention and the response-graph band colors. Adobe does not publish numeric defaults, ranges, units or the internal filter algorithm. Clean-room choices made here: Frequency 20..20000 Hz (defaults 100 / 1000 / 8000 Hz), Bandwidth 0.1..5.0 octaves (default 1.0), Boost/Cut -18..+18 dB (default 0 dB), Band Enabled on for all three bands. The formulas below are this plugin's clean-room definition.

## Parameters
| Name | Type | Default | Range | Description |
| --- | --- | --- | --- | --- |
| band1_enabled | bool | true | on/off | Activates band 1 (low band, red in AE). |
| band1_frequency | float | 100 | 20..20000 Hz | Center frequency of band 1. |
| band1_bandwidth | float | 1.0 | 0.1..5.0 octaves | Width of band 1. |
| band1_boost_cut | float | 0 | -18..+18 dB | Boost (positive) or cut (negative) at band 1 center. |
| band2_enabled | bool | true | on/off | Activates band 2 (mid band, green in AE). |
| band2_frequency | float | 1000 | 20..20000 Hz | Center frequency of band 2. |
| band2_bandwidth | float | 1.0 | 0.1..5.0 octaves | Width of band 2. |
| band2_boost_cut | float | 0 | -18..+18 dB | Boost or cut at band 2 center. |
| band3_enabled | bool | true | on/off | Activates band 3 (high band, blue in AE). |
| band3_frequency | float | 8000 | 20..20000 Hz | Center frequency of band 3. |
| band3_bandwidth | float | 1.0 | 0.1..5.0 octaves | Width of band 3. |
| band3_boost_cut | float | 0 | -18..+18 dB | Boost or cut at band 3 center. |

All four controls exist once per band (12 parameters total). The float controls are animatable; the Band Enabled toggles are static booleans. With every Boost/Cut at 0 dB (the defaults and the `flat` preset) every band is bypassed and the plugin passes the decoded f32 samples through unchanged (unity gain); the final PCM16 WAV then differs from the source only by the host's PCM16 -> f32 -> PCM16 conversion rounding.

## Presets
| Name | Description |
| --- | --- |
| flat | All three bands enabled at 0 dB: neutral unity response. |
| bass_boost | Band 1 at 100 Hz, +6 dB, 1.5 octaves; bands 2 and 3 disabled (boost lows to bring up bass). |
| beep_cut | Band 2 at 1 kHz, -15 dB, 0.25 octaves; bands 1 and 3 disabled (isolate and cut an unwanted beep). |
| presence_boost | Band 2 at 3 kHz, +4.5 dB, 1.0 octave; bands 1 and 3 disabled. |
| air_boost | Band 3 at 10 kHz, +6 dB, 1.5 octaves; bands 1 and 2 disabled. |
| smile_curve | Band 1 80 Hz +4 dB, band 2 800 Hz -3 dB, band 3 8 kHz +4 dB. |

## Clean-room formulas
For each band k in 1..3 with enabled flag E_k, frequency f_k (Hz), bandwidth BW_k (octaves) and gain G_k (dB):

1. Effective center: `fc = clamp(f_k, 20, 0.49 * sr)` where `sr` is the sample rate (so frequencies above Nyquist are limited to 0.49 x sample rate).
2. Angular frequency: `w0 = 2*pi*fc/sr`, with `cos w0` and `sin w0`.
3. Linear peak amplitude: `A = 10^(G_k/40) = exp2(G_k * 0.08304820237218405)`.
4. Quality factor from bandwidth in octaves (RBJ Audio EQ Cookbook): `Q = sqrt(2^BW_k) / max(2^BW_k - 1, 1e-6)`. Examples: 0.25 oct -> 5.81, 1 oct -> 1.414, 1.5 oct -> 0.94, 5 oct -> 0.182.
5. `alpha = sin(w0) / (2Q)`, `a0 = 1 + alpha/A`.
6. Normalized RBJ peaking-EQ coefficients (stored per band as `b0, b1, b2, a2`; `a1` equals `b1`):
   - `b0 = (1 + alpha*A) / a0`
   - `b1 = (-2*cos w0) / a0`
   - `b2 = (1 - alpha*A) / a0`
   - `a1 = b1`
   - `a2 = (1 - alpha/A) / a0`
   The transfer function `H(z) = (b0 + b1 z^-1 + b2 z^-2) / (1 + a1 z^-1 + a2 z^-2)` has gain `A^2 = 10^(G_k/20)` (i.e. G_k dB) at `fc`, tends to unity gain (0 dB) far below and above `fc`, and is exactly unity for all frequencies when G_k = 0.
7. Per sample, bands are cascaded in order 1 -> 2 -> 3. Each active band (E_k >= 0.5 and G_k != 0) runs a transposed Direct Form II biquad per channel (`x` = input, `s1`/`s2` = delay state, `y` = output):
   - `y = b0*x + s1`
   - `s1' = b1*x - b1*y + s2`
   - `s2' = b2*x - a2*y`
8. Inactive bands (disabled or 0 dB gain) are bypassed and add zero latency and zero gain error. Their delay memory is cleared at the start of each call, so activating a band always starts from rest. Channels are independent: no cross-channel coupling, stereo/multichannel material is filtered per channel.

## State and limits
- Persistent state: `state eq_filter[48]; state eq_coef[12];` = 60 floats = 240 bytes (`effect.state_bytes = 240`), well within the 1 MiB, 32 arrays and 65536 floats limits.
- `eq_filter[0..47]` holds the per-channel delay state for 8 channels x 3 bands x 2 slots at index `channel*6 + band*2 + slot` and persists across calls of the same instance.
- `eq_coef[0..11]` holds `b0, b1, b2, a2` for bands 1..3 (indices `(band-1)*4 + 0..3`). Because parameters are constant for a whole `process_audio` call, the coefficients are designed once on the first sample of each call (`index == 0 && channel == 0`) and reused for every sample and channel; they are recomputed on the next call, so changed parameters or sample rate always take effect.
- No DSL buffers or extra inputs; per-sample work is O(1): loop overhead, parameter activity checks per band and 8 state accesses per active band (4 coefficients, 2 delay reads, 2 delay writes).
- Measured with NinoCut 1.7.0 on 0.5 s stereo 48 kHz PCM16 (48,000 interleaved samples, 200M fuel budget): 7.47M fuel (flat / default, all bands bypassed), 19.95M fuel (one active band), 44.91M fuel (three active bands).
- Host audio limits: 1..8 channels, 8000..192000 Hz, max 16,000,000 interleaved samples per call, 200M fuel per call. Output is finite f32 (host PCM16 conversion rounds and clamps to [-1, 1]).
- Boost/Cut up to +18 dB can push loud material above full scale; there is no output limiter in this effect, so PCM16 clipping is possible on such settings. Within the 200M fuel budget a single call covers roughly 13 s of stereo 48 kHz audio with all bands bypassed, about 5 s with one active band and about 2.2 s with all three bands active; longer material has to be processed in chunks/calls (delay state persists on the same instance, coefficients are redesigned per call).
- Not included: drawing the frequency-response graph (this plugin outputs audio only), shelving or pass filters beyond the three peaking bands, mid/side processing, and spectrum analysis.

## Build
`Build.exe --dir plugins\parametric_eq --check --json` then `Build.exe --dir plugins\parametric_eq --json`.
