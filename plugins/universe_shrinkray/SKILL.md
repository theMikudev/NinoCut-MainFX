---
name: mainfx-universe-shrinkray
description: mainfx-universe-shrinkray usage notes for the NinoCut MainFX suite.
---

# ShrinkRay

Clean-room remake of Universe ShrinkRay (com.themikudev.mainfx.universe_shrinkray, catalog fx-rg-universe-shrinkray): tilt-shift miniature effect that keeps a focus band sharp and blurs the surrounding image with optional patches, blur gain, saturation and contrast.

## Controls and defaults

- mask_view: off. On shows the in-focus area in colour and blurred areas in grayscale.
- focus_position [0.5,0.5], focus_height 24% (of frame height), focus_width 100% (of frame width), focus_rotation 0..180 degrees.
- blur_falloff 0..100% (25): edge softness of the focus band; 0 = hard line.
- blur_amount 0..100 (50): blur sigma = amount/100 * 48 px.
- blur_gain 0..4 (0): multiplies blurred RGB by 1 + gain.
- saturate on; saturation -1..1 (0; -1 = fully desaturated, +1 = 2x).
- contrast_enable on; contrast_strength -1..1 (0; pivot 0.5).
- Patch 1/2: patchN_show off, patchN_type (Patch 1 Blur, Patch 2 Focus), patchN_position ([0.25,0.25] / [0.75,0.75]), patchN_width/height 1..200% (30), patchN_rotation 0..180, patchN_falloff 0..100% (25). Blur patch forces blur inside; Focus patch restores sharpness inside.

## Presets

- classic_tilt - horizontal mid-frame band, blur 55, falloff 35, saturation 0.15.
- strong_miniature - focus_height 16, blur 85, falloff 50, gain 0.35.
- top_band - focus centred at y 0.22, height 28%.
- bottom_band - focus centred at y 0.78, height 30%.
- diagonal_tilt - 35 degree rotated band, focus_width 140.
- twin_patch_focus - narrow band plus a Focus patch (lower left) and a Blur patch (upper right).

## Tips

- Start with blur_falloff 0 while positioning focus_position/height/width/rotation, then add falloff to blend the boundary.
- blur_gain brightens blurred areas only; keep it 0-0.35 for natural miniature highlights.
- Enable mask_view to verify which areas are sharp vs blurred, then turn it off.
- For a sharp object outside the band, enable a Focus patch over it; for a distracting area inside the band, use a Blur patch.
- Fuel: 2 passes x 5 nearest taps x 4 channels (40 reads) + shader reads; constant per pixel. Build-only validation; no CLI renders were run.