# Glitch

NinoCut MainFX clean-room remake of **Universe - Glitch** (Maxon / Red Giant Universe, category Stylize, catalog fx-rg-universe-glitch, plugin id com.themikudev.mainfx.universe_glitch). Output: source-sized premultiplied rgba8.

Written only from public research notes (research/parts/redgiant_u04.md, research/docs/maxon/Stylize_glitch.md); no Red Giant code, binaries or presets were used. The notes describe the controls, their meanings and a few example values (Compression 5/85, Pattern Size 1/75, WG Height 5/30, WG Pattern Size 5/40, SG examples Complexity 1/3, Aspect 0.1, SG saturation 15); no formulas or defaults are published, so every formula, default, range, cap and preset below is an explicit clean-room choice.

## Behavior

1. **Compression pass (gl_comp, rgba32f).** If Compression <= 0 it copies the source. Otherwise pixels snap to the centre of a block of size 2 + floor(c * 22) px (2..24 px, c = Compression/100), chroma is drained toward luma by keep = 1 - 0.85 c, and the premultiplied colour is posterized to lv = max(64 (1 - c)^2 + 2, 2) levels.
2. **Glitch timing (shader).** Frame gate = hash2(floor(frame) * 1.91 + 11.3, seed * 0.37 + 2.3) < Glitch Frequency/100 (0% = never, 100% = always). Animation tick t = floor(time * Glitch Speed); the tick seed fs = t * 13.37 + seed * 5.11 + Glitch Speed Random/100 * gate * 41 mixes per-tick variation.
3. **Wide glitches.** Band height h = max(WG Height, 5) px. Each band b = floor(y/h) is active when hash(b) < (Wide Glitches/100) * 0.55. Inside an active band, stripes of height WG Pattern Size define hash colours (r, g, b); saturation s = WG Saturation applied as mix(luma, rgb, s). WG Color Displacement adds (hash - 0.5) * 2 * (WG Displacement X, Y) px. With WG Difference Glitches on, a second band grid offset by h/2 is active when hash < (Wide Glitches/100) * 0.30 with its own stripe colour; WG Difference Displacement adds 60% of the displacement. Active colour bands composite in WG Blend Mode; difference bands force Difference mode.
4. **Small glitches.** Cell height = max(SG Size, 2) px, cell width = height * SG Aspect. Complexity subdivides cells into n x n sub-cells (n = floor(SG Complexity), 1..6). A sub-cell is active when hash < (Small Glitches/100) * 0.42 and a second hash < 0.85. Inside active cells, pattern cells of SG Pattern Size (height Pattern Size * SG Pattern Aspect) give four hashes: three colour hashes (saturated by SG Saturation) and one activity hash. SG Displacement X/Y add (hash - 0.5) * 2 * displacement px. Colour blocks composite in SG Blend Mode.
5. **Base fetch.** Displacements from active wide/small layers sum to one offset (ox, oy). With Compression Last OFF the offset samples the gl_comp pass (nearest, clamp); with Compression Last ON it samples the original source, and colour-level compression (luma/chroma drain + posterize) is applied to the glitched result instead.
6. **Blend modes.** Difference |s - c|, Normal c, Exclusion s + c - 2sc, Screen 1 - (1-s)(1-c), Add s + c, Multiply sc, Color sl + (c - cl) (base luma + colour chroma), Lighten max, Darken min; all clamped 0..1.
7. **Legacy Mode.** Multiplies RGB by 0.86 + 0.28 * hash(floor(x/4), floor(y/4) + tick) as a deterministic blocky tape texture.
8. **Unmult.** When on, straight colour c is recovered, d = max(c), alpha = clamp(src_alpha * d, 0, 1), output RGB = c / d * alpha (black background becomes transparent). Otherwise alpha is the fetched base alpha.

Alpha: all glitch/compression math runs on premultiplied values; alpha follows the displaced base unless Unmult derives a new key.

