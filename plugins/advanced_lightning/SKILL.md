---
name: mainfx-advanced-lightning
description: mainfx-advanced-lightning usage notes for the NinoCut MainFX suite.
---

# Advanced Lightning

Use `com.themikudev.mainfx.advanced_lightning` for procedural lightning strikes, tesla/omni discharges, electric titles, storm flashes, two-way arcs and energy effects between two points.

Key controls:
- `start` / `end` are normalized vec2 points (default [0.12, 0.82] -> [0.88, 0.18]); `lightning_type` selects Vertical, Omni, Anywhere, Direction, Strike, Breaking, Bouncy or Two-Way Strike; `outer_radius` (px) sets path/spoke length for Omni, Anywhere and Direction.
- `conductivity_state` (0..100) reshapes the bolt; the effect never self-animates, so keyframe it (or `turbulence`) for crackle.
- Path shape: `segments` 2..20 (default 12), `turbulence` 0..10 (offset = Turbulence/10 * 0.3 * path length), `complexity` 1..5 octaves, `fractal_type` Basic / Turbulent Smooth / Turbulent Sharp / Max / Random.
- Forks: `forking` 0..100% -> up to 4 forks, `min_forkdistance` (px) limits forks on short paths, `fork_strength`, `fork_variation`, `core_drain`, `decay`, `decay_main_core`.
- Look: `core_radius` / `core_color` solid core, `glow_radius` / `glow_opacity` / `glow_color` halo (glow_opacity 0 disables it).
- Obstacles: `alpha_obstacle` > 0 pushes segments out of opaque source pixels, < 0 keeps them inside opaque areas; `termination_threshold` tunes persistence; `main_core_collision_only` excludes forks.
- Composite: `composite_on_original` off = lightning only on transparent; on = composite over the source using `blending_mode` (default Add).

Presets: `classic_strike`, `storm_vertical`, `omni_discharge`, `breaking_bolt`, `two_way_clash`, `alpha_confined`, `neon_magenta`.

Tips:
- Use Add or Screen when compositing over footage; set `composite_on_original` false (or blending_mode None) for standalone transparent mattes.
- Collision/segment caps: 20 main segments, 4 forks, 4 segments per fork/spoke, 2 Omni spokes; Alpha Obstacle is a per-segment attenuation approximation.
- Output is RGBA8 premultiplied at source dimensions.
