# Glitch Transition (Universe)

NinoCut MainFX effect `com.themikudev.mainfx.universe_glitch_transition`, a clean-room remake of the Maxon / Red Giant **Universe** transition **Glitch Transition** (vendor help page: <https://help.maxon.net/rg/en-us/Content/html/Transitions_glitch-transition.html>). Not affiliated with or endorsed by Maxon / Red Giant. Implemented only from the public help-page description in the local research notes; no third-party code was used. **source** is the outgoing clip A; the required image input **`to`** is the incoming clip B (supply with `--effect-input to=shot2.png`).

## Behavior

Transitions from source A to the incoming input 'to' through the look of compressed, glitched video and low-bandwidth broadcasts. Hash-partitioned glitch chunks flip from A to B as Mix rises while tightly animated small glitches and wide bands displace pixels, separate RGB channels, overlay saturated colour blocks (Color Mode), and add blocky compression artifacts (before glitches by default, or after glitches with Compression Last). Random Seed drives every hash; Unmult can remove black backgrounds. Mix 0 and Mix 100 are exact passthroughs.

- **Progress early-outs:** `mix <= 0` returns the exact source pixels; `mix >= 100` returns the exact `to` input (both are direct nearest-copy branches). Intermediate values run the transition.

- **14 Transition Styles:** chunks are defined by a reference height and block width, scaled by `sizeFactor = 0.2 + Size/62.5`. Documented style names are `Small & Medium` (22 px rows), `Super Slim` (6 px rows), `Big Chunks` (90 px rows, 140 px blocks) and `Large & Wide` (150 px full-width rows); the vendor's complete list and geometry are unpublished, so `Tiny Blocks`, `Medium Blocks`, `Tall Columns`, `Wide Bands`, `Fine Slices`, `Half Frames`, `Vertical Strips`, `Checker Blocks`, `Mixed Chunks` and `Mega Chunks` are clean-room additions.
- **Chunk flip:** each chunk row/block has a static hash threshold blended 50/50 with a per-tick hash threshold; chunks pick `to` when `threshold < progress`, otherwise source A. Animation ticks at 12 Hz: `tick = floor(time*12 + 1)`, mixed with Random Seed.
- **Small and wide glitches:** at the mid-transition envelope `sin(pi*progress)`, a small chunk is active with probability `Small Glitches Max/100 * env * 0.8`; a wide full-width band (height `max(6, chunkHeight*1.5 + 18*sizeFactor)`) is active with probability `Wide Glitches Max/100 * env * 0.9`. Active glitches shift the sampling coordinate by up to about +/-0.5*Displacement (small) or +/-1.6*Displacement px horizontally (wide), using per-tick hashes.
- **RGB Split Max:** signed per-channel separation `RGB Split Max * 0.25 * env` px; R is sampled at `x - split`, G at `x`, B at `x + split` (negative values reverse the direction). Sampling is nearest-neighbour, clamped at the borders.
- **Compression:** when Compression Last is off, coordinates are snap-quantized to a 2..24 px block grid, then RGB is chroma-drained toward luma (up to 75%) and posterized from 12 to 2 levels before glitch layers. With Compression Last on, that colour stage runs after glitch compositing instead, flattening the glitches without pre-block sampling.
- **Glitch colour blocks:** active glitches generate a bright hashed RGB colour, luma-drained/re-saturated by `Color Saturation / 5` (clamped 0..3x) and blended over the footage in one of eight Color Modes (Normal, Screen, Add, Difference, Exclusion, Multiply, Overlay, Hard Light) with weight 0.5..0.9 (small) or 0.72..0.97 (wide).
- **Unmult:** clean-room matte removal multiplies output alpha by `max(R,G,B)`; premultiplied RGB is unchanged, so black areas become transparent.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| mix | float | 0 | 0..100 % | Getting Started | Transition progress from the outgoing source (0%) to the incoming input 'to' (100%). Keyframe Mix 0..100; 0 and 100 are exact passthroughs. |
| transition_style | enum | "Small & Medium" | Small & Medium, Super Slim, Big Chunks, Large & Wide, Tiny Blocks, Medium Blocks, Tall Columns, Wide Bands, Fine Slices, Half Frames, Vertical Strips, Checker Blocks, Mixed Chunks, Mega Chunks | Modify the Transition | Look/style of the glitch chunks: 14 styles control chunk height, block vs. full-width rows and chunk width. Small & Medium, Super Slim, Big Chunks and Large & Wide are the four styles named in the vendor research; the other ten names/geometries are clean-room variants because the vendor's full 14-style list is unpublished. |
| compression_max | float | 35 | 0..100 % | Modify the Transition | Internet-video compression look. Clean-room: block size 2..24 px (used as a nearest sample grid before glitches when Compression Last is off), chroma drain toward luma up to 75% and posterization from 12 down to 2 levels. Research says artifacts increase subtly to 50% and become much more pronounced beyond 50% to 100%. |
| compression_last | bool | false | bool | Modify the Transition | Off (default): compression is applied to the image first and glitches layer over it. On: glitches are created first and colour-level compression (posterization/chroma drain) is applied at the end, so they look less defined. |
| rgb_split_max | float | 20 | -100..100 | Modify the Transition | Maximum red/blue channel separation during the transition in quarter-pixel units (split = RGB Split Max * 0.25 * envelope px, sampled as R at x-split and B at x+split; negative values reverse the separation). Research compares 15 and -60. |
| small_glitches_max | float | 40 | 0..100 % | Modify the Transition | Maximum density of small glitches: probability that a chunk row/block becomes an active glitch = Small Glitches Max/100 * envelope * 0.8. |
| wide_glitches_max | float | 40 | 0..100 % | Modify the Transition | Maximum density of wide glitches: probability that a wide full-width band is active = Wide Glitches Max/100 * envelope * 0.9 (research compares 0 and 100). |
| size | float | 40 | 1..100 | Modify the Transition | Scales all glitch chunks: sizeFactor = 0.2 + Size/62.5, so Size 50 is the reference chunk size, 100 is 1.8x and 1 is about 0.22x (research compares 20 and 90). |
| color_mode | enum | "Screen" | Normal, Screen, Add, Difference, Exclusion, Multiply, Overlay, Hard Light | Modify the Transition | Blending mode used to composite active glitch colour blocks over the transitioning footage. The vendor option list is not documented; these eight common modes are clean-room choices. |
| color_saturation | float | 5 | 0..30 | Modify the Transition | Saturation multiplier of the glitch colour: 5 is neutral (1.0x), 0 removes all glitch colour, >5 boosts chroma. Research notes little difference beyond 15 with some modes. |
| displacement | float | 35 | 0..100 px | Modify the Transition | Displaces pixels inside active glitches left/right and up/down; amplitude = Displacement * 0.5 px at peak envelope (research compares 0 and 100). |
| random_seed | int | 1 | 0..99999 | Modify the Transition | Seed for the deterministic hash equations that generate chunk thresholds, wide bands, glitch activity, offsets, colours and animation ticks. |
| unmult | bool | false | bool | Modify the Transition | Removes a black background from footage by treating peak RGB as a matte scale: output alpha = alpha * max(R,G,B) (black becomes transparent, premultiplied RGB is unchanged). |

## Inputs and output

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Incoming footage (clip B) revealed by the glitch transition; supply with --effect-input to=<image>. |

- Output formats: `rgba8`; dimensions: `same`.

## Presets

| Preset | Description | Key values |
| --- | --- | --- |
| compressed_mess | Heavily compressed Large & Wide glitches: Compression 85, Wide Glitches 100, RGB Split -60, Size 70, Screen glitch colour. | transition_style="Large & Wide", compression_max=85, compression_last=false, rgb_split_max=-60, small_glitches_max=50, wide_glitches_max=100, size=70, color_mode="Screen" |
| analog_tear | Analog tape tear with Small & Medium chunks, Difference colour blocks, strong RGB split and displacement. | transition_style="Small & Medium", compression_max=30, compression_last=false, rgb_split_max=35, small_glitches_max=65, wide_glitches_max=70, size=45, color_mode="Difference" |
| datamosh_stream | Datamosh-style Medium Blocks with Compression Last enabled, Overlay blend and high displacement. | transition_style="Medium Blocks", compression_max=70, compression_last=true, rgb_split_max=15, small_glitches_max=80, wide_glitches_max=35, size=55, color_mode="Overlay" |
| broadcast_low_bandwidth | Low-bandwidth broadcast look with Super Slim slices, Compression 60, Add colour blocks and Unmult. | transition_style="Super Slim", compression_max=60, compression_last=false, rgb_split_max=40, small_glitches_max=60, wide_glitches_max=50, size=30, color_mode="Add" |
| super_slim_split | Extreme Super Slim rows with strong reversed RGB split -80 and dense wide glitches. | transition_style="Super Slim", compression_max=20, compression_last=false, rgb_split_max=-80, small_glitches_max=40, wide_glitches_max=90, size=25, color_mode="Screen" |
| big_chunks_clean | Uncompressed Big Chunks with Normal blending and only light glitching. | transition_style="Big Chunks", compression_max=0, compression_last=false, rgb_split_max=10, small_glitches_max=20, wide_glitches_max=30, size=60, color_mode="Normal" |

## Clean-room approximations and fuel

- **Fuel:** single pass, no loops over kernels, passes or aux buffers. When Compression Last is off the shader uses nearest taps for the chosen clip only (4 RGBA reads: R at x-split, G/B at separated x, A at center), about a dozen hash lookups, 1 sin and basic arithmetic; endpoints cost one nearest copy.

## Build and usage

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\universe_glitch_transition' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\universe_glitch_transition' --out 'D:\fx\ninocut-fx-test\wave20\universe_glitch_transition\plugin.wasm' --no-package --json
ninocut render start project.json --output out.mp4 --frames 0:60 --effect-plugin com.themikudev.mainfx.universe_glitch_transition --effect-input to=./shot_b.png --effect-preset compressed_mess --effect-params '{"mix":{"keyframes":[{"frame":0,"value":0},{"frame":59,"value":100}],"interpolation":"linear"}}' --session-id <ID> --json
```

License MIT.
