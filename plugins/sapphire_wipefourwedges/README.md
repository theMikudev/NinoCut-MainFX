# WipeFourWedges

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_wipefourwedges` (clean-room remake of Boris FX Sapphire 2027 **WipeFourWedges**, `S_WipeFourWedges`, category Wipe Transitions). Output is `rgba8`, same dimensions, premultiplied RGBA. Source is the foreground/first clip; required input **`to`** is the background/second clip (`--effect-input to=shot2.png`).

Animate `progress` from 0 to 1 so four wedges around the frame center shrink inwards (Wedge In) or grow outwards (Wedge Out) to complete the transition.

## Wipe math and wedge geometry

- **Progress** runs **0..1** (Sapphire's documented *Wipe Percent* range). **Wipe Off to Bg** (default) maps progress to the transition ratio; **Wipe On from Bg** reverses it. **Auto Trans** uses `frame/(duration_frames-1)` instead of manual Progress. The effective ratio is `pe`. Exact early-outs: `pe <= 1e-6` returns the raw source, `pe >= 1-1e-6` returns raw `to`.
- **Pattern coordinates**: centered frame-width units `(nx, ny) = ((x - cx)/width, (y - cy)/width)` with `cx=(width-1)/2`, `cy=(height-1)/2`. They are rotated by `-Angle` (`px = nx*cos + ny*sin`, `py = -nx*sin + ny*cos`) and horizontally scaled: `ux = px / Aspect Scale`, `uy = py`. Larger Aspect Scale stretches shapes horizontally.
- **Astroid metric**: `m = sqrt(|ux|) + sqrt(|uy|)`. The level set `m = K` is an astroid: a four-pointed star whose tips lie on the rotated axes — four wedge arms that merge into an X-like shape around the center. `Mmax` is the largest `m` over the four frame corners (plus 0.001), recomputed per pixel from the rotated/scaled frame half-extents `(cx/width, cy/width)`.
- **Wedge In** (default): the wedges contain the **source** and shrink inward. Boundary `K = (1 - pe) * Mmax`; inside the star is source. Signed edge distance `s = (K - m) / g`.
- **Wedge Out**: the wedges contain **`to`** and grow outward. Boundary `K = pe * Mmax`; inside the star is `to`. Signed edge distance `s = (m - K) / g`.
- **Distance conversion**: `g = clamp(sqrt(1/(4*aspect^2*|ux|) + 1/(4*|uy|)), 0.35, 12)` approximates `|grad m|` in frame-width coordinates, so `s` is a signed distance in frame-width units (negative = `to` side, positive = source side) that narrows naturally at the wedge tips.
- **Edge Softness** `e` (0..1 frame-width fraction, default 0): half-width `h = 0.5*e`; `m_to = 1 - smoothstep(-h, h, s)` when `e > 0`, else the hard test `s <= 0`.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| progress | float | 0 | 0..1 (normalized) | Wipe ratio 0..1 (Sapphire's documented Wipe Percent range is 0..1). Wipe Off to Bg: 0 shows source, 1 shows to. Ignored when Auto Trans is on. |
| transition_dir | enum | Wipe Off to Bg | Wipe Off to Bg, Wipe On from Bg | Wipe Off to Bg: transition from foreground/source to background/to. Wipe On from Bg: reverse direction. |
| auto_trans | bool | false | bool | Off: drive the wipe with Progress. On: compute progress from frame/(duration_frames-1) across the rendered sequence (Sapphire YES-NO popup documented default No). |
| wipe_direction | enum | Wedge In | Wedge In, Wedge Out | Selects the direction of motion of the wedges: Wedge In contains the first image (source) and shrinks inwards; Wedge Out contains the second image (to) and grows outwards (docs popup default Wedge In). |
| edge_softness | float | 0 | 0..1 (frame-width fraction) | Width of the soft transition edge around the wipe boundaries (docs default 0, range 0 or greater; NinoCut cap 1). 0 gives a hard threshold. |
| angle | float | 0 | -360..360 (degrees) | Rotation angle of the wedge pattern in degrees (docs default 0, range any; NinoCut -360..360). |
| aspect_scale | float | 1 | 0.01..100 (x) | Scales the aspect ratio of the wedge pattern; increase to stretch the shapes in the horizontal direction (docs default 1, range 0.01 or greater; NinoCut cap 100). |
| border_width | float | 0 | 0..1 (frame-width fraction) | If positive, draws a colored border band centered on the shifted wipe edge. Clean-room NinoCut unit: fraction of frame width; 0 disables the border (docs default 0, range 0 or greater; NinoCut cap 1). |
| border_color | color | #bf0000 | color | Color of the wipe border (Sapphire documented default rgb [0.75, 0, 0] = #bf0000). No effect unless Border Width is positive. |
| border_opacity | float | 1 | 0..1 (normalized) | Opacity of the border overlay (docs default 1, range 0..1). |
| border_softness | float | 0 | 0..1 (frame-width fraction) | Softens both edges of the border band (docs default 0, range 0 or greater; NinoCut cap 1). |
| border_shift | float | 0 | -1..1 (frame-width fraction) | Shifts the border band along the signed edge coordinate s (positive moves the border ahead of the wipe front / toward the source side). Clean-room unit: frame-width fraction (docs default 0, range any; NinoCut -1..1). |
| border_glow | float | 0 | 0..4 (x) | Adds a glow along the border of the wipe; value determines glow brightness (docs default 0, range 0 or greater; NinoCut cap 4). |
| glow_width | float | 0.1 | 0..1 (frame-width fraction) | Width of the glowing border falloff (docs default 0.1, range 0 or greater; NinoCut cap 1). |
| width_red | float | 1 | 0..4 (x) | Scales the red glow width; equal RGB widths match Glow Color, unequal widths create colored fringes (docs default 1; NinoCut cap 4). |
| width_green | float | 1.2 | 0..4 (x) | Scales the green glow width (docs default 1.2; NinoCut cap 4). |
| width_blue | float | 1.4 | 0..4 (x) | Scales the blue glow width (docs default 1.4; NinoCut cap 4). |
| glow_color | color | #ffffff | color | Color of the glowing border (Sapphire documented default rgb [1, 1, 1] = #ffffff). |
| noise_amp | float | 1 | 0..4 (x) | Amount of time-varying noise added to the glowing border (docs default 1, range 0 or greater; NinoCut cap 4; 0 disables noise sampling). |
| noise_freq | float | 16 | 0.1..20 (cycles/frame-width) | Spatial frequency of the glow noise (docs default 16, range 0.1..20). |
| noise_speed | float | 2 | -20..20 (cycles/second) | Speed at which the glow noise boils over time (docs default 2, range any; NinoCut cap -20..20). |
| opacity | enum | Normal | All Opaque, Normal, As Premult | All Opaque ignores input alpha and outputs alpha 1 (border/glow added to straight RGB); Normal outputs premultiplied RGBA (border composited over the wiped image, glow added and alpha raised to cover it); As Premult processes stored premultiplied RGBA (same premultiplied composite, RGB kept <= alpha). |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Second/background clip revealed by the wipe (`--effect-input to=<image>`). |

## Presets

| Preset | Description |
| --- | --- |
| start | 0%: source only (Wipe Off to Bg, Wedge In). |
| quarter | 25% Wedge In with soft wedge edges. |
| half_x | 50% Wedge In: four source wedges merged into an X around the center. |
| wedge_out_half | 50% Wedge Out: four to-image wedges growing outward from the center. |
| rotated_thin | 50% rotated 45 degrees with narrower horizontal aspect (tall wedges). |
| wide_glow | 50% horizontally stretched wedges with gold border and blue glow. |
| wedge_out_border | 40% Wedge Out with shifted soft border and white glow. |
| reverse | Reverse direction at 30% progress (effective 70%, Wedge In). |
| three_quarter | 75% Wedge In: small central X of source remaining. |
| full | 100%: to only. |

## Documented approximations and limits

- Sapphire documents controls and defaults but not the internal wedge formula. NinoCut models the four wedges as an astroid (four-pointed star) whose arms shrink inward for Wedge In and grow outward for Wedge Out; the exact silhouette and timing of the commercial plug-in may differ.
- Aspect Scale stretches the pattern horizontally by dividing the rotated x coordinate by Aspect Scale (docs: increase to stretch the shapes in the horizontal direction).
- Edge Softness, border, glow and shift widths are measured along the approximate first-order distance to the astroid boundary in frame-width units, not pixels or degrees.
- Ranges documented only as "0 or greater" or "any" are capped for NinoCut: edge_softness/border_width/border_softness/glow_width 0..1, angle -360..360, aspect_scale 0.01..100, border_shift -1..1, border_glow 0..4, width_* 0..4, noise_amp 0..4, noise_speed -20..20. Noise Freq keeps the documented 0.1..20.
- The AE-only on-screen widget toggles Show Angle (default off) and Show Glow Width (default off) and the shared Sapphire Load/Save Preset, Mocha, motion blur and OCIO framework controls are host features and are not exposed.
- Single direct shader pass, no spatial sampling loops. Bounded work per pixel during the transition: 4 corner metrics + 1 pixel metric (5 sqrt pairs), 1 noise3 call when glow/noise are active, and at most 8 nearest input reads (plus 2 to reads for opacity compositing). Exact 0/1 early-outs skip all geometry.

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
