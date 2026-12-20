---
name: mainfx-magicbullet-mojo
description: mainfx-magicbullet-mojo usage notes for the NinoCut MainFX suite.
---

# Magic Bullet Mojo II

Clean-room cinematic color grade (`com.themikudev.mainfx.magicbullet_mojo`): rgba8, same dimensions, single pass, no extra inputs, alpha preserved.

- Start with `--effect-preset` `teal_orange`, `blockbuster`, `bleach_bypass`, `cool_chrome`, `vintage_fade`, `log_footage_teal` or `custom_manual`. Any `preset` other than `None` overrides the manual Mojo/Tint/Punch/Bleach/Fade/Squeeze/Vignette/Correction params; use `preset: "None"` to drive parameters directly.
- Set `footage` first: `Flat` (no decode), `Video` (mild S-curve), `LOG` / `LOG Pro` (clean-room expand for flat log footage).
- Tuning order: `mojo` (contrast + warm highlights + cool shadows) -> `mojo_tint` (positive cooler emerald/teal, negative warmer crimson/orange) -> `punch` (shadow contrast) -> `bleach` (positive desaturates, negative saturates) -> `fade` (lifts blacks) -> `blue_squeeze` / `skin_squeeze` (chroma unification) -> `vignette` -> Corrections (`exposure`, `cool_warm`, `green_magenta`, `skin_yellow_pink`). `strength` 0..100% fades the whole grade; 0 is an exact pass-through.
- `show_skin_overlay` draws a visible 8-px grid on recognized skin hues; it is rendered in output, so disable it for final frames.
- Caps: clean-room hue-window skin mask (can catch wood/orange props), no vendor LUTs, no camera-specific log curves. Fuel: single pass, closed-form, no neighbor taps.
