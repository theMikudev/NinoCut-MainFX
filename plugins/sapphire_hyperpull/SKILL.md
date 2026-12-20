---
name: mainfx-sapphire-hyperpull
description: mainfx-sapphire-hyperpull usage notes for the NinoCut MainFX suite.
---

# HyperPull

Use `com.themikudev.mainfx.sapphire_hyperpull` for a hyper transition that pulls the foreground farther back along z before dissolving into the background. Required input: `--effect-input to=<image>` (source = outgoing foreground, `to` = incoming background).

- `progress` 0..1; `transition_dir` "Dissolve Off to Bg" (default) or "Dissolve On from Bg"; `auto_trans=true` ramps by frame position. Exact effective progress 0/1 returns raw source/to.
- Timing: `slow_in`/`slow_out` default 1 (smoothstep Hermite), `dissolve_speed` default 5 (1..10; centered ramp `clamp((e-0.5)*speed+0.5,0,1)`).
- Z/rotate: `z_dist_from` default 5 (0.001..64; From z ramps 1 -> value), `z_dist_to` default 0.001 (0.001..64; To z ramps value -> 1), `center_xy_from`/`center_xy_to` [0,0] offsets as W/H fractions (clamp +/-8), `rotate_from` 0 (From sampling rotation ramps 0 -> value), `rotate_to` 0 (To unwinds value -> 0), `wrap_from_x/y`/`wrap_to_x/y` No|Tile|Reflect (default Reflect).
- Motion blur: `motion_blur` true; 3 taps/clip weights 0.6/0.25/0.15 between main and blur reference; `blur_from_z_dist` 0.7, `blur_from_rotate` 0, `blur_to_z_dist` 0.9, `blur_to_rotate` 0.
- Shake: `camera_shake` false, `amplitude` 2 (% min-dim), `frequency` 2 (cycles/transition).
- Glow: `glow_brights` true, `glow_brightness` 3, `glow_threshold` 0.2, `glow_width` 0, `width_x`/`width_y` 1; `glow_darks` false, `darkness` 0.5, `dark_threshold` 0.5, `dark_width` 0, `dark_width_x/y` 1. Clean-room 5-tap separable passes.
- Chroma/distortion/output: `warp_chroma` true, `warp_amount` 0.6, `steps` 10 (clean-room cap 12), `distortion_amount` -1 (fish-eye), `distort_rgb_amount` 0.2 (per-channel RGB radial distortion R:+1, G:0, B:-1 factors), `brightness` 1.
- Presets: start, quarter_pull, half_defaults, half_linear, half_slow_dissolve, half_no_motion_blur, half_shake, half_glow_darks, half_warp_chroma_heavy, half_plain_warp, reverse_quarter, three_quarter, full.
- Limits/fuel: 5 float passes (`hp_base`, `hp_bright_h`, `hp_bright_v`, `hp_dark_h`, `hp_dark_v`) + final shader; nearest sampling; default ~24 input reads + 40 glow pass reads/pixel + 12 final pass reads; Glow Darks adds 40 pass reads when enabled. No adaptive filter, crop, mask/Mocha, OCIO or state. Example: `--effect-plugin com.themikudev.mainfx.sapphire_hyperpull --effect-preset half_defaults --effect-input to=shot2.png`.
