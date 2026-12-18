---
name: mainfx-cc-bubbles
description: mainfx-cc-bubbles usage notes for the NinoCut MainFX suite.
---

# CC Bubbles

Use `com.themikudev.mainfx.cc_bubbles` (clean-room remake) to generate an animated field of drifting, reflective bubbles over a transparent background.

- `bubble_amount` 1..256 (default 24): target bubble count; cells = round(W/cell) x round(H/cell) with one seeded bubble each, so the visible count can differ.
- `bubble_speed` -400..400 % of layer height per second (default 40): positive rises, negative falls; bubbles wrap vertically. `time` drives motion.
- `wobble_amplitude` 0..100% of cell width (default 25) and `wobble_frequency` 0..20 Hz (default 1.5): side-to-side sway.
- `bubble_size` 10..300% of base radius (default 100): 100% = 0.30 * cell pitch * per-bubble 0.72..1.28.
- `reflection_type`: "Inverse Reflection" (procedural self-contained glass gradient + highlight, no source taps) or "World Reflection" (bubbles reflect the source layer via one bilinear source tap per covered pixel).
- `shading_type`: "None" (opaque), "Lighten" (white rim), "Darken" (black rim), "Fade Inwards" (transparent centres, soap bubbles), "Fade Outwards" (transparent peripheries; high bubble_amount for smoke).
- Output is premultiplied RGBA8; uncovered pixels and faded parts are transparent, so composite over footage in the host. Fixed 5x5 cell search, deterministic hashes/time, no simulation state.

Presets: `soda_rise`, `soap_bubbles`, `deep_darken`, `falling_drops`, `smoke_veil`, `dense_world`, `opaque_glass`, `big_wobble`.