## Parameters
| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| compression | float | 30 | 0..100 | Compression | Internet-video compression: higher values remove more detail and colour (documented comparison values 5 and 85). Blocks grow from 2 to 24 px, chroma is drained toward luma and colours are posterized. |
| compression_last | bool | false | bool | Compression | Off (default): compression applies to the image first, then glitches are layered on top. On: glitches look less defined because colour-level compression is applied to the glitched result. |
| glitch_frequency | float | 75 | 0..100 (%) | Glitch | Chance in percent that a video frame glitches (0 = none, 50 = half of all frames, 100 = virtually every frame; documented keyframable/audio-linkable). |
| glitch_speed | float | 8 | 0..60 | Glitch | Rate of glitch animation: animation tick = floor(time * speed) (higher = faster, documented). |
| glitch_speed_random | float | 30 | 0..100 (%) | Glitch | Chance in percent that glitch animation speeds vary from one tick to another (documented percentage). |
| legacy_mode | bool | false | bool | Glitch | Enables a deterministic blocky 4 px tape texture map inspired by the legacy Universe texture (clean-room approximation). |
| small_glitches | float | 25 | 0..100 | Glitch | Density/number of small glitches on screen (0 = none; higher fills more of the frame). |
| sg_blend_mode | enum | Difference | Difference, Normal, Exclusion, Screen, Add, Multiply, Color, Lighten, Darken | Small Glitch Settings | Blending mode for small glitch colour blocks (Difference and Normal documented; others clean-room extensions). |
| sg_saturation | float | 5 | 0..30 | Small Glitch Settings | Saturation multiplier of small glitch colour (docs: little difference beyond 15 with some modes). |
| sg_complexity | float | 1 | 1..6 | Small Glitch Settings | Glitch shape complexity: 1 = regular blocks, higher values subdivide cells into up to 6x6 more random blocks (documented examples 1 and 3). |
| sg_size | float | 14 | 1..200 (px) | Small Glitch Settings | Small glitch cell height in pixels; higher numbers make bigger glitches. |
| sg_aspect | float | 1 | 0.05..8 | Small Glitch Settings | Width aspect ratio of small glitches: 1 = square, >1 = rectangular, <1 = tall and thin (documented, e.g. 0.1). |
| sg_pattern_size | float | 20 | 1..200 (px) | Small Glitch Settings | Size of the colour/displacement pattern inside glitches in pixels (documented examples 1 and 75; higher zooms in). |
| sg_pattern_aspect | float | 1 | 0.05..8 | Small Glitch Settings | Aspect ratio (width) of the small glitch colour/displacement pattern (1 = square, >1 = wide, <1 = tall/thin). |
| sg_displacement_x | float | 30 | -200..200 (px) | Small Glitch Settings | Horizontal pixel displacement of pixels inside active small glitches (higher = more displacement). |
| sg_displacement_y | float | 0 | -200..200 (px) | Small Glitch Settings | Vertical pixel displacement of pixels inside active small glitches. |
| wide_glitches | float | 35 | 0..100 (%) | Wide Glitch Settings | Likelihood in percent of wide glitch bands appearing (higher = more wide glitches; documented keyframable/audio-linkable). |
| wg_height | float | 20 | 5..300 (px) | Wide Glitch Settings | Height in pixels of areas affected by wide glitches (documented minimum 5, examples 5 and 30). |
| wg_blend_mode | enum | Exclusion | Difference, Normal, Exclusion, Screen, Add, Multiply, Color, Lighten, Darken | Wide Glitch Settings | Blending mode for wide glitch colour bands (Exclusion, Normal and Color documented; others clean-room extensions). |
| wg_saturation | float | 5 | 0..30 | Wide Glitch Settings | Saturation multiplier of wide glitch colour (lower drains colour, higher saturates). |
| wg_difference_glitches | bool | true | bool | Wide Glitch Settings | Enables a second level of wide glitching: difference bands offset by half a band height, composited in Difference mode. |
| wg_pattern_size | float | 10 | 1..200 (px) | Wide Glitch Settings | Height in pixels of colour/displacement stripes inside wide glitch bands (documented examples 5 and 40; higher = taller stripes, less complex). |
| wg_color_displacement | bool | false | bool | Wide Glitch Settings | Whether pixels within wide colour glitch bands displace by WG Displacement X/Y. |
| wg_difference_displacement | bool | false | bool | Wide Glitch Settings | Whether pixels within wide difference glitch bands displace (60% of WG Displacement X/Y). |
| wg_displacement_x | float | 40 | -200..200 (px) | Wide Glitch Settings | Horizontal pixel displacement scale for wide glitch bands. |
| wg_displacement_y | float | 0 | -200..200 (px) | Wide Glitch Settings | Vertical pixel displacement scale for wide glitch bands. |
| random_seed | float | 0 | 0..10000 | Glitch | Recalculates all random glitch values; change it to vary looks or differentiate multiple layers. |
| unmult | bool | false | bool | Output | Removes a black background by deriving alpha from the brightest channel and unpremultiplying RGB (compositing aid). |

