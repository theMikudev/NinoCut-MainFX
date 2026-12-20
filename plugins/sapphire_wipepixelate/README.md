# WipePixelate

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_wipepixelate` (clean-room remake of Boris FX Sapphire 2027 **WipePixelate**, `S_WipePixelate`, category Wipe Transitions). Output is `rgba8`, same dimensions, premultiplied RGBA. Source is the foreground/first clip; required input **`to`** is the background/second clip (`--effect-input to=shot2.png`).

Animate `progress` from 0 to 1 to switch a grid of pixel blocks from source to `to` in a semi-random order sweeping along `angle`.

## Wipe math and pixel blocks

- **Progress** runs **0..1** (Sapphire's documented *Wipe Percent* range). **Wipe Off to Bg** (default) maps progress to the transition ratio; **Wipe On from Bg** reverses it. **Auto Trans** uses `frame/(duration_frames-1)` instead of manual Progress. The effective ratio is `pe`. Exact early-outs: `pe <= 1e-6` returns the raw source (no pixelation), `pe >= 1-1e-6` returns raw `to` (no pixelation).
- **Block grid**: block height `ch = max(width/Pixel Frequency, 1)`, block width `cw = max((width/Pixel Frequency)*Pixel Rel Width, 1)` (cells are square at Pixel Rel Width 1; widths > 1 give wide pixels, < 1 give tall pixels). Block indices `col = floor(x/cw)`, `row = floor(y/ch)`; the block center `(bx, by) = clamp((col+0.5)*cw, 0, width-1), clamp((row+0.5)*ch, 0, height-1)`.
- **Wipe front**: `t = clamp((bx*dirx + by*diry - pmin)/span, 0, 1)` with `(dirx,diry) = (cos Angle, sin Angle)` and `pmin/pmax` the projection extremes over the frame corners — the same normalized projection as the native Linear Wipe.
- **Block ordering**: fine hash `hf = hash3(col+0.5, row+0.5, seed*97.31+3.7)`. Clustered hash `hc` is evaluated on coarse cells `floor((col+0.5)/K)`, `floor((row+0.5)/K)` with `K = 1 + 1.5*Chunky`. Ordering value `q = mix(hf, 0.75*hc + 0.25*hf, clamp(0.22*Chunky, 0, 0.85))` — with Chunky 0 pure per-block random, with large Chunky mostly clustered with a little per-block scatter.
- **Edge Width scatter**: block switch time `order = t + (q - 0.5) * 0.5 * Edge Width`. The block shows `to` when `order <= pe`. At default Edge Width 1 blocks switch within +/-0.25 of the wipe front in normalized span; at the minimum 0.0138 the wipe is nearly crisp linear; larger values scatter blocks across a wider band.
- **Colour**: each block takes the nearest (filter 0, clamp) sample of the chosen clip at its center: `to` via `input_*(to, bx, by)` or source via `sample_*(bx-x, by-y)`, including alpha. No blending inside a block.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| progress | float | 0 | 0..1 (normalized) | Wipe ratio 0..1 (Sapphire's documented Wipe Percent range is 0..1). Wipe Off to Bg: 0 shows source, 1 shows to. Ignored when Auto Trans is on. |
| transition_dir | enum | Wipe Off to Bg | Wipe Off to Bg, Wipe On from Bg | Wipe Off to Bg: transition from foreground/source to background/to. Wipe On from Bg: reverse direction. |
| auto_trans | bool | false | bool | Off: drive the wipe with Progress. On: compute progress from frame/(duration_frames-1) across the rendered sequence (Sapphire YES-NO popup documented default No). |
| edge_width | float | 1 | 0.0138..4 (x span) | Width of the transition area: blocks switch within +/- 0.25*Edge Width of the linear wipe front in normalized projection units (docs default 1, range 0.0138 or greater; NinoCut cap 4). Small values approach a crisp linear wipe. |
| angle | float | 0 | -360..360 (degrees) | Angle of the wipe direction in degrees: 0 wipes left to right, 90 or -90 vertical, 180 right to left (docs default 0, range any; NinoCut -360..360). |
| pixel_frequency | float | 20 | 0.1..100 (cells/frame-width) | Increase for smaller and more pixels, decrease for fewer and larger pixels. Block height is width/Pixel Frequency; cell size is clamped to at least 1 pixel (docs default 20, range 0.1 or greater; NinoCut cap 100). |
| pixel_rel_width | float | 1 | 0.01..100 (x) | Relative horizontal size of the pixels; increase for wide pixels, decrease for tall ones (docs default 1, range 0.01 or greater; NinoCut cap 100). Block width is (width/Pixel Frequency)*Pixel Rel Width. |
| chunky | float | 0 | 0..10 (x) | Increase to cause the pixels to be added with a more clustered ordering: cluster size 1+1.5*Chunky blocks and cluster weight up to 0.85 (docs default 0, range 0 or greater; NinoCut cap 10). |
| seed | float | 0.23 | 0..1000 (seed) | Random seed for block ordering; same seed gives repeatable results (docs default 0.23, range 0 or greater; NinoCut cap 1000). |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Second/background clip revealed by the wipe (`--effect-input to=<image>`). |

## Presets

| Preset | Description |
| --- | --- |
| start | 0%: raw source (pixelation inactive). |
| quarter | 25% pixel-block wipe along 0 degrees. |
| half | 50% classic pixel-block wipe with default 20 cells per frame width. |
| crisp | 50% near-linear wipe with a very narrow scatter band (Edge Width 0.05). |
| chunky | 50% blocks switched in large clusters (Chunky 4). |
| wide_pixels | 50% fewer, horizontally stretched blocks (Frequency 12, Rel Width 2.5). |
| fine_tall | 50% fine tall blocks (Frequency 40, Rel Width 0.5, Seed 1.9). |
| vertical | 50% vertical top-to-bottom pixel wipe (Angle 90). |
| reverse | Reverse direction at 30% progress (effective 70%) with clustered ordering. |
| full | 100%: raw to (pixelation inactive). |

## Documented approximations and limits

- Sapphire documents controls and defaults but not the internal random ordering or block sampling. NinoCut uses deterministic `hash3` ordering on a frame-width grid, a linear corner-projection wipe front, and flat-colour blocks filled with the nearest sample of the chosen clip at the block center; the exact sequence, block layout and edge semantics of the commercial plug-in may differ.
- Edge Width is modelled as a normalized scatter band: blocks switch within +/-0.25*Edge Width (in wipe-span units) of the front, capped at Edge Width 4. Documented minimum 0.0138 is kept.
- Chunky clusters block ordering with cluster size 1+1.5*Chunky grid cells and levels up to 0.85 cluster weight; it does not change the block size.
- Ranges documented only as "0 or greater" or "any" are capped for NinoCut: angle -360..360, pixel_frequency 0.1..100, pixel_rel_width 0.01..100, chunky 0..10, seed 0..1000, edge_width 0.0138..4. Block width and height are clamped to at least 1 pixel.
- WipePixelate documents no Border/Glow/Opacity controls, so none are exposed. The AE-only on-screen toggle Show Wipe (default on) and the shared Sapphire Load/Save Preset, Mocha, motion blur and OCIO framework controls are host features and are not exposed.
- Single direct shader pass, no sampling loops. Bounded work per pixel during the transition: 2 hash3 calls, 4 nearest samples of the chosen clip (RGBA) or 4 paired to reads; exact 0/1 early-outs skip all block work and return raw pixels.

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
