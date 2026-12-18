---
name: mainfx-cc-snowfall
description: mainfx-cc-snowfall usage notes for the NinoCut MainFX suite.
---

# CC Snowfall

Use `com.themikudev.mainfx.cc_snowfall` to generate falling procedural snow over or around the source layer (After Effects / CycoreFX CC Snowfall clean-room remake). No extra inputs required; `source` supplies compositing and optional Background Illumination.

## Key controls

- `flakes` 1..2000, `size` 0.2..30 px, `size_variation`, `scene_depth` 0..2000 px (400 = full near/far perspective).
- Motion: `speed` px/s (negative rises), `wind` px/s, `spread`, `speed_variation`, `wind_variation`.
- Wiggle: `wiggle_amount` px, `wiggle_frequency` Hz, both variations, `stochastic_wiggle` (fractal motion).
- Look: `flake_flatness` % (tumbling 3D discs), `color`, `opacity` %.
- Lighting: `influence` %, `spread_width`/`spread_height` px for the blurred source-light taps.
- Composite: `transfer_mode` Composite | Lighten, `composite_with_original` (default on), `embed_depth` % (0 = all snow in front of source, 100 = all behind; only used when compositing with original).
- Extras: `offset` vec2 px, `ground_level` % (0 = bottom, 100 = horizon at mid-frame), `random_seed` (not animatable).

## Presets and ranges

- `gentle_snow` for a balanced default look; `blizzard` for dense fast diagonal snow; `sparse_drift` for a few slow flakes; `flat_turn` to showcase `flake_flatness`; `ground_fade` for Ground Level + Embed Depth; `lit_snow` for Background Illumination with Lighten.
- Typical ranges: `flakes` 20..600 (small frames saturate near 170 flakes at Size 2 on 64x64), `size` 1..6 px, `wiggle_amount` 2..20 px, `wiggle_frequency` 0.2..2 Hz.
- Animate `speed`, `wind`, `offset`, `ground_level` and `embed_depth` with keyframes for gusts, panning or ground sweeps. Use `random_seed` changes on separate layers for unique but matching snowfall.
