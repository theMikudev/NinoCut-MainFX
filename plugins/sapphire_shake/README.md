# Shake

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_shake`. Clean-room remake of Boris FX Sapphire 2027 "Shake" (`S_Shake`, Warps & Shake / Distort) from public documentation; no vendor source was copied. Output is premultiplied `rgba8`, same dimensions.

## Documented behavior

Applies a shaking motion to the source over time with translation (X, Y), zooming (Z) and/or rotation (Tilt). The shaking is random but repeatable: the same parameters and Seed generate the same motion every time. Random components (non-periodic) and regular wave components can be balanced per axis.

- **Style**: Normal (steady camera shake), Twitchy (periods of stillness interrupted by bursts of rapid shaking), Jumpy (sudden jumps with slower drifting in between).
- **Apply Mask**: Post-effect (mix after shaking) or Pre-effect (mask applied before processing).
- **Amplitude** (1), **Frequency** (8), **Phase** (0), **Stillness** (0.7), **Twitch Frequency** (2), **Drift** (0.3), **Center Bias** (0), **Z Dist** (1), **Motion Blur** (off), **Mo Blur Length** (1), **Seed** (0).
- **Wrap X / Wrap Y** (Reflect/Reflect).
- **X / Y / Z / Tilt Shake**: Rand Amp, Rand Freq, Wave Amp, Wave Freq, Phase. Defaults: X Rand Amp 0.2, Y 0.1, Z and Tilt 0; wave amps 0; rand freqs 1; wave freqs 0.5; phases 0.
- **Channels**: Red/Green/Blue Amplitude (1) and Phase (0), RGB Randomness (0), RGB Frequency (2).
- **Other**: Opacity (Normal), Mask Use (Luma), Blur Mask (0.05), Invert Mask (off), Flip Shake Vertically (off), Crop Top/Bottom/Left/Right (0 px).

## Clean-room math (approximations documented)

- **Time base**: `tt = (time + Phase + axis Phase + channel Phase) * Frequency`. For each axis, random part `noise1(tt*RandFreq + seedHash, axisSeed)*2-1` (smooth value noise in [-1,1]), wave part `sin(2*pi*WaveFreq*tt)`. Axis value = `Amplitude * ChannelAmplitude * gate * (RandAmp*(randPart + RGBRandomness*rgbRand) + WaveAmp*wave)`.
- **Styles**: Normal gate = 1, randPart = noise. Twitchy: gate = `smoothstep(Stillness, min(Stillness+0.08,1), noise1(tt*TwitchFrequency + seedHash, ...))`, so the image is still roughly a Stillness fraction of the time (Stillness 1 = no motion); the gate multiplies random and wave motion. Jumpy: jumps occur `floor(tt*0.5)` cells; each cell target is a hash value in [-1,1], or 0 (center) with probability Center Bias; inside the cell a small Drift-scaled noise adds the slow in-between drift. Twitch Frequency is also used for Jumpy as its jump-rate factor (0.5 * tt). Jumpy replaces the random component; wave components still add.
- **RGB randomness**: independent per-channel noise at RGB Frequency, scaled by each axis' Rand Amp and Amplitude, added per channel (red/green/blue). Alpha always uses the neutral channel (amplitude 1, phase 0, no rgb randomness).
- **Units**: X/Y motion in frame-width units (multiply by width); Z motion is a relative zoom delta, effective zoom = `max(0.01, Z Dist*(1+z)); Tilt in degrees (clockwise positive).
- **Inverse mapping** for channel sample: `q = frame_center + R(+tilt)*(p-frame_center)*zoom - (mx,my)*width`. Then the crop box is applied (crop removes Top/Bottom/Left/Right pixels); Wrap No leaves outside samples transparent, Tile repeats inside the crop box, Reflect mirrors inside the crop box. **Single nearest source sample per channel per tap** (filter 0).
- **Motion Blur**: when enabled, a fixed **5-tap** temporal average spans `Mo Blur Length / fps` seconds centered on the current time (tap times `time + (i/4 - 0.5)*span`). When Red/Green/Blue amplitudes are equal with RGB Randomness 0 (e.g. `blurred_panic`), all channels share one transform/noise evaluation and sample RGBA together, keeping the 5-tap blur within the 64x64 SDK 1.8.0 budget. Taps are capped at 5 regardless of Mo Blur Length.
- **Position-based motion**: motion is a direct function of time (plus Phase / axis phases / channel phases and Mo Blur tap offset); there is no frame-to-frame simulation state. Jumpy jumps are deterministic hash cells of time, not prior-frame accumulation.
- **Matte/Mask**: gated by `input_available("matte")`. Post-effect (default): `out = mix(Source(x,y), Result, matte)`, Blur Mask approximated by a fixed 5-tap cross Gaussian (sigma = Blur Mask*0.5*min(w,h)). Pre-effect: each channel sample is multiplied by a single-tap mask sample at the shaken coordinate (no blur; approximation).
- **Opacity**: All Opaque forces alpha 1; Normal and As Premult both process stored premultiplied RGBA alike.
- **Neutral early-out**: Amplitude ~0, Z Dist ~1, no crop and no pre-effect matte renders the source with a single sample.
- Not implemented: Mocha suite, host UI widgets. "Twitchy: increase Stillness for more frequent shaking" in the vendor text conflicts with its definition ("fraction of time still"); this remake uses the definition (higher Stillness = more still).

