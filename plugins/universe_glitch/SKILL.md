---
name: mainfx-universe-glitch
description: mainfx-universe-glitch usage notes for the NinoCut MainFX suite.
---

# Glitch

Clean-room remake of Universe Glitch (com.themikudev.mainfx.universe_glitch, catalog fx-rg-universe-glitch): compressed, glitched-video look with wide bands, small blocks, colour separation and unmult.

## Controls and defaults

- compression 0..100 (30), compression_last off. Compression first unless Compression Last is on (then colour-level compression is applied after glitches).
- glitch_frequency 0..100% (75; frame chance), glitch_speed 0..60 (8), glitch_speed_random 0..100% (30), legacy_mode off.
- small_glitches 0..100 (25). SG group: blend mode Difference (Normal, Exclusion, Screen, Add, Multiply, Color, Lighten, Darken), saturation 0..30 (5), complexity 1..6 (1), size 1..200 px (14), aspect 0.05..8 (1), pattern size 1..200 px (20), pattern aspect 0.05..8 (1), displacement X -200..200 (30), Y (0).
- wide_glitches 0..100% (35). WG group: height 5..300 px (20), blend mode Exclusion, saturation 0..30 (5), difference glitches on, pattern size 1..200 px (10), color displacement off, difference displacement off, displacement X -200..200 (40), Y (0).
- random_seed 0..10000 (0), unmult off.

## Presets

- bad_stream - 85% frequency, Difference blocks + Exclusion bands.
- compressed_mess - compression 85, frequency 100, dense Normal blocks, both displacements.
- subtle_hiccup - 25% frequency, tiny 10 px blocks and sparse bands.
- rgb_corruption - Color wide bands, saturated Difference blocks, compression last.
- wide_bands - Wide Glitches 90, WG Height 40, difference bands + displacement.
- datamosh_blocks - 48 px blocks displaced 120 px, compression last.
- slim_tears - SG Aspect 0.1 tall thin glitch blocks, vertical displacement 60 px.
- legacy_tape - Legacy Mode tape texture, slow speed, 8 px blocks.

## Tips

- Glitches are stochastic per frame: set glitch_frequency to 100 for every-frame glitching, or animate the parameter (audio-style keyframes) for bursts.
- Use sg_aspect > 1 for horizontal slices, < 1 (e.g. 0.1) for tall thin tears; sg_complexity 3-5 breaks blocks into random quarters.
- Difference and Normal are the documented small-glitch modes; Exclusion/Normal/Color are the documented wide-glitch modes.
- Compression Last makes glitches look soft and mixed into footage; leave it off for sharp bright glitch blocks.
- Fuel: 1 pass + shader, ~4-8 nearest reads and at most ~20 hash2 calls per active pixel; early-outs when frequency gate fails or modules are zero. Build-only validation; no CLI renders were run.