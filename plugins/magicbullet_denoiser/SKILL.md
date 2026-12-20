---
name: mainfx-magicbullet-denoiser
description: mainfx-magicbullet-denoiser usage notes for the NinoCut MainFX suite.
---

# Magic Bullet Denoiser III

Clean-room spatial denoiser (`com.themikudev.mainfx.magicbullet_denoiser`): rgba8, same dimensions, 2 rgba32f passes (`dn_bilateral`, `dn_wide`) + final shader, no extra inputs, alpha preserved.

- Order: `reduce_noise` (0..100, bilateral sigma 0.03..0.23 and blend 10..65% toward the wide pass) -> `smooth_colors` (0..100, chroma blend toward wide pass + chroma trim, works even at reduce_noise 0) -> `preserve_details` (0..100, re-adds 0.75*pd of lost high-pass) -> `sharpen_amount` (0..100, 1.6x unsharp) and `sharpen_radius` (1..8 px, whole pixels).
- Presets: `light`, `standard` (default), `heavy`, `maximum`, `clean_cgi`, `sharpen_strong`, `neutral_bypass`.
- Early-out: `reduce_noise: 0`, `smooth_colors: 0`, `sharpen_amount: 0` returns the source unchanged.
- Caps: spatial only - no temporal frames, motion vectors or ML model; independent per-frame filtering can shimmer on moving footage. 5-tap cross bilateral (radius 1), 5-tap wide cross (radius 1-2), 4-neighbor sharpen (radius 1..8). Named passes always run, even for neutral settings. Fuel: 2 passes + closed-form shader, well under 1024 fuel/pixel.
