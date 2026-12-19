# Reverb

NinoCut MainFX audio effect com.themikudev.mainfx.reverb (catalog fx-native-reverb, ABI ninocut.audio-effect/v1).

Clean-room 1:1 remake of the After Effects 27.0.1 Audio effect Reverb. The effect simulates a spacious or acoustically live interior by simulating random reflections of a sound off a surface. Reverb Time, Diffusion, Decay and Brightness shape the simulated space and its reflections, while Dry Out and Wet Out set how much of the original (dry) and reverberated (wet) sound reaches the output.

## After Effects reference
- After Effects 27.0.1 -> Audio -> Reverb (catalog fx-native-reverb). Documented controls: Reverb Time (ms; average time between the original audio and the reverberated audio), Diffusion (how much the effect scatters the original audio), Decay (how long the effect takes to subside; higher = larger space), Brightness (how much detail is preserved; high = live, highly reflective acoustics), Dry Out and Wet Out (original vs. reverberated amount, %).
- Adobe does not publish defaults, ranges or formulas for this effect. All defaults, ranges and equations below are the documented clean-room choices of this implementation.
- No third-party source code or assets were used.

## Parameters
| Name | Type | Default | Range | Unit | Description |
| --- | --- | --- | --- | --- | --- |
| reverb_time | float | 60 | 0..300 | ms | Average time between original and reverberated audio; wet pre-delay length in samples = min(16384, round(reverb_time * sample_rate / 1000)). |
| diffusion | float | 50 | 0..100 | % | Scatter amount; allpass coefficient g = 0.72 * diffusion / 100 (input and output diffusers). |
| decay | float | 50 | 0..100 | % | Tail length; RT60 seconds = 0.12 + 5.88 * d * sqrt(d) with d = decay / 100, i.e. 0.12 + 5.88 * (decay/100)^1.5 (0.12 s .. 6.0 s). |
| brightness | float | 50 | 0..100 | % | Detail kept in the tail; feedback lowpass coefficient damp = (1 - brightness/100) * 0.92. |
| dry_out | float | 50 | 0..100 | % | Dry (original) output gain. |
| wet_out | float | 50 | 0..100 | % | Wet (reverberated) output gain. |

Parameter values are validated by the host against the declared min/max before the plugin runs (out-of-range values are rejected with `invalid_argument`), so the DSL uses them directly without redundant clamps.

## Clean-room signal flow / formulas
1. Pre-delay ("Reverb Time"): the input is written into a 16384-sample ring per stereo channel (4 state arrays of 4096 each). With wp = fpos mod 16384 and D_pre = pre_len, the read position is rp = wp - D_pre, plus 16384 when negative (read before write). D_pre < 0.5 bypasses the delay. With D_pre = 16384 the read returns the oldest sample.
2. Input diffusion allpass (Schroeder allpass, delay D_a1 = round(251 * s), coefficient g): read = line[p]; v = x + g * read; line[p] = v; y = read - g * v. The feedforward term -g * x gives the allpass its immediate diffusion tap.
3. Six parallel lowpass-feedback combs per channel with base delay lengths (at 48 kHz, scaled by s = clamp(sample_rate / 48000, 0.25, 2.0) and rounded): 911, 1033, 1181, 1303, 1427, 1559 samples. For comb i, with p = fpos mod D_i, q = p - 1 (wrapped to D_i - 1 when p = 0):
   - delayed sample d_i = line_i[p] (read before writing)
   - loop input u_i = y_diffused + gfb_i * d_i
   - lowpass feedback: w_i = (1 - damp) * u_i + damp * line_i[q]; line_i[p] = w_i
   The comb lowpass state is the previously written slot of the same comb line, so no separate filter-state array is needed. The written sample equals the lowpassed loop input delayed by one sample; each recirculation applies the lowpass again, so the tail darkens progressively when brightness is low.
4. Comb feedback gain: gfb_i = exp(k * D_i) with k = -3 ln(10) / (RT60 * sample_rate) = -6.9077553 / (RT60 * sample_rate), the standard Schroeder RT60 feedback law. The exponential is evaluated with the Pade [3/3] approximant: for x = k * D_i, gfb_i = (120 + 60x + 12x^2 + x^3) / (120 - 60x + 12x^2 - x^3). At 48 kHz the worst case is x = -1.87 (decay 0, D = 1559), where the approximant gives 0.15404 vs exp(-1.87) = 0.15415 (< 0.1% error); at 8 kHz with the 0.25x length clamp |x| <= 2.81 and the error stays below 2%. The approximation is always in (0, 1), so every comb is strictly stable.
5. Comb sum = (d0 + d1 + d2 + d3 + d4 + d5) / 6.
6. Output diffusion allpass: same allpass form and coefficient g with base delay D_a2 = round(421 * s). Its output is the wet signal.
7. Mix: output = dry * dry_out/100 + wet * wet_out/100, where dry is the current input sample.
8. Channels: channel 0 uses network L, channel 1 uses network R, each with independent pre-delay rings, allpass lines and comb lines. Channels 2..7 do not allocate extra networks; they output dry * dry_out/100 + wet_avg * wet_out/100 where wet_avg = 0.5 * (wet L + wet R) of the current frame.
9. Ring positions: fpos = frame counter (see Persistent state) and pos = mod(fpos, D). With integer frame indices below 2^24 (host limit: 16,000,000 interleaved samples), f32 division in mod() cannot cross an integer boundary and the remainder is exact.

