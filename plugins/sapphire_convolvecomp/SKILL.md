---
name: mainfx-sapphire-convolvecomp
description: mainfx-sapphire-convolvecomp usage notes for the NinoCut MainFX suite.
---

# ConvolveComp

Use `com.themikudev.mainfx.sapphire_convolvecomp` (ConvolveComp) to convolve a Foreground (source) and optional Background with a kernel (or built-in 9-point Gaussian-ring stamp) and composite them with a matte; useful for lens-like blur, glow/glare (Screen/Add with Front Threshold) and starburst kernel looks.

- Kernel: `size_front` (default 1), `size_back` (default 0 = no back blur), `size_rel_x`/`size_rel_y` (default 1), `kernel_center` vec2, `autocenter` (default on), `use_color_kernel`, `kernel_threshold` (0.001), `clamp_below_thresh` (on), `kernel_crop1`/[`kernel_crop2`], `autoscale_mode` = Max Channel (default) | Luma | Indep Channels | Count Nonzero | Kernel Size. `show_kernel` is parity-only.
- Front/back: `front_brightness`, `back_brightness`, `front_opacity` (0..1), `front_threshold`, `threshold_add_color` color, `boost_highlights`, `hilight_threshold`, `use_gamma` (default 1), `matte_gamma` (default 1), `comp_premult` (default on).
- Combine/output: `combine` = Convolve Only (default) | Screen | Add | Difference, `edge_mode` = Transparent (default) | Repeat | Reflect, `soft_borders`, `opacity` = Normal (default) | All Opaque | As Premult.
- Optional inputs: `background` (Back clip), `matte` (Foreground opacity; `matte_use` Alpha default / Luma, `invert_matte`), `kernel` (shape image; without it a normalized center 0.1709 / ring 0.1036 stamp is used). Pass with `--effect-input background=<image> matte=<image> kernel=<image>`.
- Presets: default_front_blur, larger_front_soften, front_and_back_blur, front_glow_screen, front_glare_add, difference_edges, premult_backdrop, color_kernel_star.
- Fuel/limits: single shader, 9 probes, nearest sampling, skipped zero-weight probes, optional back/matte/kernel/gamma paths only when active. Clean-room approximations: 9-probe kernel quadrature (radii capped 32 px) instead of full kernel-pixel integration; Show Kernel parity-only.
