---
name: mainfx-bcc-two-way-key
description: mainfx-bcc-two-way-key usage notes for the NinoCut MainFX suite.
---

# BCC+ Two Way Key

Use `com.themikudev.mainfx.bcc_two_way_key` for a clean-room BCC+ Two Way Key: Key Color removes pixels, Keep Color restores opacity, then matte shaping, ROI and View/Output rendering. No extra inputs. Output rgba8, same dimensions.

## Key parameters
- `view`: Output / Matte / Matte Invert / Mask Transparent Pixels (default Output). `output`: Key / Key Invert / Matte / Matte Invert / Gel / Gel Invert (default Key) when View is Output. `gel_color` (default #ff0000).
- `key_color` (#00ff00), `similarity` 0..100 (25), `softness` 0..100 (10): chroma-weighted YCbCr distance (dCb²+dCr²+0.25·dY²); matte = `smoothstep(sim, sim+soft+1e-4, dist)` with sim = similarity/100·0.9, soft = softness/100·0.6 (0 = removed).
- `keep_color` (#ffcc99), `keep_similarity` 0..100 (25): restores opacity within radius keep_similarity/100·0.9 (fades over 0.15); matte = `max(keyMatte, keep) * sourceAlpha`.
- `post_blur` 0..100 (0): 3x3 Gaussian-weighted matte blur, sigma 0.15..1.75 px; 0 = early-out.
- `gamma` 0.1..4 (1): matte→`matte^(1/gamma)`. `alpha_offset` -1..1 (0): add to matte, clamp. `choke` -100..100 (0): + shrinks (4-neighbour min), − expands (4-neighbour max).
- `region_of_interest`: All / Inside Rectangle / Outside Rectangle / Inside Oval / Outside Oval (default All); `top_left` [0,0], `bot_right` [1,1] normalized bounds; `outside_region`: Crop (matte 0 outside) / Use Existing Alpha (original pixel passes through).
- `gpu_rendering`: parity no-op.

## Presets
`green_screen_key`, `blue_screen_key`, `red_screen_key`, `skin_tone_restore`, `soft_key`, `clean_core`, `matte_check`, `gel_preview`, `roi_rect_key`.

## Notes
- 2 matte passes + final shader, 9-tap blur only when Post Blur > 0, 4-neighbour choke only when Choke ≠ 0. Worst case ~22 taps/pixel, bounded fuel.
- Clean-room approximations: distance metric, constants, formula choices and defaults are MainFX choices; blur is 3x3 (radius 1 px) and choke is 4-neighbour erode/dilate. Details in README.md.
- Example: `--effect-plugin com.themikudev.mainfx.bcc_two_way_key --effect-preset green_screen_key`.
