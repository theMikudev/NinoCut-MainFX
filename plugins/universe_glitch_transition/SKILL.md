---
name: mainfx-universe-glitch-transition
description: mainfx-universe-glitch-transition usage notes for the NinoCut MainFX suite.
---

# Glitch Transition (Universe)

Use `com.themikudev.mainfx.universe_glitch_transition` as a two-input Universe transition. Source is the outgoing clip A; the required image input `to` (`--effect-input to=<image>`) is the incoming clip B. Keyframe `mix` 0..100% (0 = pure source, 100 = pure `to`, both exact early-outs).

Key controls:
- `transition_style` (enum, default "Small & Medium"): Look/style of the glitch chunks: 14 styles control chunk height, block vs. full-width rows and chunk width. Small & Medium, Super Slim, Big Chunks and Large & Wide are the four styles named in the vendor research; the other ten names/geometries are clean-room variants because the vendor's full 14-style list is unpublished.
- `compression_max` (float, default 35): Internet-video compression look. Clean-room: block size 2..24 px (used as a nearest sample grid before glitches when Compression Last is off), chroma drain toward luma up to 75% and posterization from 12 down to 2 levels. Research says artifacts increase subtly to 50% and become much more pronounced beyond 50% to 100%.
- `compression_last` (bool, default false): Off (default): compression is applied to the image first and glitches layer over it. On: glitches are created first and colour-level compression (posterization/chroma drain) is applied at the end, so they look less defined.
- `rgb_split_max` (float, default 20): Maximum red/blue channel separation during the transition in quarter-pixel units (split = RGB Split Max * 0.25 * envelope px, sampled as R at x-split and B at x+split; negative values reverse the separation). Research compares 15 and -60.
- `small_glitches_max` (float, default 40): Maximum density of small glitches: probability that a chunk row/block becomes an active glitch = Small Glitches Max/100 * envelope * 0.8.
- `wide_glitches_max` (float, default 40): Maximum density of wide glitches: probability that a wide full-width band is active = Wide Glitches Max/100 * envelope * 0.9 (research compares 0 and 100).
- `size` (float, default 40): Scales all glitch chunks: sizeFactor = 0.2 + Size/62.5, so Size 50 is the reference chunk size, 100 is 1.8x and 1 is about 0.22x (research compares 20 and 90).
- `color_mode` (enum, default "Screen"): Blending mode used to composite active glitch colour blocks over the transitioning footage. The vendor option list is not documented; these eight common modes are clean-room choices.
- `color_saturation` (float, default 5): Saturation multiplier of the glitch colour: 5 is neutral (1.0x), 0 removes all glitch colour, >5 boosts chroma. Research notes little difference beyond 15 with some modes.
- `displacement` (float, default 35): Displaces pixels inside active glitches left/right and up/down; amplitude = Displacement * 0.5 px at peak envelope (research compares 0 and 100).
- `random_seed` (int, default 1): Seed for the deterministic hash equations that generate chunk thresholds, wide bands, glitch activity, offsets, colours and animation ticks.
- `unmult` (bool, default false): Removes a black background from footage by treating peak RGB as a matte scale: output alpha = alpha * max(R,G,B) (black becomes transparent, premultiplied RGB is unchanged).

Presets: `compressed_mess`, `analog_tear`, `datamosh_stream`, `broadcast_low_bandwidth`, `super_slim_split`, `big_chunks_clean`.

Hash chunky glitch wipe: chunks flip A->to when blended static/tick threshold < mix; active small/wide glitches (probability Small/Wide Max/100 * ent * {0.8,0.9}) displace sampling, RGB Split shifts R/B by +/-RGB Split Max*0.25*ent px, compression quantizes/posterizes before (or after with Compression Last), active glitches overlay hashed colours via Color Mode/Saturation, Random Seed drives all hashes, Unmult multiplies alpha by peak RGB. 14 styles: 4 documented (Small & Medium, Super Slim, Big Chunks, Large & Wide) + 10 clean-room variants.

Approximations: - **Fuel:** single pass, no loops over kernels, passes or aux buffers. When Compression Last is off the shader uses nearest taps for the chosen clip only (4 RGBA reads: R at x-split, G/B at separated x, A at center), about a dozen hash lookups, 1 sin and basic arithmetic; endpoints cost one nearest copy.

See README.md for the full parameter table and clean-room notes.