## Parameters

| Name | Type | Default | Range | Description |
| --- | --- | --- | --- | --- |
| style | enum | "Normal" | Normal, Twitchy, Jumpy | Shake character. |
| amplitude | float | 1 | 0..8 | Global shake amplitude. |
| frequency | float | 8 | 0..64 | Global shake speed. |
| phase | float | 0 | -3600..3600 | Global time shift. |
| stillness | float | 0.7 | 0..1 | Twitchy: fraction of time still. |
| twitch_frequency | float | 2 | 0..64 | Twitchy burst rate; Jumpy jump-rate factor. |
| drift | float | 0.3 | 0..1 | Jumpy drift speed between jumps. |
| center_bias | float | 0 | 0..1 | Jumpy chance to reset to center. |
| z_dist | float | 1 | 0.001..64 | Image distance zoom (>1 smaller). |
| motion_blur | bool | false | bool | Enable 5-tap temporal motion blur. |
| mo_blur_length | float | 1 | 0..4 | Motion blur exposure span in frames. |
| seed | float | 0 | 0..100000 | Deterministic random seed. |
| wrap_x | enum | "Reflect" | No, Tile, Reflect | Horizontal access outside cropped source. |
| wrap_y | enum | "Reflect" | No, Tile, Reflect | Vertical access outside cropped source. |
| x_rand_amp / x_rand_freq | float | 0.2 / 1 | 0..8 / 0..64 | Horizontal random amplitude / frequency. |
| x_wave_amp / x_wave_freq | float | 0 / 0.5 | 0..8 / 0..64 | Horizontal wave amplitude / frequency. |
| x_phase | float | 0 | -3600..3600 | Horizontal time shift. |
| y_rand_amp / y_rand_freq | float | 0.1 / 1 | 0..8 / 0..64 | Vertical random amplitude / frequency. |
| y_wave_amp / y_wave_freq | float | 0 / 0.5 | 0..8 / 0..64 | Vertical wave amplitude / frequency. |
| y_phase | float | 0 | -3600..3600 | Vertical time shift. |
| z_rand_amp / z_rand_freq | float | 0 / 1 | 0..8 / 0..64 | Zoom random amplitude / frequency. |
| z_wave_amp / z_wave_freq | float | 0 / 0.5 | 0..8 / 0..64 | Zoom wave amplitude / frequency. |
| z_phase | float | 0 | -3600..3600 | Zoom time shift. |
| tilt_rand_amp / tilt_rand_freq | float | 0 / 1 | 0..8 / 0..64 | Rotation random amplitude (deg) / frequency. |
| tilt_wave_amp / tilt_wave_freq | float | 0 / 0.5 | 0..8 / 0..64 | Rotation wave amplitude (deg) / frequency. |
| tilt_phase | float | 0 | -3600..3600 | Rotation time shift. |
| red_amplitude / green_amplitude / blue_amplitude | float | 1 | 0..4 | Relative per-channel shake. |
| red_phase / green_phase / blue_phase | float | 0 | -3600..3600 | Relative per-channel time offsets. |
| rgb_randomness | float | 0 | 0..8 | Independent per-channel random motion scale. |
| rgb_frequency | float | 2 | 0..64 | Independent per-channel random frequency. |
| opacity | enum | "Normal" | All Opaque, Normal, As Premult | Opacity handling. |
| apply_mask | enum | "Post-effect" | Post-effect, Pre-effect | Mask after or before shaking. |
| mask_use | enum | "Luma" | Luma, Alpha | Mask channel interpretation. |
| blur_mask | float | 0.05 | 0..8 | Post-effect mask blur (5-tap cross approximation). |
| invert_mask | bool | false | bool | Invert mask. |
| flip_shake_vertically | bool | false | bool | Negate vertical shake motion. |
| crop_top/bottom/left/right | float | 0 | 0..4096 px | Crop input box before shaking. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| matte | matte | no | Optional Mask/Matte (`--effect-input matte=<image>`). Post-effect: white = shaken result, black = source. Pre-effect: sampled per tap at the shaken coordinate. Ignored when not supplied. |

