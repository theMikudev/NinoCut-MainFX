---
name: cc-particle-systems-ii
description: When and how to use the CC Particle Systems II particle simulation effect.
---

# CC Particle Systems II

Use `com.themikudev.mainfx.cc_particle_systems_ii` to generate animated particle effects
(fountains, fireworks, smoke, swirling bubbles, vortex funnels, matte shadows, source-textured
polygons) over or instead of the source layer. It keeps a persistent 64-particle pool, so it is
meant for renders where frames are processed in order.

## Recommended presets

- `spark_fountain`: upward additive line sparks arcing under gravity.
- `fireworks`: explosive burst of additive stars.
- `smoke_plume`: buoyant textured-free smoke spheres that grow and fade.
- `twirl_bubbles`: Screen-blended bubble whirlpool.
- `vortex_stars`: rising Vortex funnel of additive stars.
- `source_twirl`: Twirly source-textured quads coloured from the source origin.
- `matte_shadows`: Black Matte bubble shadows darkening the layer.
- `transparent_confetti`: particles only (Composite With Original off) from source-coloured textured triangles.

## How to drive it

- Start from a preset (`--effect-preset spark_fountain`) and override a few parameters with
  `--effect-params`. Example: `{"birth_rate": 60, "velocity": 140, "gravity": 160}`.
- `longevity` is seconds and is not animatable (documented limitation). Keep
  `birth_rate * longevity <= 64` for the intended density; higher rates recycle the oldest particles early.
- `velocity` is px/s and `gravity` is px/s^2, so scale them with the layer height (values suited to a
  64 px test frame look slow on a 1080 px frame).
- `direction` is degrees (0 = right, 90 = up). It also drives the rotation rate (rad/s) of Twirl,
  Twirly, Vortex and the spin of polygons.
- Animate `position` to move the producer; with `inherit_velocity` non-zero (negative for rocket
  flames) and `animation: "Jet Sideways"` particles follow the emitter motion. Remember the 3
  sequential-frame state rules in the README (a frame jump resets and pre-rolls deterministically).
- Use `color_map: "Origin to Death"` / `"Origin Constant"` or textured particle types to pick up
  colours/texture from the source layer; turn on `source_alpha_inherit` to emit only from opaque
  regions (ignored for Origin Constant).
- `transfer_mode` only affects particle overlap: Composite, Screen, Add or Black Matte (black occluding
  shadow matte). `composite_with_original` (clean-room switch, default true) decides whether the
  particle layer goes over the source or over transparent black.

## Limits to respect

- Pool cap: 64 live particles; at most 8 births per simulation step; at most 4 source-alpha birth attempts.
- Defaults/ranges/formulas are clean-room choices (the original documents no numbers); see README.md.
- Sequential multi-frame renders keep state; single-frame renders and frame jumps reset and pre-roll.
