---
name: mainfx-foam
description: mainfx-foam usage notes for the NinoCut MainFX stateful Foam simulation effect.
---

# Foam (native After Effects Simulation effect)

Use `com.themikudev.mainfx.foam` to simulate bubbles/foam/particle swarms (soap bubbles, froth, flocks, ants, crowds) over a layer. It is a persistent-state v3 image plugin (RGBA8, same dimensions, 39456 state bytes): one instance advances its bubble simulation sequentially across rendered frames; frame 0 starts from a pre-rolled 2 s warm-up.

## Recommended settings
- Start with `--effect-preset glossy_foam` (translucent foam), `soap_bubbles` (iridescent, pops early), `flock` (velocity-aligned solid birds), `ants_columns`, `crowd_entry`, `oil_clusters`, `spit_froth`, `soft_foam`, `reflective`, `intense_flow`, or `draft_wireframe` / `draft_flow_map` for fast previews.
- Render sequences with `--frames 0:N` for motion; single frames show pre-rolled foam. `--split` workers and separate render calls restart from fresh state.
- Producer: `producer_point` [x,y] normalized, `producer_x_size`/`producer_y_size` fractions of layer width/height, `production_rate` bubbles per 1/30 s (30*rate/s), `zoom_producer_point` on = moves with universe.
- Bubbles: `size` 0.5 default (radius = size*0.25*min(W,H) px), `size_variance` 0..1, `lifespan` seconds, `bubble_growth_speed`, `strength` (1 = never pops early), `random_seed` int.
- Physics: `initial_speed` / `wind_speed` in layer heights per second, `initial_direction` / `wind_direction` degrees CCW from +X (90 = up), `turbulence`, `wobble_amount`, `repulsion` (0 = pass through), `pop_velocity`, `viscosity`, `stickiness`.
- Universe: `zoom` 0.1..8, `universe_size` 0.1..4 (bubbles pop after completely leaving; >1 emits outside frame).
- Rendering: `blend_mode` Transparent / Solid Old On Top / Solid New On Top, `bubble_texture` (Soft Bubble, Glossy Bubble, Soap Bubble, Spit, Flock Bird, Ant, Crowd Dot, User Defined), `bubble_orientation` Fixed / Physical Orientation / Bubble Velocity, `reflection_strength` + `reflection_convergence` (needs `environment_map` input).
- Flow Map: `--effect-input flow_map=map.png` (luminance height map, white high, first frame), `flow_map_steepness` (bubbles move downhill away from white), `flow_map_fits` Layer/Universe, `simulation_quality` Normal/High/Intense (1/2/4 substeps).
- User Defined texture: `--effect-input bubble_texture_layer=sprite.png`. Note that without that input User Defined draws nothing; without `environment_map` non-zero reflection strength mixes toward black.

## Limits
Max 128 live bubbles, 4096 grid nodes per frame, 6 candidate visits per age bucket per pixel (<= 24), own-cell neighbor scan up to 6 neighbors, RGBA8 only, host fuel 200M/frame. Preset textures are clean-room procedural sprites (not Adobe's 64x64 bitmaps); Solid mode ordering is exact only across the 4 age buckets. Draft views output an opaque wireframe canvas (red universe rectangle, red producer ellipse, blue bubble ellipses; Draft + Flow Map adds grayscale flow map background).

See README.md for full clean-room formulas, state array layout and parameter table.