## Persistent state
All delay lines and the frame counter live in persistent `state` arrays: effect.state_bytes = 260480 = 4 * 65120 floats, 25 state arrays, each <= 4096 floats:
- meta[8] = 8 floats: meta[0] = cumulative frames processed so far (updated by 1 on channel 0 of each frame using the pre-increment value), meta[1] = wet L of the current frame, meta[2] = wet R of the current frame (indices 3..7 unused).
- 8 pre-delay arrays pdL0..pdL3 / pdR0..pdR3 of 4096 floats = 32768 floats (16384 samples per channel).
- 12 comb arrays cL0..cL5 / cR0..cR5: sizes 1822, 2066, 2362, 2606, 2854, 3118 = 14828 floats per channel = 29656 floats.
- 4 allpass arrays aL0[502], aL1[842], aR0[502], aR1[842] = 2688 floats.
Total 8 + 32768 + 29656 + 2688 = 65120 floats (260480 bytes, limit 1048576 bytes).
Because the frame counter is stored in meta[0], sequential process_audio calls on the same WasmEffect instance continue the delay lines seamlessly: the first call starts at 0, and each call appends its frames at the current counter value.

## Limits
- Sample rates 8000..192000 Hz, 1..8 channels, up to 16,000,000 interleaved input samples (host limits).
- Base delay lengths scale with clamp(sample_rate / 48000, 0.25, 2.0): the times stay constant from 12 kHz to 96 kHz; below 12 kHz they shorten (s = 0.25) and above 96 kHz they shorten with 1/sample_rate (s = 2.0). The longest comb array is 2 * 1559 = 3118 samples <= 4096.
- The pre-delay ring holds 16384 samples per channel, so effective Reverb Time saturates at 16384 / sample_rate seconds (341 ms at 48 kHz, 170 ms at 96 kHz, 85 ms at 192 kHz). The 300 ms maximum stays unclamped at 44.1 kHz and 48 kHz; at 96 kHz Reverb Time values above ~170 ms clamp to the ring capacity; at 192 kHz above ~85 ms.
- Comb feedback gain is strictly below 1 (gfb <= 1, equal only in the limit decay -> 0 with D -> 0) and the feedback lowpass gain is <= 1, so every comb is stable for every parameter combination and sample rate. No limiter is applied inside the effect: with decay near 100% and wet_out high the output can exceed +/-1 and is clamped to PCM16 by the host (round(clamp(x,-1,1) * 32767)).
- Fuel: audio processing has a 200,000,000 fuel budget per call. Measured on NinoCut 1.7.0: 0.5 s stereo 48 kHz = ~78.5M fuel, 1 s mono 48 kHz = ~79.7M fuel (~3300 fuel per stereo frame, ~1650 per channel-frame at 48 kHz), independent of preset. Clips up to roughly 1.2 s of 48 kHz stereo (or 2.5 s mono) fit the budget; longer clips exhaust the host fuel budget.
- Deterministic: no hash, noise or clock use; output depends only on input samples and parameter values.

## Parameter behavior notes
- diffusion = 0 makes both allpasses pure delays (g = 0, no scatter); diffusion = 100 sets g = 0.72.
- decay = 0 gives RT60 = 0.12 s (short, tight response); decay = 100 gives RT60 = 6.0 s.
- brightness = 100 removes feedback damping (damp = 0, fully bright tail); brightness = 0 gives damp = 0.92 (heavily darkened tail, each pass keeps 8% of the delayed highs).
- reverb_time = 0 bypasses the pre-delay; the first wet response then arrives after the shortest comb line (911 samples at 48 kHz, ~19 ms), because the allpass feedforward taps only reach the comb outputs through the comb lines.
- dry_out = 0, wet_out = 0 yields silence; wet_out = 0 yields pure dry scaling.

## Presets
| Preset | reverb_time | diffusion | decay | brightness | dry_out | wet_out |
| --- | --- | --- | --- | --- | --- | --- |
| small_room | 25 | 40 | 28 | 65 | 70 | 30 |
| large_hall | 120 | 85 | 82 | 65 | 35 | 65 |
| cathedral | 280 | 95 | 100 | 45 | 20 | 80 |
| lush_plate | 40 | 90 | 70 | 90 | 40 | 60 |
| dark_chamber | 70 | 55 | 55 | 15 | 55 | 45 |
| wet_only | 80 | 75 | 75 | 80 | 0 | 100 |

## Build and test
```powershell
& 'D:\fx\ninocut-sdk-v1.7.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\reverb' --check --json
& 'D:\fx\ninocut-sdk-v1.7.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\reverb' --json
```
License MIT.
