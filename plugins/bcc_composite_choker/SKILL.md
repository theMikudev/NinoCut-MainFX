---
name: mainfx-bcc-composite-choker
description: mainfx-bcc-composite-choker usage notes for the NinoCut MainFX suite.
---

# BCC Composite Choker

Use `com.themikudev.mainfx.bcc_composite_choker` (clean-room BCC Composite Choker) to tighten/expand a matte with two independent chokes, combine them into an outline/difference, soften with Post Blur, and restrict to a feathered rectangular ROI.

- `choke_1`, `choke_2` (-50..50 px, default 0): positive tightens (erode/min), negative expands (dilate/max); 0 is a pass-through. Bounded cross morphology with step max(1, |choke|/5), at most 11 taps/axis.
- `output`: Choke 1 (default), Mix = 0.5*(m1+m2), Difference = |m1-m2| (outline), Subtract Difference = clamp(original_alpha - |m1-m2|), Choke 2.
- `post_blur` (0..50 px, default 0): blur of the combined matte; `blur_quality` = Pyramid (default), Pyramid Smoother, Gaussian Low/Medium/High/Higher/Highest (3/5/7 variance-matched taps, max 7/pass).
- `region_of_interest_top_left` [0,0], `region_of_interest_bot_right` [1,1] (normalized [x,y], 0..1), `region_blend` 0..100% inward feather. Outside ROI the original matte is untouched.
- `view_matte` (default false): opaque grayscale final matte, bypasses Mix with Original. `mix_with_original` 0..100 (default 0): 0 = filtered, 100 = source RGBA.
- Presets: `choke_in_2`, `choke_in_5_soft`, `expand_3`, `mix_chokes`, `difference_outline`, `subtract_difference`, `choke2_soft`, `region_choke`, `matte_view`, `half_mix`.
- Fuel: 6 alpha-only passes; worst case ~72 alpha reads/pixel with both chokes + Post Blur, all loops skipped at defaults. No extra inputs, RGBA8 same dimensions.
