# WipeDiffuse

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_wipediffuse` (clean-room remake of Boris FX Sapphire 2027 **WipeDiffuse**, `S_WipeDiffuse`, category Wipe Transitions). Output is `rgba8`, same dimensions, premultiplied RGBA. Source is the foreground/first clip; required input **`to`** is the background/second clip (`--effect-input to=shot2.png`).

Animate `progress` from 0 to 1 to wipe from source to `to` with a pixel-diffusion process inside the transition area. Because the block size is relative to frame width, the pixelated look depends on image resolution.

## Wipe math and diffusion model

- **Progress** runs **0..1** (Sapphire's documented *Wipe Percent* range). **Wipe Off to Bg** (default) maps progress to the transition ratio; **Wipe On from Bg** reverses it. **Auto Trans** uses `frame/(duration_frames-1)` instead of manual Progress. The effective ratio is `pe`. Exact early-outs: `pe <= 1e-6` returns raw source, `pe >= 1-1e-6` returns raw `to` (nearest samples at `(x, y)`, unaffected by Crop/Wrap).
- **Wipe direction**: projection `p = x*cos(Angle) + y*sin(Angle)` with Angle in degrees from the right (0 sweeps left to right, 90 top to bottom). `pmin`/`pmax` are the minimum/maximum projections of the frame corners and `span = pmax - pmin`.
- **Diffusion blocks**: square pixel cells of side `cell = max(1, Diffuse Amount * width / 80)` (Diffuse Amount 0.4 at 1920 px wide gives ~9.6 px cells). Block indices `col = floor(x/cell)`, `row = floor(y/cell)`; block center in pixel-center coordinates `bx = (col+0.5)*cell - 0.5`, `by = (row+0.5)*cell - 0.5` (clamped to the frame). With Diffuse Amount = 0, `cell = 1` and every block is a single pixel.
- **Per-block switch order**: `tc = clamp((bx*dx + by*dy - pmin)/span, 0, 1)` is the linear front position of the block; a deterministic hash `hq = hash3(col+0.5, row+0.5, 13.7)` gives `ord = clamp(tc + (hq - 0.5) * Edge Width, 0, 1)`. A block shows **`to`** when `ord <= pe` and **source** otherwise. Edge Width therefore sets how widely block switch times scatter around the linear front (default 1.4; 0.0138 gives an almost crisp linear wipe, 4 a very noisy dissolve-like sweep).
- **Transition area and pixel diffusion**: blocks with `|ord - pe| <= 0.5*Edge Width` form the transition area. Inside it, each block is nearest-sampled as one diffused block: the sample point is the block center plus a per-block jitter `(hash - 0.5) * jit` on each axis with `jit = clamp(Diffuse Amount, 0, 1) * (cell - 1) * 0.75` pixels (hashes use seeds 71.3 and 129.1). Outside the transition area each pixel samples itself at `(x, y)`. All sampling is nearest (`filter = 0`); no bilinear or multi-tap filtering is used.
- **Crop**: `crop_left/right` remove that fraction of frame width from the left/right, `crop_top/bottom` remove that fraction of frame height from top/bottom (rounded to pixels, each capped at 0.45 so a region always remains). Samples at coordinates inside the remaining rectangle are unchanged; samples outside it (including jittered diffusion samples that cross the crop edge) are remapped by the Wrap mode for that axis.
- **Wrap X / Wrap Y** (default Reflect for both, matching Sapphire's documented [Reflect Reflect] popup): **No** leaves samples outside the cropped region transparent black; **Tile** repeats the cropped region periodically; **Reflect** mirrors it at the borders. With zero crops and samples inside the frame these are identities.
- **Output**: premultiplied RGBA copied straight from the chosen nearest sample (or transparent black for Wrap No borders). WipeDiffuse has no border, glow, noise or opacity parameters in Sapphire's documented control set, so none are added.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| progress | float | 0 | 0..1 (normalized) | Wipe ratio 0..1 (Sapphire's documented Wipe Percent range is 0..1). Wipe Off to Bg: 0 shows source, 1 shows to. Ignored when Auto Trans is on. |
| transition_dir | enum | Wipe Off to Bg | "Wipe Off to Bg" (default), "Wipe On from Bg" | Wipe Off to Bg: transition from foreground/source to background/to. Wipe On from Bg: reverse direction. |
| auto_trans | bool | false | bool | Off: drive the wipe with Progress. On: compute progress from frame/(duration_frames-1) across the rendered sequence (Sapphire YES-NO popup documented default No). |
| edge_width | float | 1.4 | 0.0138..4 (x span) | Width of the transition area: each diffusion block switches when its per-block order (linear front position plus jitter spread across +/-0.5*Edge Width, clamped 0..1) is reached, and blocks within +/-0.5*Edge Width of the wipe front are pixel-diffused (docs default 1.4, range 0.0138 or greater; NinoCut cap 4). Small values approach a narrow pixelated front. |
| angle | float | 0 | -360..360 (degrees) | Angle of the wipe direction in degrees from the right: 0 sweeps left to right, 90 top to bottom (docs default 0, range any; NinoCut -360..360). |
| diffuse_amount | float | 0.4 | 0..4 (x) | Magnitude of the pixel diffusion: sets the diffusion block size (cell = max(1, Diffuse Amount*width/80) pixels) and the in-block sample jitter (docs default 0.4, range 0 or greater; NinoCut cap 4). 0 collapses blocks to single pixels (no pixelation). |
| wrap_x | enum | Reflect | "No", "Tile", "Reflect" (default) | Horizontal method for accessing outside the cropped source region (docs Wrap X & Y popup default [Reflect Reflect]). No: transparent black beyond the borders; Tile: repeats a copy; Reflect: repeats a mirrored copy. |
| wrap_y | enum | Reflect | "No", "Tile", "Reflect" (default) | Vertical method for accessing outside the cropped source region (docs Wrap X & Y popup default [Reflect Reflect]). No: transparent black beyond the borders; Tile: repeats a copy; Reflect: repeats a mirrored copy. |
| crop_top | float | 0 | 0..0.45 (frame fraction) | Removes this fraction of the frame height from the top of the processed input region (docs Crop Input Parameters, default 0, range 0 or greater; NinoCut unit: fraction of frame height, cap 0.45). Exposed borders follow Wrap X/Y. |
| crop_bottom | float | 0 | 0..0.45 (frame fraction) | Removes this fraction of the frame height from the bottom of the processed input region (docs default 0, range 0 or greater; NinoCut unit: fraction of frame height, cap 0.45). Exposed borders follow Wrap X/Y. |
| crop_left | float | 0 | 0..0.45 (frame fraction) | Removes this fraction of the frame width from the left of the processed input region (docs default 0, range 0 or greater; NinoCut unit: fraction of frame width, cap 0.45). Exposed borders follow Wrap X/Y. |
| crop_right | float | 0 | 0..0.45 (frame fraction) | Removes this fraction of the frame width from the right of the processed input region (docs default 0, range 0 or greater; NinoCut unit: fraction of frame width, cap 0.45). Exposed borders follow Wrap X/Y. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Second/background clip (`--effect-input to=<image>`), diffused together with the source inside the transition area. A missing background would render as transparent black in Sapphire; NinoCut declares the input required so it is always supplied. |

## Presets

| Preset | Description |
| --- | --- |
| start | 0%: source only. |
| soft_front_quarter | 25% with a narrow noisy pixel-diffusion front (Edge Width 0.3). |
| diffuse_half | 50% at default Edge Width 1.4 and Diffuse Amount 0.4. |
| diagonal_half | 50% diagonal wipe at 45 degrees with medium blocks. |
| heavy_diffuse | 55% with large diffusion blocks (Diffuse Amount 1.5) and a tight front. |
| fine_diffuse | 40% with fine blocks (Diffuse Amount 0.12). |
| crisp_quarter | 35% at -20 degrees with tiny blocks and a narrow front. |
| crop_tile | 50% with 15% left/right and 10% top crops filled by tiled copies of the cropped region. |
| crop_reflect_no | 50% with crops all around: horizontal Reflect, vertical No (transparent borders). |
| reverse | Reverse direction at 25% progress (effective 75%). |
| three_quarter | 75% with a medium diffusion front. |
| full | 100%: to only. |

## Documented approximations and fuel

- Sapphire documents controls/defaults but not the internal diffusion algorithm or units. NinoCut uses a deterministic per-block hash ordering plus a nearest-sampled jittered block point for the pixel diffusion; Edge Width 1.4 (documented default) scatters block order across a wide band and diffuses most of the frame mid-transition, while small Edge Width values produce a narrow pixelated front. `Diffuse Amount` is interpreted as block size `amount*width/80` pixels with cap 4 (docs: 0 or greater); `Edge Width` keeps the documented 0.0138 lower bound with cap 4; the crop controls use frame fractions capped at 0.45 (docs: 0 or greater, units unspecified) and Wrap No means transparent black beyond the cropped region. Blocks are square and axis-aligned in frame space (not rotated with Angle).
- The AE/Premiere-only on-screen widget toggle "Show Wipe" (default on) is host UI and not exposed. Shared Sapphire Load/Save Preset, Mocha, motion blur and OCIO framework controls are also not exposed.
- Single direct shader pass, no loops; exactly 4 nearest input samples per pixel (one RGBA sample from either source or `to`) plus three hash3 calls. No spatial blur taps. Low fuel cost; safe under SDK 1.8.0 fuel limits.

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
