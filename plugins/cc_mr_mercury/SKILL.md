---
name: mainfx-cc-mr-mercury
description: mainfx-cc-mr-mercury usage notes for the NinoCut MainFX suite stateful CC Mr. Mercury remake.
---

# CC Mr. Mercury (com.themikudev.mainfx.cc_mr_mercury)

Use this stateful Simulation effect to emit and animate liquid blobs (mercury, molten metal, dripping water, gooey metaballs). It renders premultiplied RGBA8 blobs on a transparent background and uses the source layer as a reflection map; render sequentially (--frames START:END) because particle state persists across frames within one render session.

- Producer: `producer` (normalized X,Y; default 0.5,0.55), `radius_x` (0.26 of layer width), `radius_y` (0.18 of layer height).
- Motion: `animation` (Explosive, Fractal Explosive, Twirl, Twirly, Vortex, Fire, Direction, Direction Normalized, Bi-Directional, Bi-Directional Normalized, Jet, Jet Sideways), `direction` (deg, 0=right, 90=down), `velocity` (%-height/s at birth, negative reverses), `resistance` (drag/s), `gravity` (%-height/s^2; positive rises in Fire and Vortex), `extra` (cone degrees for Direction modes, oscillation for Fire, randomness for Jet, fractal variation, swirl deceleration).
- Blobs: `birth_rate` (blobs/s), `longevity` (s, non-animatable), `blob_influence` (attraction, default 45), `influence_map` (Blob out, Blob in, Blob in & out, Blob out sharp, Constant Blobs), `blob_birth_size` / `blob_death_size` (%-height radius).
- Light: `using` Effect Light or AE Lights (neutral fixed fallback), then `light_intensity`, `light_color`, `light_type` (Distant/Point), `light_height`, `light_position`, `light_direction`.
- Shading: `ambient`, `diffuse`, `specular`, `roughness` (opposite of shininess), `metal` (100 = layer reflection color, 0 = light color).

Presets: liquid_fountain, explosive_burst, molten_drip, chrome_twirl, vortex_funnel, fire_plume, bi_jet, gooey_metaballs, molten_gold, ae_lights_teal.

Limits: 128 live blobs max (Birth Rate x Longevity > 128 is clipped); default and presets keep ~11..15 live blobs so 128x128 and 256x256 renders stay within the 200M fuel budget. Fresh state (or a backwards time jump / jump > 1.5 s) pre-rolls one Longevity window so frame 0 already shows blobs. Jet/Jet Sideways need an animated `producer`. Keep `longevity` static. Full formulas and clean-room notes are in README.md.