## Presets

| Preset | Description | Parameters |
| --- | --- | --- |
| default_shake | Documented defaults. | {} |
| handheld | Slower drift with light zoom and tilt. | amplitude=1.2, frequency=5, x_rand_amp=0.25, y_rand_amp=0.15, z_rand_amp=0.03, tilt_rand_amp=0.6, seed=3 |
| twitch_burst | Twitchy bursts with long still periods. | style="Twitchy", stillness=0.75, twitch_frequency=3, amplitude=1.4, frequency=10 |
| jump_cut | Jumpy reframing jumps biased to center. | style="Jumpy", drift=0.35, center_bias=0.4, frequency=6, amplitude=1, seed=7 |
| zoom_shake | Random zoom pulsing. | z_rand_amp=0.08, z_rand_freq=2, amplitude=1, frequency=6, z_dist=1.1 |
| rgb_split | Channel separation via phases and RGB randomness. | rgb_randomness=0.8, rgb_frequency=3, red_phase=0.03, blue_phase=-0.03, amplitude=1.2, frequency=8 |
| blurred_panic | Fast strong shake with tilt, zoom wave, motion blur. | motion_blur=true, mo_blur_length=1.2, amplitude=1.6, frequency=12, tilt_rand_amp=1.5, z_wave_amp=0.04, z_wave_freq=0.25 |
| wave_roll | Pure periodic roll with no random shake. | x_rand_amp=0, y_rand_amp=0, x_wave_amp=0.3, x_wave_freq=0.5, y_wave_amp=0.15, y_wave_freq=0.25, tilt_wave_amp=1.2, tilt_wave_freq=0.2 |

## Fuel limits

- **Motion blur off (default)**: 4 nearest source samples per pixel (R, G, B, A) plus a fixed number of noise/sin evaluations per channel (no loops over pixels other than the 4-channel loop). With identical channel amplitudes/phases/randomness all channels still take their own single sample.
- **Motion blur on**: fixed **5 taps** x 4 channels = **20 nearest source samples** per pixel plus 5x motion evaluations; do not raise it (no higher tap count exists regardless of Mo Blur Length). This is the heaviest path; use only for final shots requiring blur.
- Optional matte adds 1 mask sample (Blur Mask ~0) or at most 5 nearest mask taps + 4 source samples (Post-effect); Pre-effect adds 1 mask sample per channel per tap (up to 20 extra mask samples with motion blur).
- Neutral early-out collapses zero-amplitude, Z Dist 1, uncropped renders to 4 source samples. Out-of-crop samples with Wrap No are skipped.
