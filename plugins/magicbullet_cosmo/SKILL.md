---
name: mainfx-magicbullet-cosmo
description: mainfx-magicbullet-cosmo usage notes for the NinoCut MainFX suite.
---

# Magic Bullet Cosmo II

Clean-room cosmetic skin cleanup (`com.themikudev.mainfx.magicbullet_cosmo`): rgba8, same dimensions, 1 rgba32f pass (`mc_bilateral`) + final shader, no extra inputs, alpha preserved.

- Tune selection first: `skin_sample` (color, default `#d99a75`), `selection_offset` (-100..100 -> +/-57 deg hue rotation) and `selection_tolerance` (0..100 -> hue half-window 0.03..0.15). Enable `show_selection` to inspect the grayscale matte; turn it off for renders.
- Smoothing: `skin_smooth` (radius 1 px below 50, 2 px at 50+; range sigma 0.05..0.21); then `preserve_detail` (restores high-frequency detail), `preserve_contrast` (restores luma contour), `sharpen_texture` (re-adds crispness), `restore_noise` (fine hash noise limited to skin).
- Color: `automatic_color_correct` (pull toward luma-scaled sample color), `skin_color_unify` (pull chroma toward sample chroma direction), `skin_yellow_pink` (positive pinker, negative yellower).
- `strength` 0..100 fades the whole result (0 = pass-through). `show_skin_overlay` draws a visible 8-px grid on selected skin (diagnostic only).
- Presets: `natural_cleanup`, `glamour_smooth`, `detail_retain`, `warm_peach`, `deep_skin_tone`, `mask_check`, `neutral_bypass`.
- Caps: spatial 5-tap bilateral only (no face tracking, no temporal smoothing, no blemish inpainting); hue-window mask can include warm non-skin surfaces. Fuel: 5 source taps in the bilateral pass + closed-form shader.
