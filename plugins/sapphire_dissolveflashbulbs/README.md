# DissolveFlashbulbs

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_dissolveflashbulbs` (clean-room remake of Boris FX Sapphire 2027 **DissolveFlashbulbs**, `S_DissolveFlashbulbs`, category Dissolve Transitions). Output is `rgba8`, same dimensions, premultiplied RGBA. Source is the foreground/first clip; the required input **`to`** is the background/second clip (`--effect-input to=shot2.png`).

## Behavior

- **Progress** runs **0..1**. **Dissolve Off to Bg** (default): 0 = source, 1 = `to`; **Dissolve On from Bg** reverses. **Auto Trans** uses `frame/(duration*fps-1)`. Exact effective-progress early-outs: `p <= 0` returns source RGBA unchanged and `p >= 1` returns `to` RGBA unchanged.
- **Dissolve Speed** (1..10, default 3): `p_d = clamp((p - 0.5) * speed + 0.5, 0, 1)` drives the base clip mix; flash activity still ramps up and down with `env = sin(pi * p)` over the whole transition.
- **Flash grid:** `max_flashes` N (0..32) sets `cols = clamp(floor(sqrt(N * aspect)), 1, 8)` and `rows = clamp(floor(N / cols), 1, 8)`; the grid has at most N cells and each cell hosts one flash per frame. For each pixel only the 3x3 cells around its own cell are evaluated. Flash centres jitter within 18%..82% of each cell using two deterministic `hash2` values seeded by `seed`, frame index and hold age. `Flip Vertically` mirrors flash centres inside the frame.
- **Size:** flash radius is `Flash Size * 0.11 * min(w,h)`, capped at 95% of a grid cell width; vertical radius multiplies by `Flash Rel Height` (minimum 0.25 px) and is capped at 95% of a grid cell height. The cell caps guarantee that only the 3x3 neighbouring cells can touch a pixel.
- **Per-frame firing and trail:** for each age 0..`Hold Frames` (0..2), frame index is `floor(frame + 0.5) - age` and age weight is `pow(Flash Decay Rate, age)` (1 for age 0). Frame activity is `clamp(env * (1 + Flash Randomness * (2 * hash1(frame) - 1)), 0, 1)`; a cell fires when its gate hash is <= activity. `Max Flashes` is reached near the midpoint; `Flash Randomness` varies the active count frame to frame. `Vary Brightness` maps a third hash to brightness `1 - v + 2*v*h` (0.8..1.2 at default 0.2).
- **Styles:** 12 clean-room analytic shapes built around a bright core: Classic (core + cross + subtle diagonals), Star 4/6/8, Halo Ring, Soft Orb, Cross, Sparkle, Diamond, Twin Cross, Burst Dots and Comet. They are parametric approximations, not copied Sapphire glare tables.
- **Tone and combine:** accumulated flash intensity is multiplied by `Brightness` then `pow(I, 1 / Flash Gamma)` (higher gamma softens/brightens midtones, lower hardens/darkens). **Combine = Add** adds flashes to the base; **Screen** uses `base + flash * (1 - base)`.
- **Opacity:** Normal blends straight base RGB, adds/screens the white flash, premultiplies by `a = clamp(base_alpha + Affect Alpha * flash, 0, 1)` and clamps RGB to alpha. All Opaque ignores input alpha and outputs alpha 1. As Premult blends stored premultiplied base RGB, adds the flash and clamps RGB to the updated alpha.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| progress | float | 0 | 0..1 | Progress (Dissolve Percent) - Transition ratio 0..1. Dissolve Off to Bg: 0 = source, 1 = to. Ignored when Auto Trans is on. |
| transition_dir | enum | "Dissolve Off to Bg" | Dissolve Off to Bg, Dissolve On from Bg | Transition Dir - Dissolve Off to Bg transitions from source to to; Dissolve On from Bg reverses from to to source. |
| auto_trans | bool | false | bool | Auto Trans - Off: drive the transition with Progress. On: compute progress automatically from frame/(duration_frames-1). |
| dissolve_speed | float | 3 | 1..10 | Dissolve Speed - Speed of the clip dissolve. 1 spreads it across the whole effect; higher values finish the clip mix sooner while flashbulb activity still ramps up and down across the full transition. |
| flash_style | enum | "Classic" | Classic, Star 4, Star 6, Star 8, Halo Ring, Soft Orb, Cross, Sparkle, Diamond, Twin Cross, Burst Dots, Comet | Flash Style - Clean-room flash shape preset: Classic, Star 4/6/8 ray bursts, Halo Ring, Soft Orb, Cross, Sparkle, Diamond, Twin Cross, Burst Dots or Comet. |
| max_flashes | int | 20 | 0..32 | Max Flashes - Maximum number of flash cells per frame near the midpoint (0..32; actual grid is cols x rows <= this value, 3x3 neighbouring cells are evaluated per pixel). |
| flash_randomness | float | 0.2 | 0..1 | Flash Randomness - 0 makes every active cell fire on every frame; higher values vary the per-frame number of firing flashes up to Max Flashes. |
| flash_size | float | 0.4 | 0..3 | Flash Size - Average flash radius as a fraction of the min frame dimension scaled by 0.11 (default 0.4 gives ~4.4% radius), capped at 95% of a grid cell so flashes stay bounded to 3x3 cells. |
| flash_rel_height | float | 1 | 0.05..8 | Flash Rel Height - Squashes or stretches flashes vertically relative to Flash Size (clamped to the grid cell height). |
| brightness | float | 3 | 0..20 | Brightness - Overall brightness multiplier applied to the accumulated flashes before gamma. |
| vary_brightness | float | 0.2 | 0..1 | Vary Brightness - Varies each bulb's brightness randomly: 0 = equal cells, 1 = 0..2x brightness. |
| flash_gamma | float | 1 | 0.1..4 | Flash Gamma - Gamma applied to accumulated flash intensity: values above 1 brighten/soften midtones and edges, values below 1 darken/harden them. |
| hold_frames | int | 1 | 0..2 | Hold Frames - Temporal trail length in previous frames (0..2): each previous frame's flashes are re-evaluated with the decay factor. Bounded for deterministic single-pass use. |
| flash_decay_rate | float | 0.1 | 0..1 | Flash Decay Rate - Per-frame retention of the previous frame's flash pattern (pow(decay, age)); higher keeps previous flashes brighter for longer. |
| combine | enum | "Add" | Add, Screen | Combine - Add adds flashes to the dissolved image; Screen blends them with 1-(1-base)(1-flash) to reduce clipping. |
| seed | float | 0.1 | 0..1000 | Seed - Seed for flash positions, firing gates and brightness variation. Same seed/frame is repeatable; different seeds give different patterns. |
| affect_alpha | float | 1 | 0..4 | Affect Alpha - Scales how much opacity the brightest flash channel adds to output alpha. |
| opacity | enum | "Normal" | All Opaque, Normal, As Premult | Opacity - All Opaque ignores input alpha and outputs alpha 1; Normal processes straight RGBA and outputs premultiplied RGBA; As Premult processes stored premultiplied RGBA. |
| flip_vertically | bool | false | bool | Flip Vertically - Flips flash centres vertically inside the frame. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Second/background clip (--effect-input to=<image>) that ends the transition. |

## Presets

| Preset | Description |
| --- | --- |
| start | 0%: exact source output. |
| quarter_paparazzi | 25% with 20 Classic flashes and default settings. |
| half_defaults | 50% midpoint with documented default flashbulbs. |
| half_screen_star8 | 50% soft Screen combine with 24 Star 8 flashes and lower brightness. |
| half_stadium | 50% dense stadium strobe: 32 Star 4 twinkles, high randomness, short hold. |
| half_red_carpet | 50% a few large Soft Orb flashes with slower decay and Add combine. |
| three_quarter_ring | 75% Halo Ring flashes with varied brightness and Screen combine. |
| reverse_half | 50% with reversed transition direction. |
| full | 100%: exact to output. |

## Caps, approximations and limits

- Single pass, no buffers/state. Worst-case loops are bounded: at most 3 hold ages x 3x3 grid cells = 27 cell evaluations per pixel (default Hold Frames 1 = 18); shape math is skipped for cells whose flash is not firing or whose centre is beyond normalized radius sqrt(1.75). At most 2 `hash2` calls per cell-age plus 1 `hash1` per age. Exact 0/1 early-outs perform no flash work and only read source/to.
- Flash layout is a clean-room jittered grid, not Sapphire's exact random scatter: count is floor-based (up to N cells, e.g. 20 flashes at 16:9 uses a 5x4 grid), large Flash Size or Flash Rel Height is capped to cell dimensions to keep the 3x3 search exact, and no spatial flare/glare table is loaded.
- Hold trail is recomputed analytically from previous frame hashes; it is deterministic for a given `frame` value and does not use persistent state. `Hold Frames` is bounded to 0..2 (documented Sapphire allows larger integer values).
- Clean-room choices: grid sizing, flash radius scale 0.11, radius cap 0.95 cell, per-frame activity formula, 12 named styles in place of the numeric Flash Style table, gamma applied to accumulated white intensity, and Screen/Add formulas.
- Not implemented: shared Sapphire framework controls (Load/Save Preset, Mocha mask/tracking, motion blur, OCIO), on-screen Show Flash Size widget, and arbitrary custom glare styles.

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
