---
name: mainfx-cc-particle-world
description: mainfx-cc-particle-world usage notes for the NinoCut MainFX suite.
---

Use `com.themikudev.mainfx.cc_particle_world` to generate a stateful 3D particle simulation (bursts, fountains, fire, snow, vortex funnels, bouncing spheres, floor reflections, textured bubbles).

## Recommended settings

- Producer: `producer_x/y/z` place the emitter in world units (1.0 = layer width, +Y up, +Z toward camera); `radius_x/y/z` set the spawn ellipsoid.
- Physics: `animation` (Explosive, Direction Axis, Cone Axis, Viscouse, Twirl, Twirly, Vortex, Fire, Jet Sideways, Fractal Omni, Fractal Uni) with `velocity`, `gravity` (along `gravity_direction`; Fire rises for positive gravity), `resistance`, `extra`, `extra_angle`, `inherit_velocity` (needs an animated producer) and `floor`. Birth-captured controls only affect newly born particles; `longevity` is static.
- Particle: `particle_type` (22 shapes including textured types sampling the source layer), `birth_size`/`death_size`/`size_variation`, `rotation_speed`/`initial_rotation`, `max_opacity`, `color_map` (Custom 5-stop `custom_colors`, Birth to Death, Origin to Death, Birth to Origin, Origin Constant), `birth_color`/`death_color`, `volume_shade`, `transfer_mode` (Composite, Screen, Add, Black Matte).
- Camera: `distance`, `rotation_x/y/z`, `fov`. Options: floor physics (`floor_is`: Ignored/Ice/Glue/Bounce with `bounce_amount`/`bounce_random`/`bounce_spread`), `render_particles`, `render_animation` (Standard/Reflected on Floor/Projected on Floor), `depth_cue`, `opacity_map_preset`, `composite_with_original`, `force_motion_blur`; keep `grid` Off for final output.
- Presets: fountain, fireworks, rising_fire, snow, bouncing_balls, vortex_galaxy, floor_reflection, textured_bubbles.
- State: persistent per-instance pool of 32 particles (`state_bytes = 5056`). Render multi-frame sequences (`--frames`) on one instance for continuous stateful simulation; single-frame renders pre-roll deterministically to the requested frame. Steady-state particles = min(Birth Rate * Longevity, 32). Output is premultiplied RGBA8 at source dimensions (particles only unless `composite_with_original`). Fuel: 200M/frame; default passes 64x64..256x256, lower `birth_rate` or `longevity` for larger frames.
