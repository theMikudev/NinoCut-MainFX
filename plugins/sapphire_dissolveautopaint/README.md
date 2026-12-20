# DissolveAutoPaint

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_dissolveautopaint` (clean-room remake of Boris FX Sapphire 2027 **DissolveAutoPaint**, `S_DissolveAutoPaint`, category Dissolve Transitions). Output is `rgba8`, same dimensions, premultiplied RGBA. Source is the foreground/first clip; the required input **`to`** is the background/second clip (`--effect-input to=shot2.png`).

## Behavior

- **Progress** runs **0..1** (Sapphire's documented *Dissolve Percent* range). **Dissolve Off to Bg** (default) maps 0 to the source clip and 1 to the `to` clip; **Dissolve On from Bg** reverses the mapping. **Dissolve Speed** scales how fast progress advances: effective `p = clamp(progress * dissolve_speed)` (so with the default speed 3, progress 1/3 already reaches full `to`). **Auto Trans** uses `frame/(duration_frames-1)` instead of the manual Progress parameter.
- Early-outs: `p <= 1e-6` returns the source unchanged; `p >= 1-1e-6` returns `to` unchanged. This also keeps the exact endpoints fuel-free.
- Between the endpoints the frame is sampled through a brush-cell lattice: cell size `B = mix(Max Brush Size, Min Brush Size, 4*p*(1-p)) * min(width, height)` pixels (largest at the ends, smallest/most detailed at the midpoint). Each cell hashes a stroke offset along/across the stroke direction; **Seed** fixes the pattern and **Jitter Frames** re-randomizes every N frames (0 = static, 1 = every frame, 2 = every second frame).
- **Style**: **Van Gogh** aligns strokes with edges (gradient tangent), **Hairy Paint** places strokes perpendicular to edges (gradient direction), **Pointalize** ignores edges and uses radial cellular offsets. **Stroke Align** blends the local direction toward the cell's shared random direction; negative **Stroke Length** flips stroke direction.
- **Smooth Colors** pulls brush-tap colors toward the centre pixel color; **Sharpen** / **Sharpen Width** apply an unsharp contrast against the raw centre dissolve. At the midpoint (`mid = 1-|2p-1|`) the painted colors are quantized toward `mix(6, 2, mid)` levels with strength `0.75*mid`, approximating the 'only a few colors remain' stage.
- **Paint Fade** fades the painted look in over the starting clip and out over the arriving clip: `paint = smoothstep(0, paint_fade, min(p, 1-p))`; the result mixes the plain centre dissolve with the painted result by `paint`. Output alpha follows the centre dissolve and RGB is clamped to alpha.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| progress | float | 0 | 0..1 | Progress (Dissolve Percent) - Transition ratio 0..1 (Sapphire's documented Dissolve Percent range). Dissolve Off to Bg: 0 = source, 1 = to. Ignored when Auto Trans is on. |
| transition_dir | enum | Dissolve Off to Bg | Dissolve Off to Bg, Dissolve On from Bg | Transition Dir - Dissolve Off to Bg: transition from source (foreground) to to (background). Dissolve On from Bg: reverse direction, from to to source. |
| auto_trans | bool | false | bool | Auto Trans - Off: drive the transition with Progress. On: compute progress automatically from frame/(duration_frames-1) across the rendered sequence. |
| dissolve_speed | float | 3 | 1..10 | Dissolve Speed - Scales how quickly Progress advances: effective progress = clamp(progress * dissolve_speed). Sapphire docs: default 3, range 1 or greater; NinoCut caps at 10. |
| paint_fade | float | 0.25 | 0..1 | Paint Fade - How much time at the ends of the transition fades the painted look in over the starting clip and out over the incoming clip. |
| style | enum | Van Gogh | Van Gogh, Hairy Paint, Pointalize | Style - Van Gogh: strokes align with edges (image gradient tangent). Hairy Paint: strokes perpendicular to edges (gradient direction). Pointalize: cellular point-like offsets with no edge direction. |
| min_brush_size | float | 0.04 | 0.0025..1 | Min Brush Size - Brush size in the middle of the transition. |
| max_brush_size | float | 0.4 | 0.0025..1 | Max Brush Size - Brush size at the beginning and end of the transition. |
| stroke_length | float | 2 | -8..8 | Stroke Length - Length of brush strokes along the stroke direction. Negative values flip the stroke direction (switching Van Gogh / Hairy Paint lean); Sapphire documents the range as any, NinoCut clamps to -8..8. |
| stroke_align | float | 0.2 | 0..1 | Stroke Align - Blends stroke direction toward the cell's shared random direction so nearby strokes are more parallel. |
| smooth_colors | float | 0 | 0..4 | Smooth Colors - Pulls brush-tap colors toward the centre pixel color for more consistent nearby strokes (clean-room approximation without extra blur taps). |
| seed | float | 0 | 0..1000 | Seed - Initializes the deterministic stroke placement and direction generator. |
| jitter_frames | int | 0 | 0..30 | Jitter Frames - 0: stroke locations stay fixed on every frame. 1: re-randomized every frame. 2: every second frame, and so on. |
| sharpen | float | 1 | 0..4 | Sharpen - Post-process unsharp contrast against the raw centre mix. |
| sharpen_width | float | 0.2 | 0..2 | Sharpen Width - Damps the sharpening strength; higher values reduce the sharpen effect. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Second/background clip (--effect-input to=<image>) revealed as Progress advances. |

## Presets

| Preset | Description |
| --- | --- |
| start | 0%: source only. |
| fade_in | 10%: painted look fading in over the source. |
| quarter_paint | 25% painted Van Gogh dissolve. |
| midpoint_few_colors | 50%: smallest brushes and palette reduced to a few colors. |
| three_quarter_hairy | 75% Hairy Paint dissolve with longer strokes. |
| midpoint_pointalize | 50% Pointalize cellular dissolve. |
| snappy_mid | 50% midpoint reached at progress 0.25 using Dissolve Speed 2. |
| reverse_quarter | Reverse direction at 25% (75% to). |
| full | 100%: to only. |

## Caps, approximations and limits

- Single pass, no loops, no multipass buffers. At most 16 nearest (`filter=0`) channel lookups per pixel inside the transition: 4 centre `to` reads, 4 source green gradient probes (skipped for Pointalize), and 8 displaced brush-tap reads (source + `to`). Written for NinoCut 1.8.0 per-pixel fuel safety; exact endpoints do zero work.
- Van Gogh / Hairy Paint strokes are single displaced nearest samples per brush cell, not a true line-integral brush filter; large brush sizes can show cell boundaries. The edge field is estimated from the source green channel at +/-B/2 px nearest probes only.
- Clean-room choices not published by Boris FX: brush-size interpolation, 5% min-dimension radius scale, green-channel gradient, palette quantization levels, smooth-colors pull, sharpen formula. Palette quantization and sharpen apply to premultiplied RGB; alpha is not quantized.
- Bounds/approximations: Stroke Length clamped to -8..8 (docs: any), Dissolve Speed capped at 10 (docs: 1 or greater), Stroke Align clamped to 0..1, Smooth Colors 0..4, Sharpen 0..4, Sharpen Width 0..2, brush sizes 0.0025..1, Seed 0..1000, Jitter Frames 0..30.
- Shared Sapphire framework controls (Load/Save Preset, Mocha mask/tracking, motion blur, OCIO, on-screen widgets) are not implemented. Deterministic f32 arithmetic.

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