## Presets
| Preset | Description |
| --- | --- |
| bad_stream | Low-bandwidth stream: wide Exclusion bands + small Difference blocks at 85% glitch frequency. |
| compressed_mess | Heavy compression with dense Normal small glitches, wide bands and both displacements. |
| subtle_hiccup | Light occasional compression hiccup for subtle texture. |
| rgb_corruption | Colourful corrupted blocks with Color wide bands and Compression Last. |
| wide_bands | Scene-spanning wide glitch bands with difference bands and heavy displacement. |
| datamosh_blocks | Large regular blocks shifted far with compressed-last result. |
| slim_tears | Tall thin Normal-mode glitch blocks with vertical displacement (SG Aspect 0.1). |
| legacy_tape | Slow legacy-texture tape look with rare larger blocks. |

## Clean-room approximations

- **Documented**: Compression (5, 85), Compression Last (default off: compression first, glitches on top; on: compression at the end), Glitch Frequency (0..100%, chance per frame, audio/keyframe linkable), Glitch Speed, Glitch Speed Random (%), Legacy Mode (legacy texture map), Small Glitches, SG - Blending Mode (Difference, Normal documented), SG - Saturation (15 threshold mention), SG - Complexity (examples 1, 3), SG - Size (zoom in = bigger), SG - Aspect (1 square, >1 wide, <1 tall/thin, e.g. 0.1), SG - Pattern Size (1, 75), SG - Pattern Aspect, SG - Displacement X/Y, Wide Glitches, WG - Height (min 5, 5 vs 30), WG - Blending Mode (Exclusion, Normal, Color documented), WG - Saturation, WG - Difference Glitches, WG - Pattern Size (5, 40), WG - Color/Difference Displacement, WG - Displacement X/Y, Random Seed, Unmult.
- **Clean-room choices**: every numeric default and range; compression as block-centre sampling + chroma drain + posterize with 2..24 px blocks; Compression Last applying only colour-level compression (luma drain + posterize) since the glitched result cannot be re-blocked in a single pass; frame-hash probability gating; timing model t = floor(time*speed) and speed-random seed mixing; active band/sub-cell probabilities (0.55, 0.30, 0.42, 0.85); stripe/sub-cell hashing; saturation formula mix(luma, rgb, s); displacement scaling (hash - 0.5) * 2 * px with 60% for difference bands; Legacy Mode as a 4 px hash texture; Unmult using the brightest straight channel; blend formulas; all preset names and looks.
- Glitches are stochastic per frame and seed; raise Glitch Frequency to 100 for glitches on every frame. Displaced pixels clamp to the frame edge.

## Fuel and limits

- Passes: 1 rgba32f pass + final shader (limit 8).
- Early-outs: Compression <= 0 copies source in gl_comp; Glitch Frequency 0 or the frame gate failing skips all glitch hashing and only fetches the base; wide/small blocks are skipped when Wide Glitches/Small Glitches are 0.
- Per pixel: gl_comp 4 nearest reads (or 4 source reads); shader 4 nearest reads (source or gl_comp) and at most ~20 hash2 evaluations when active (about 6 for wide colour, 7 for difference band, 6 for small block, 1 gate, 1 legacy texture). No loops, buffers, state or extra inputs; nearest sampling only.
- Designed for the SDK 1.8.0 fuel budget min(2B, 200M + px*1024); typical presets should fit HD, heavy all-active configurations are closest to the ceiling. Build-only validation (no CLI renders were run).

## Build

    Build.exe --dir plugins\universe_glitch --check --json
    Build.exe --dir plugins\universe_glitch --out D:\fx\ninocut-fx-test\wave7\universe_glitch\plugin.wasm --no-package --json

License MIT. Original NinoCut DSL v3 clean-room implementation from public research notes.
