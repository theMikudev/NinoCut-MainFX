# WipeBubble

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_wipebubble` (clean-room remake of Boris FX Sapphire 2027 **WipeBubble**, `S_WipeBubble`, category Wipe Transitions). Output is `rgba8`, same dimensions, premultiplied RGBA. Source is the foreground/first clip; required input **`to`** is the background/second clip (`--effect-input to=shot2.png`).

Animate `progress` from 0 to 1 to push a wide refractive transition band across the frame until the bubbled `to` clip fills it.

## Wipe math and bubble warp

- **Progress** runs **0..1** (Sapphire's documented *Wipe Percent* range). **Wipe Off to Bg** (default) maps progress to the transition ratio; **Wipe On from Bg** reverses it. **Auto Trans** uses `frame/(duration_frames-1)` instead of manual Progress. The effective ratio is `pe`.
- **Direction**: `dir = (cos(Angle), sin(Angle))` on the image grid (y down): 0 = left-to-right, 90 = top-to-bottom, 180 = right-to-left. Pixel projection `proj = x*dx + y*dy` normalized across the frame corners gives `pmin..pmax`; span in frame-widths `span = (pmax - pmin)/width`.
- **Transition band**: `E = Edge Width` in frame-width fractions (default 1.4). Band center `c = mix(-E/2, span + E/2, pe)` travels from just before the frame to just past the frame, so the full band enters and exits cleanly. Signed distance from the band center along the wipe direction: `s = (proj - pmin)/width - c`. Behind the band (`s < 0`) shows `to`, ahead (`s > 0`) shows source, with crossfade `m_to = 1 - smoothstep(-E/2, E/2, s)`.
- **Bubble distortion** (inside the band only): two decorrelated fractal value-noise fields are built from `noise2` at `nx0 = (x/width)*frequency*frequency_rel_x`, `ny0 = (y/width)*frequency` with `octaves` layers (amplitude halving, frequency doubling) and noise offsets/seeds derived from `seed`. Their normalized values in `[0,1]` give a displacement vector `(2*n1 - 1, 2*n2 - 1) * Bubble Amount * 0.12 * width * sin(pi*b)`, where `b = clamp(0.5 + s/E, 0, 1)` is the band coordinate. The sine bump is 0 at both band edges, so warped and untouched regions join seamlessly. Peak displacement at Bubble Amount 0.5 is about 6% of frame width.
- **Sampling and wrap/crop**: both source and `to` are sampled at `(x + offx, y + offy)` with bilinear filtering (`filter 1`). Crop Top/Bottom/Left/Right remove that fraction (0..0.49) of height/width from each border, leaving an active pixel rectangle `[x0, x1] x [y0, y1]`. Sample coordinates are folded into that rectangle according to Wrap X / Wrap Y: **No** keeps coordinates unchanged and pixels outside the crop rectangle become transparent (premultiplied 0); **Tile** repeats with period `size`; **Reflect** mirrors with period `2*size`. Defaults [Reflect Reflect] match Sapphire's documented default.
- **Opacity**: All Opaque unpremultiplies both warped samples, ignores alpha and outputs alpha 1; Normal and As Premult mix the warped premultiplied RGBA (alpha mixed between source and `to`).

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| progress | float | 0 | 0..1 | Wipe ratio 0..1 (Sapphire's documented Wipe Percent range is 0..1). Off to Bg: 0 shows source, 1 shows to. Ignored when Auto Trans is on. |
| transition_dir | enum | "Wipe Off to Bg" | Wipe Off to Bg, Wipe On from Bg | Wipe Off to Bg: transition from foreground/source to background/to. Wipe On from Bg: reverse direction. |
| auto_trans | bool | false | bool | Off: drive the wipe with Progress. On: compute progress from frame/(duration_frames-1) across the rendered sequence (Sapphire YES-NO popup documented default No). |
| edge_width | float | 1.4 | 0.0138..4 (frame-width fraction) | Width of the transition area (bubbled crossfade band) (docs default 1.4, range 0.0138 or greater; NinoCut cap 4 frame widths). |
| angle | float | 0 | -360..360 (degrees) | Angle of the wipe direction in degrees from the right: 0 = left-to-right, 90 = top-to-bottom, 180 = right-to-left (docs default 0, range any; NinoCut -360..360). |
| bubble_amount | float | 0.5 | 0..5 (x) | Magnitude of the bubble distortion inside the transition band. Clean-room scale: peak displacement = Bubble Amount * 0.12 * frame width (docs default 0.5, range 0 or greater; NinoCut cap 5). |
| frequency | float | 8 | 0.1..50 (cycles/frame-width) | Frequency of the bubble pattern; increase to zoom out (smaller bubbles), decrease to zoom in (docs default 8, range 0.1 or greater; NinoCut cap 50). |
| frequency_rel_x | float | 1 | 0.01..100 (x) | Relative horizontal frequency of the bubble pattern; increase for taller bubbles, decrease for wider bubbles (docs default 1, range 0.01 or greater; NinoCut cap 100). |
| octaves | int | 8 | 1..10 (layers) | Number of summed noise layers for the bubble pattern; each octave doubles frequency and halves amplitude (docs int default 8, range 1..10). Implemented with explicit noise2 octave loop. |
| seed | float | 0.23 | 0..1000 (seed) | Random seed for the bubble noise; same seed gives repeatable results (docs default 0.23, range 0 or greater; NinoCut cap 1000). |
| wrap_x | enum | "Reflect" | No, Tile, Reflect | Horizontal access outside the (cropped) source borders: No = transparent/black beyond borders, Tile = repeat, Reflect = repeat mirrored copy. Sapphire documents Wrap as an X & Y popup default [Reflect Reflect]; split into Wrap X/Wrap Y here. |
| wrap_y | enum | "Reflect" | No, Tile, Reflect | Vertical access outside the (cropped) source borders: No = transparent/black, Tile = repeat, Reflect = mirrored repeat (docs default Reflect). |
| crop_top | float | 0 | 0..0.49 (height fraction) | Removes this fraction from the top of both inputs before warping; Wrap then fills or leaves transparent the exposed border (docs default 0, range 0 or greater; NinoCut cap 0.49). |
| crop_bottom | float | 0 | 0..0.49 (height fraction) | Removes this fraction from the bottom of both inputs (docs default 0, range 0 or greater; NinoCut cap 0.49). |
| crop_left | float | 0 | 0..0.49 (width fraction) | Removes this fraction from the left of both inputs (docs default 0, range 0 or greater; NinoCut cap 0.49). |
| crop_right | float | 0 | 0..0.49 (width fraction) | Removes this fraction from the right of both inputs (docs default 0, range 0 or greater; NinoCut cap 0.49). |
| opacity | enum | "Normal" | All Opaque, Normal, As Premult | All Opaque ignores input alpha and outputs alpha 1 (straight RGB wipe); Normal outputs premultiplied RGBA mix; As Premult processes stored premultiplied RGBA with the same premultiplied mix (RGB kept <= alpha). |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Second/background clip revealed by the wipe. |

## Presets

| Preset | Description |
| --- | --- |
| start | 0%: source only (Wipe Off to Bg). |
| quarter | 25% default bubble wipe. |
| half | 50% default bubble wipe. |
| gentle | 50% narrow transition band with slight bubbling. |
| strong_bubbles | 50% strong large bubbles (fewer octaves, lower frequency). |
| diagonal | 50% diagonal bubble wipe at 45 degrees. |
| cropped_reflect | 50% cropped 10% on top/left/right with mirrored wrap. |
| vertical | 50% top-to-bottom bubble wipe with wider band. |
| reverse | Reverse direction at 25% progress (effective 75%). |
| full | 100%: to only. |

## Documented approximations and limits

- Sapphire documents controls/defaults but not the internal bubble-warp algorithm. NinoCut uses the explicit two-field fractal noise displacement windowed by a sine bump inside the angular transition band and bilinear resampling of both clips; exact bubble shapes and displacement strength differ from Sapphire.
- Edge Width is interpreted in frame-width fractions with the band centered on the moving wipe front (range 0.0138..4). Sapphire does not document whether Edge Width is measured in frame widths, pixels or normalized units.
- Crop parameters are interpreted as fractions of frame width/height (0..0.49); Sapphire documents "0 or greater" and does not state the unit. Cropping applies identically to source and `to`; active coordinates are folded into the cropped rectangle before bilinear sampling.
- Sapphire's single "Wrap" X & Y popup is split into `wrap_x` and `wrap_y` enums (No, Tile, Reflect; defaults Reflect). The AE-only "Show Wipe" toggle and shared Sapphire Load/Save Preset, Mocha, motion blur and OCIO framework controls are not exposed.
- Ranges capped for NinoCut: edge_width 0.0138..4, angle -360..360, bubble_amount 0..5, frequency 0.1..50, frequency_rel_x 0.01..100, seed 0..1000, crops 0..0.49. Octaves keeps the documented 1..10 (explicit noise2 loop, not the 8-octave fbm2 cap).
- Single direct shader pass: 2 noise2 calls per octave (1..10), then 8 bilinear input samples (4 channels x source and to); exact 0/1 effective progress early-outs bypass warping and return raw source/to.

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
