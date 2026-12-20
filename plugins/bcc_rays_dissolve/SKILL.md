---
name: mainfx-bcc-rays-dissolve
description: mainfx-bcc-rays-dissolve usage notes for the NinoCut MainFX suite.
---

# BCC Rays Dissolve

Clean-room BCC+ Rays Dissolve (BCC Transitions) transition. Plugin id: `com.themikudev.mainfx.bcc_rays_dissolve`. Implicit `source` is outgoing; required `--effect-input to=<image>` is incoming/reveal. Output is `rgba8`, same dimensions. Exact progress 0 returns source and 100 returns `to` via early-outs.

## Parameters

- **Transition:** `completion` 0 (0..100); `animation` Percent Done (Percent Done|Auto).
- **Source Point Group:** `source_point_animation` Source (Source|Start -> End); `source` [0.5,0.52]; `source_start` [0.22,0.42]; `source_end` [0.78,0.58]; `source_ease` 30 (0..100).
- **Rays Group:** `position` [0.5,0.5]; `length` 90 (10..200); `ray_brightness` 120 (0..400); `color` #fff1d0; `blur` 25 (0..100); `threshold` 55 (0..100).
- **Light Source Group:** `light_brightness` 110 (0..400); `light_size` 30 (0..100).
- **Texture Group:** `texture_amount` 15 (0..100); `texture_size` 30 (1..100); `texture_phase` 0 (-360..360).
- **Shimmer Group:** `shimmer_amount` 12 (0..100); `shimmer_phase` 0 (-360..360).
- **Opacity Group:** `rays_opacity` 85 (0..100).
- **Alpha Group:** `rays_from_alpha` Color (Color|Alpha|Color and Alpha); `rays_under_source` 0 (0..100).
- **Color Correct:** `hue` 0 (-180..180); `saturation` 100 (0..400); `brightness` 0 (-100..100); `contrast` 100 (0..400); `gamma` 1 (0.1..4); `temperature` 0 (-100..100); `cyan_magenta` 0 (-100..100); `red` 100 (0..400); `green` 100 (0..400); `blue` 100 (0..400).
- **Animation Tuning group:** `ease_in` 0 (0..100); `ease_out` 0 (0..100).

## Presets

8 presets: `start`, `half_rays`, `travelling_light`, `rose_gold_burst`, `cool_streaks`, `alpha_rays`, `soft_dissolve`, `full`.

## Clean-room notes

- Documentation lists 31 controls across 8 groups plus working controls without defaults, ranges, formulas or presets; defaults, bounds, the 10-tap gather, jitter hash and glow model are clean-room choices.
- HUD/host-only controls (OSC Enable, View Ease Curve, GPU Rendering), the host Layer to Reveal popup and Continuum shared host controls are omitted; the reveal layer is always the required `to` input.
- The Rays Group Position point is treated as an offset from the Source Point Group origin so both documented controls remain meaningful; with its default [0.5, 0.5] it does not shift the source point.
- Rays From Alpha offers three clean-room modes (Color, Alpha, Color and Alpha); the doc does not enumerate its mode list.
- Shimmer animates from eased transition progress deterministically instead of a free-running clock; alpha rays use only the alpha channel, not premultiplied colour.
- Auto animation uses NinoCut sequence length (duration x fps).

## Fuel notes

Single pass, no buffers/passes. Active pixels run one bounded 10-iteration loop sampling both clips (20 nearest coordinates, 80 channel reads) plus 3 noise2 calls; endpoints skip all work. Well inside 200M base + 1024 per source pixel.

See README.md for behavior details, parameter table, approximation list and build commands. Example: `--effect-plugin com.themikudev.mainfx.bcc_rays_dissolve --effect-preset half_rays --effect-params '{"completion":50}' --effect-input to=shot2.png`.
