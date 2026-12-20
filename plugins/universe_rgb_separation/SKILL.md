---
name: mainfx-universe-rgb-separation
description: mainfx-universe-rgb-separation usage notes for the NinoCut MainFX suite.
---

# RGB Separation

Clean-room remake of Universe — RGB Separation (Distortions effect). Effect id `com.themikudev.mainfx.universe_rgb_separation`.

## Key parameters
- `radius` -500..500 (default 60): positive moves red left / blue right, negative reverses. Offset px = Radius * 0.1 * height/540.
- `angle` -180..180 deg: offset direction when Linear is off.
- `distortion` 0..100: shared radial warp (research compares 0 and 70).
- `linear` bool (default on): horizontal-only radius movement; Angle ignored when on.

## Presets
`classic_red_blue`, `reverse_blue_left`, `diagonal_prism`, `lens_distortion`, `wide_linear_warp`, `subtle_fringe`.

## Notes
- Clean-room from the public help-page description only. The vendor gives no numeric defaults or full ranges except Radius -500..500 (research comparison Distortion 70); the defaults here (Radius 60, Angle 0, Distortion 0, Linear on) and the Distortion 0..100 range are clean-room choices, and the radial warp formula is an approximation of the described look.
- How Angle interacts with Linear is not documented in detail; here Linear on fixes the offset to the horizontal axis and Angle only applies when Linear is off. Alpha follows the green/warped coordinate.
- Fuel: 4 nearest samples per pixel (no loops); very cheap at HD sizes.
