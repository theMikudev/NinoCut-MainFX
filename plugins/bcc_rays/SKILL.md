---
name: mainfx-bcc-rays
description: mainfx-bcc-rays usage notes for the NinoCut MainFX suite.
---

# BCC Rays

Use `com.themikudev.mainfx.bcc_rays` for volumetric light shafts, god rays and volumetric highlight glow driven by real image highlights.

Key controls:
- Rays Group: `position` (default [0.5, 0.4]), `length` 10..200% (default 100), `brightness` 0..400%, `color`, `blur` 0..100%, `threshold` 0..100% (default 55).
- Light Source Group: `light_brightness` and `light_size` control the soft glow at Position.
- Texture/Shimmer Groups: `texture_amount`, `texture_size`, `texture_phase`, `shimmer_amount`, `shimmer_phase` add procedural ray breakup and boiling animation.
- Opacity/Alpha Groups: `rays_opacity`, `source_opacity`, `rays_from_alpha` (Off / Alpha Only / Color + Alpha), `rays_under_source` (0..100%) and `mix_with_original`.

Presets: `soft_god_rays`, `hard_sunbeams`, `alpha_rays_under`, `shimmering_fan`, `cool_volumetric`, `subtle_fill`.

Tips:
- Keep `threshold` around 45-70 on normal footage so only real highlights emit rays; lower it on dark footage.
- Use `alpha_rays_under` for logos/titles where rays must sit behind opaque foreground.
- Animate `texture_phase` or `shimmer_phase` with linear keyframes for evolving rays; use `position` keyframes to move the light source.
- Set `rays_opacity` to 0 to keep only the Light Source glow, or `brightness` to 0 to disable all light.
