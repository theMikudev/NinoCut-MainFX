---
name: mainfx-bcc-textures
description: mainfx-bcc-textures usage notes for the NinoCut MainFX suite.
---

# BCC+ Textures

Use `com.themikudev.mainfx.bcc_textures` to composite a procedural canvas/fiber/organic texture onto footage with crop, corner pin, DVE-style transforms and selectable reconstruction filters.

Key controls:
- Effect controls: `view` ("Output" or "Texture" diagnostic), `amount` 0..100 (default 60, Overlay strength), `complexity` 0..100 (mottled fbm octaves 2..5; grain/fiber terms fixed), `randomize` 0..100 (reseeds texture).
- Crop: `top`, `bottom`, `left`, `right` 0..100% hard crop of texture coverage in screen space; cropped margins return source untouched in Output and black in Texture view.
- Corner Pin: `upper_left`/`upper_right`/`lower_right`/`lower_left` vec2s (default identity), `position_x`/`position_y` ±1, `scale_x`/`scale_y` 0.05..5, `gang_scale` (Y follows X), `rotate` ±180°, `shear_x`/`shear_y` ±100%, `anchor_x`/`anchor_y` 0..1 (default 0.5).
- Filter: `filter` = Triangle (default, 1 tap, fastest), Quadratic, Cubic, Catmull-Rom (sharper), Gaussian (softest/widest), Mitchell (balanced), Sinc (ringing). Non-Triangle filters use 9 texture taps.
- Presets: `canvas_texture`, `aged_paper`, `soft_fabric`, `vintage_card`, `perspective_poster`, `sharp_linen`, `crisp_sinc_print`, `texture_preview`.
- Tips: use `texture_preview` to inspect pattern/complexity/randomize before compositing. Use `upper_left`.. corners for planar perspective and Position/Scale/Rotate/Shear/Anchor for DVE motion (animate these vec2/float params). Alpha is preserved. Prefer Triangle for long/high-res renders; 3x3 filters cost 9x texture evaluations (about 72–81 2D noise evals/pixel vs 8 at defaults).
- Clean-room note: single-pass procedural texture (mottled fbm, grain, warped fibers/weave); octaves capped 2..5; outside-crop and zero-amount pixels early-out; identity corner pin skips Newton. Filters are clean-room 3x3 kernels; formula, approximations and fuel in README.md.
