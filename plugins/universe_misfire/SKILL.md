---
name: mainfx-universe-misfire
description: mainfx-universe-misfire usage notes for the NinoCut MainFX suite.
---

# MisFire

Clean-room remake of Universe MisFire (com.themikudev.mainfx.universe_misfire, catalog fx-rg-universe-misfire): aged-film damage with 16 toggleable modules - scratches, dust, flicker, grain, splotches, vignette, gate weave, displacement and more.

## Controls and defaults

- Master: damage_amount 0..100 (100), color_amount 0..100 (100), random_seed 0..10000 (0).
- Softness: enable_softness off, softness 0..10 (1). Saturation: enable_saturation off, saturation 0..200 (100). Fading: enable_fading off, fading -200..200 (100). Funk: enable_funk off, funk_opacity 0..100 (15). Post Contrast: enable_post_contrast off, post_contrast -100..100 (50).
- Splotches: enable_splotches ON, splotch_number 0..64 int (6), splotch_scale 0.1..4 (1), splotch_opacity 0..100 (40), splotch_frequency 0..100 (50).
- Dust & Flicker: enable_dust ON (dust_amount 0..500 int (30), dust_opacity 100, dust_frequency 50); enable_flicker ON (flicker_frequency 50, flicker_amount 0..100 (10)).
- Vignette: enable_vignette off, vignette_size 0..100 (50), vignette_intensity 0..100 (50). Displacement: enable_displacement off, displacement_amount 0..100 (20), displacement_scale 0.1..10 (2). Gate Weave: enable_gate_weave off, weave_frequency 0.05..10 (0.6), weave_amplitude 0..50 (5), weave_noise_frequency 0..100 (20).
- Micro Scratches: enable_micro_scratches off, micro_number 0..100 (20), micro_opacity 0..100 (50).
- Color Grain: enable_color_grain off, grain_amount 0..100 (15), grain_color true, grain_scale 0.1..10 (1), grain_persistence 0..30 (1), grain_red/green/blue 0..100 (100), grain_red/green/blue_softness 0..10 (0.5), grain_suppress_black/white 0..100 (0).
- Luminance Noise: enable_luminance_noise ON, lum_amount 0..100 (10), lum_contrast 0.05..10 (1), lum_scale 0.1..10 (1), lum_persistence 0..30 (1), lum_supersample off, lum_opacity 0..100 (50).
- Deep Scratches: enable_deep_scratches off, deep_count 0..8 int (2), deep_duration 1..120 frames (24), deep_tint #33ff44.
- Basic Scratches: enable_basic_scratches off, basic_count 0..8 int (2), basic_duration 1..120 frames (24), basic_invert off (off = light lines, on = dark lines).

## Presets

- all_on - all 16 modules on, Damage 100, Color 100 (heaviest).
- all_off - all modules off, amounts 0.
- simple_film_damage - dust, flicker, luminance noise, bright basic scratches.
- silent_film - vignette, strong flicker, grain, green deep scratch, dark basic scratches, post contrast, dust, softness.
- old_projector - dust, flicker, gate weave, basic scratches, splotches, luminance noise.
- color_grain_only - just Color Grain with Softness 0.6.
- scratch_archive - deep + basic + micro scratches, dust, light flicker.
- aged_print - faded desaturated vintage look with funk, splotches, vignette, dust, grain.
- heavy_damage - all modules with boosted counts.

## Tips

- Each category has its own Frequency control; splotches, dust and flicker are gated independently per frame.
- Keep grain_amount and lum_amount low (8-20) for natural film; raise grain_persistence/lum_persistence (2-5) to keep grain from boiling every frame.
- Displacement and Vignette do not auto-animate: keyframe displacement_amount if you want the warp to move.
- Deep Scratches reveal the tint colour (default near pure green); enable basic_invert for dark basic scratch lines; raise dust_amount much higher for 4K frames.
- Fuel: single shader, all modules skipped when disabled or amount is 0; scratch loops capped at 8 each. Heavy presets (all_on, heavy_damage) can be fuel-heavy at 1080p; prefer fewer modules or lower resolutions if fuel is exhausted. Build-only validation; no CLI renders were run.