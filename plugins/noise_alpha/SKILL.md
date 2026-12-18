---
name: mainfx-noise-alpha
description: mainfx-noise-alpha usage notes for the NinoCut MainFX suite.
---

# Noise Alpha

Use `com.themikudev.mainfx.noise_alpha` to add grain or dissolve-like noise to alpha. `noise` options: Unique Random, Squared Random (static per `random_seed`), Uniform Animation, Squared Animation (animated by `noise_phase` and time; Squared = higher contrast). `amount` 0..100%; `original_alpha` Add (everywhere), Clamp (fully opaque only), Scale (proportional to opacity), Edges (partial alpha only); `overflow` Clip, Wrap Back, Wrap; `cycle_noise` + `cycle_revolutions` create a seamless loop per layer duration. RGB is preserved and re-premultiplied. Presets: unique_random, squared_random, uniform_animation, squared_animation, looping_edges, clamp_opaque.
