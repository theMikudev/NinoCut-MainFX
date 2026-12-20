---
name: mainfx-sapphire-shake
description: mainfx-sapphire-shake usage notes for the NinoCut MainFX suite.
---

# Shake

Use `com.themikudev.mainfx.sapphire_shake` for deterministic camera shake with X/Y translation, Z zoom and Tilt rotation; clean-room Sapphire 2027 Shake (Warps & Shake). Motion is time-based and repeatable from `seed`.

- Main: `style` Normal|Twitchy|Jumpy (default Normal), `amplitude` (0..8, default 1), `frequency` (0..64, default 8), `phase` (time shift), `z_dist` (0.001..64, default 1), `seed` (default 0), `flip_shake_vertically`.
- Styles: Twitchy uses `stillness` (0..1, default 0.7; fraction still) and `twitch_frequency` (default 2); Jumpy uses `drift` (0..1, default 0.3) and `center_bias` (0..1, default 0).
- Axes (X, Y, Z, Tilt): each has Rand Amp, Rand Freq, Wave Amp, Wave Freq, Phase. Defaults X Rand Amp 0.2, Y 0.1, Z/Tilt 0, waves 0, Rand Freq 1, Wave Freq 0.5. X/Y are frame-width units; Z is relative zoom delta; Tilt is degrees clockwise.
- Channels: `red_amplitude`/`green_amplitude`/`blue_amplitude` (default 1), `red_phase`/`green_phase`/`blue_phase` (time offsets), `rgb_randomness` (0..8), `rgb_frequency` (default 2) for color fringing / channel separation.
- Blur: `motion_blur` (default off; fixed 5-tap temporal average), `mo_blur_length` (default 1 frame at clip fps, 0..4).
- Source: `wrap_x`/`wrap_y` No|Tile|Reflect (default Reflect), crop `crop_top`/`crop_bottom`/`crop_left`/`crop_right` pixels.
- Optional Mask/Matte: pass `--effect-input matte=<image>` (ignored when absent); `apply_mask` Post-effect (mix result with source; default) or Pre-effect (mask sampled per tap), `mask_use` Luma|Alpha, `blur_mask` (5-tap cross, post only), `invert_mask`. `opacity` All Opaque|Normal|As Premult.
- Presets: default_shake, handheld, twitch_burst, jump_cut, zoom_shake, rgb_split, blurred_panic, wave_roll.
- Example: `--effect-plugin com.themikudev.mainfx.sapphire_shake --effect-preset handheld` or `--effect-params '{"style":"Twitchy","stillness":0.8,"amplitude":1.5,"frequency":9}'`.
- Limits: motion blur is hard-capped at 5 taps (20 source samples/pixel with 4 channels); off = 4 samples/pixel; one nearest source sample per channel/tap. Jumpy jumps are hash cells of time, not stateful. Keep amplitude/phases deterministic; animate `phase` to scrub the shake.

- Fuel note: 5-tap motion blur evaluates noise per tap; when Red/Green/Blue amplitudes match and RGB Randomness is 0, a shared-channel optimization evaluates the transform once per tap (RGBA sampled together), keeping presets like `blurred_panic` within the 64x64 SDK 1.8.0 budget.
