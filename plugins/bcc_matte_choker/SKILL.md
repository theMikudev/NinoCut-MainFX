---
name: mainfx-bcc-matte-choker
description: BCC Matte Choker (bcc_matte_choker) usage notes for the NinoCut MainFX suite.
---

# BCC Matte Choker

Use `com.themikudev.mainfx.bcc_matte_choker` - Iteratively chokes or spreads the source alpha (or optional `matte` input alpha). Each of up to 6 iterations applies a Blur Quality 5-tap cross kernel and a soft threshold whose level is shifted by `choke` (positive shrinks, negative spreads) with ramp width from `gray_level_softness`. Region of Interest gates the adjustment with an inward blend; View Matte previews it as opaque grayscale.

## Quick use

- Presets: `gentle_two_pass`, `fill_holes_spread`, `gaussian_smooth_edges`, `tighten_hard_matte`, `high_quality_choke`, `roi_matte_inspect`, `six_iterations_max`.
- Params: `iterations`, `blur_quality`, `choke`, `gray_level_softness`, `view_matte`, `region_of_interest_top_left`, `region_of_interest_bot_right`, `region_blend`, `mix_with_original`.
- Input: `matte` (matte, optional; `--effect-input matte=<image>`). Output: `rgba8`, dimensions `same`, premultiplied RGBA.

## Notes

- `iterations` 1..6: stage N uses the same `blur_quality`/`choke`/`gray_level_softness`; inactive stages copy. `blur_quality` picks radius/center weight: Pyramid 1.0/0.40 nearest, Pyramid Smoother 1.4/0.44, Gaussian Low 1.0/0.36, Medium 1.6/0.32, High 2.2/0.28, Higher 2.8/0.24, Highest 3.4/0.20 bilinear.
- `choke` is per iteration (px, -10..10): positive chokes/shrinks, negative spreads/expands; level = clamp(0.5 + choke/(4*max(radius,1)), 0, 1). `gray_level_softness` 0% = hard step, 100% = full linear ramp (with choke 0 it acts as an alpha blur).
- Region of Interest uses normalized 0..1 corners; `region_blend` feathers inward by value/100 * 0.5 * min(region width, region height). Outside the region the original input matte is kept.
- `view_matte` = true shows the adjusted matte as opaque black-and-white and ignores `mix_with_original`; otherwise source RGB is premultiplied by the final matte and mixed back toward the original source by `mix_with_original`/100.
- Clean-room approximation: all Blur Quality options use compact 5-tap cross kernels (larger radius/weight approximations), iterations capped at 6, and `choke`/`gray_level_softness`/`matte`/`mix_with_original` are NinoCut extensions. Fuel: worst case 30 pass taps + ~7 shader taps per pixel, no loops.
