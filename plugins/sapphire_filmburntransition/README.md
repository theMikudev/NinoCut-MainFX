# FilmBurnTransition

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_filmburntransition` (clean-room remake of Boris FX Sapphire 2027 **FilmBurnTransition**, `S_FilmBurnTransition`, category Other Transitions). Output is `rgba8`, same dimensions, premultiplied RGBA. Source is the foreground/outgoing clip; the required image input **`to`** is the background/incoming clip (`--effect-input to=shot2.png`).

## Behavior

- **Progress** runs **0..1** (Dissolve Percent range, not 0..100). **Dissolve Off to Bg** (default) maps 0 = source, 1 = `to`; **Dissolve On from Bg** reverses. **Auto Trans** uses `frame/(duration*fps - 1)`. **Slow In / Slow Out** (defaults 0.5/0.5, 0..1) shape effective progress with a monotone cubic Hermite curve.
- **Exact early-outs** on effective progress in the final shader: `p <= 0.000001` returns source RGBA unchanged; `p >= 0.999999` returns `to` RGBA unchanged.
- **Dissolve Speed** (default 50, bounded 1..200): the clip mix uses `pd = clamp((p - 0.5)*speed + 0.5, 0, 1)`; at the default the from/to mix occurs in a narrow window around the midpoint. The film-burn envelope `env = clamp(sin(pi*p),0,1)` still ramps light leaks and damage over the entire duration and reaches zero at both endpoints.
- **Pass 1 (`fbt_base`)** computes the dissolved straight-color clips (source and `to` are unpremultiplied, mixed by `pd`, alpha mixed linearly) and three procedural light-leak flashes:
  - Normalized frame coordinates are `u = (x+0.5 - width/2)/min(width,height)`, `v = (y+0.5 - height/2)/min(width,height)`.
  - Each flash maps its documented `centerN` into this space as `centerN * 0.25`; moves by `motion_amount * 0.2 * (p - delay)` for Linear or `motion_amount * 0.1 * sin(2*pi*(p-delay))` for Wave at `motion_angleN` degrees (screen y-down, 90 = down); rotates by `rotationN`, stretches along the rotated local x axis by `stretchN`, and evaluates a Circle or regular Polygon radial metric with radius `sizeN * 0.22`.
  - Edge alpha is `1 - smoothstep(1 - softness*0.35, 1 + softness*0.10, q)`; color blends inner to outer color with `smoothstep(midpoint - 0.125*softness, midpoint + 0.125*softness, q)`; emission multiplies brightness, hash-noise modulation `1 + noise_amp*0.5*(hash2-1)`, nonnegative sinusoidal flicker at `flicker_freq` cycles across progress, and `env`. Accumulated coverage is `sum(alpha*env)`.
  - **Flashes Combine:** Normal mixes base toward the average flash color by coverage; Add adds emission; Screen screens with emission clamped 0..1; Mult multiplies by `(1-coverage)+emission`; Overlay mixes base toward overlay(base, emission) by coverage.
- **Final shader overlays** operate on the straight base RGB from pass 1, scale with `env`, are deterministic from `seed` and sequence frame `fid = floor(frame+0.5)`, and output premultiplied by the base clip alpha:
  - **Leader:** persistent epoch `floor(fid/leader_persistence)` is active when `hash1(epoch + leader_seed) <= leader_amount`. Draws a ring/crosshair plus style-specific mark: Countdown (inner hand and bar), Text (three bars), or Sync Mark (inner ring). Scaled by `leader_size*min_dim*0.11`, positioned by `leader_center` (frame-width units from center), colored `leader_color`, at `leader_opacity*env`.
  - **Writing:** persistent epoch at `writing_persistence`, active by `writing_amount`; `writing_style` Wax Pencil (three wavy strokes), Horizontal Text (three bars), or Vertical Text (three columns), sized `writing_size*min_dim*0.085`, positioned by `writing_center`, colored `writing_color`, at `writing_opacity*env`.
  - **Edges:** `edges_style` Sprockets Vertical A (6 holes/edge), B (10 holes/edge), or Single Vertical Sprocket (one centered hole). Holes are rounded-free rectangular boxes with antialiased center fill `edges_center_color` and perimeter outline ring `edges_outline_color`, scaled by `edges_size`, offset by `edges_center`, faded by `env`.
  - **Scratches:** two groups × three probability-gated woven strands. Group 1 has 3-frame persistence, group 2 has 9-frame persistence; probability per slot is `clamp(amount*0.55,0,0.95)`. Each strand uses deterministic position, sinusoidal weave, 1D-noise roughness and hashed vertical gap segments; colors are `scratches1_color` (default black) and `scratches2_color` (default gray), faded by `scratches_opacity*env`.
  - **Hairs and Stains:** 3 probability-gated wavy hair strands persisting 4 frames (prob `hairs_amount/8*env`, `hairs_opacity`, `hairs_color`), plus a **6x4** probability-gated hash grid of soft stain blobs with random center, radius `stains_size*min_dim*0.06`, `stains_opacity`, color mixed between `stains_color1` and `stains_color2`.
  - **Dust:** one probability-gated cell per pixel, cell size `max(3, min_dim*0.012)`, density gate `dust_density/300*env`, soft circular speck radius scaled by `dust_size*3`, opacity `dust_opacity`, color mixed between `dust_color1` and `dust_color2`.
  - **Grain:** hashed grain cells of `grain_size` pixels, amplitude `grain_amp * env * 0.1` weighted by darks/mids/brights according to base luma, using one luma hash when `grain_mono` is on or independent R/G/B hashes otherwise.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| progress | float | 0 | 0..1 | Transition ratio 0..1. Dissolve Off to Bg: 0 = source, 1 = to; Dissolve On from Bg reverses. Ignored when Auto Trans is on. |
| transition_dir | enum | "Dissolve Off to Bg" | Dissolve Off to Bg, Dissolve On from Bg | Dissolve Off to Bg transitions from source to to; Dissolve On from Bg transitions from to back to source. |
| auto_trans | bool | false | bool | Off: use Progress. On: compute progress from frame/(duration*fps-1) across the rendered sequence. |
| slow_in | float | 0.5 | 0..1 | Eases the start of the transition with a monotone cubic Hermite ratio curve (0 = linear start, 1 = zero-slope soft start). |
| slow_out | float | 0.5 | 0..1 | Eases the end of the transition with a monotone cubic Hermite ratio curve (0 = linear end, 1 = zero-slope soft end). |
| dissolve_speed | float | 50 | 1..200 | Speed of the clip dissolve. 1 spreads the clip mix across the whole transition; higher values compress it around the midpoint (default 50 = snappy flash-frame dissolve). FilmBurn light leaks and damage still ramp over the full duration. Clean-room bounded 1..200. |
| flashes_combine | enum | "Add" | Normal, Add, Screen, Mult, Overlay | How the accumulated flash layer combines with the dissolving clips: Normal composite, additive Add, Screen, multiply Mult, or Overlay. |
| seed | float | 0.123 | 0..1000 | Deterministic seed for flash flicker/noise and all film damage generators. |
| flash1 | bool | true | bool | Turn the first light-leak flash on or off. |
| size1 | float | 1.4 | 0..12 | Size of the first flash; the clean-room radius is size*0.22 in frame-width/min-dimension normalized units. |
| stretch1 | float | 2.23 | 0.05..16 | Stretches the first flash along its rotated local axis (larger values make a longer streak). |
| rotation1 | float | -59 | -180..180 | Rotates the first flash in degrees. |
| brightness1 | float | 0.4 | -4..4 | Brightness of the first flash; 0 disables its emission. |
| center1 | vec2 | [-0.371,-2.97] | vec2 | Center of the first flash in documented center units; the clean-room mapping scales center by 0.25 normalized frame-width units around the frame center. |
| outer_color1 | color | "#ff4200" | color | Outer color of the first flash (reached toward the outer edge beyond Midpoint1). |
| inner_color1 | color | "#bd4c59" | color | Inner color of the first flash (used inside Midpoint1). |
| midpoint1 | float | 0.4 | 0..1 | Midpoint of the inner-to-outer color transition for the first flash. |
| softness1 | float | 1 | 0..4 | Softness of the first flash edge (also widens the color transition band). |
| shape1 | enum | "Circle" | Circle, Polygon | Shape of the first flash: Circle or regular Polygon. |
| num_sides1 | int | 6 | 3..16 | Number of sides in the first flash when Shape1 is Polygon. |
| noise_amp1 | float | 0 | 0..8 | Amplitude of deterministic hash noise in the first flash emission. |
| flicker_amp1 | float | 2.9 | 0..8 | Amplitude of sinusoidal flicker in the first flash over transition progress. |
| flicker_freq1 | float | 5 | 0..30 | Frequency of the first flash flicker in cycles across the transition. |
| motion_style1 | enum | "Linear" | Linear, Wave | How the first flash moves over transition progress: Linear or Wave. |
| motion_amount1 | float | 1 | 0..10 | How far the first flash moves over the transition (clean-room travel = amount*0.2 normalized units at full progress). |
| motion_angle1 | float | 90 | 0..360 | Angle of motion of the first flash away from Center1 in degrees (screen coordinates, 90 = down). |
| motion_delay1 | float | 0 | 0..1 | Transition-progress delay before the first flash starts moving (0..1). |
| flash2 | bool | true | bool | Turn the second light-leak flash on or off. |
| size2 | float | 2 | 0..12 | Size of the second flash; the clean-room radius is size*0.22 in frame-width/min-dimension normalized units. |
| stretch2 | float | 0.5 | 0.05..16 | Stretches the second flash along its rotated local axis (larger values make a longer streak). |
| rotation2 | float | 0 | -180..180 | Rotates the second flash in degrees. |
| brightness2 | float | 1 | -4..4 | Brightness of the second flash; 0 disables its emission. |
| center2 | vec2 | [3.03,-1.1] | vec2 | Center of the second flash in documented center units; the clean-room mapping scales center by 0.25 normalized frame-width units around the frame center. |
| outer_color2 | color | "#45456e" | color | Outer color of the second flash (reached toward the outer edge beyond Midpoint2). |
| inner_color2 | color | "#eb07e6" | color | Inner color of the second flash (used inside Midpoint2). |
| midpoint2 | float | 0.8 | 0..1 | Midpoint of the inner-to-outer color transition for the second flash. |
| softness2 | float | 1 | 0..4 | Softness of the second flash edge (also widens the color transition band). |
| shape2 | enum | "Circle" | Circle, Polygon | Shape of the second flash: Circle or regular Polygon. |
| num_sides2 | int | 5 | 3..16 | Number of sides in the second flash when Shape2 is Polygon. |
| noise_amp2 | float | 1 | 0..8 | Amplitude of deterministic hash noise in the second flash emission. |
| flicker_amp2 | float | 0 | 0..8 | Amplitude of sinusoidal flicker in the second flash over transition progress. |
| flicker_freq2 | float | 5 | 0..30 | Frequency of the second flash flicker in cycles across the transition. |
| motion_style2 | enum | "Linear" | Linear, Wave | How the second flash moves over transition progress: Linear or Wave. |
| motion_amount2 | float | 1.7 | 0..10 | How far the second flash moves over the transition (clean-room travel = amount*0.2 normalized units at full progress). |
| motion_angle2 | float | 145 | 0..360 | Angle of motion of the second flash away from Center2 in degrees (screen coordinates, 90 = down). |
| motion_delay2 | float | 0 | 0..1 | Transition-progress delay before the second flash starts moving (0..1). |
| flash3 | bool | true | bool | Turn the third light-leak flash on or off. |
| size3 | float | 1.4 | 0..12 | Size of the third flash; the clean-room radius is size*0.22 in frame-width/min-dimension normalized units. |
| stretch3 | float | 1 | 0.05..16 | Stretches the third flash along its rotated local axis (larger values make a longer streak). |
| rotation3 | float | 0 | -180..180 | Rotates the third flash in degrees. |
| brightness3 | float | 0.9 | -4..4 | Brightness of the third flash; 0 disables its emission. |
| center3 | vec2 | [0,-3.53] | vec2 | Center of the third flash in documented center units; the clean-room mapping scales center by 0.25 normalized frame-width units around the frame center. |
| outer_color3 | color | "#f7f7f7" | color | Outer color of the third flash (reached toward the outer edge beyond Midpoint3). |
| inner_color3 | color | "#fd35ff" | color | Inner color of the third flash (used inside Midpoint3). |
| midpoint3 | float | 0.9 | 0..1 | Midpoint of the inner-to-outer color transition for the third flash. |
| softness3 | float | 0.7 | 0..4 | Softness of the third flash edge (also widens the color transition band). |
| shape3 | enum | "Polygon" | Circle, Polygon | Shape of the third flash: Circle or regular Polygon. |
| num_sides3 | int | 4 | 3..16 | Number of sides in the third flash when Shape3 is Polygon. |
| noise_amp3 | float | 1 | 0..8 | Amplitude of deterministic hash noise in the third flash emission. |
| flicker_amp3 | float | 1 | 0..8 | Amplitude of sinusoidal flicker in the third flash over transition progress. |
| flicker_freq3 | float | 5 | 0..30 | Frequency of the third flash flicker in cycles across the transition. |
| motion_style3 | enum | "Linear" | Linear, Wave | How the third flash moves over transition progress: Linear or Wave. |
| motion_amount3 | float | 2 | 0..10 | How far the third flash moves over the transition (clean-room travel = amount*0.2 normalized units at full progress). |
| motion_angle3 | float | 90 | 0..360 | Angle of motion of the third flash away from Center3 in degrees (screen coordinates, 90 = down). |
| motion_delay3 | float | 0.4 | 0..1 | Transition-progress delay before the third flash starts moving (0..1). |
| leader_enable | bool | false | bool | Turn on or off the film leader overlay (clean-room analytic ring/crosshair, countdown mark or text bars). |
| leader_style | enum | "Sync Mark" | Countdown, Text, Sync Mark | Style of leader element: Countdown (ring with hand and bar), Text (three horizontal bars), or Sync Mark (ring, crosshair and inner sync ring). |
| leader_amount | float | 0.5 | 0..1 | Probability that a persistence epoch contains leader elements. |
| leader_persistence | int | 4 | 1..24 | Number of consecutive frames each leader epoch persists. |
| leader_opacity | float | 0.4 | 0..1 | Opacity of leader elements up to 1. |
| leader_center | vec2 | [0,0] | vec2 | Leader center offset in normalized frame-width units relative to the frame center. |
| leader_size | float | 1.4 | 0.1..8 | Size multiplier of the leader mark. |
| leader_color | color | "#ffffff" | color | Color of leader elements. |
| leader_seed | float | 0.125 | 0..1000 | Seed for leader epoch selection. |
| writing_enable | bool | false | bool | Turn on or off editorial writing over the film (clean-room wavy wax-pencil lines or horizontal/vertical text bars). |
| writing_style | enum | "Wax Pencil" | Horizontal Text, Vertical Text, Wax Pencil | Style of editorial writing: Horizontal Text bars, Vertical Text bars, or Wax Pencil wavy strokes. |
| writing_amount | float | 1 | 0..1 | Probability that a writing persistence epoch is visible. |
| writing_persistence | int | 7 | 1..24 | Number of consecutive frames each writing epoch persists. |
| writing_opacity | float | 0.5 | 0..1 | Opacity of writing elements up to 1. |
| writing_center | vec2 | [0.741,-0.409] | vec2 | Writing center offset in normalized frame-width units relative to the frame center. |
| writing_size | float | 1 | 0.1..8 | Size multiplier of writing elements. |
| writing_color | color | "#343434" | color | Color of editorial writing elements. |
| writing_seed | float | 0.125 | 0..1000 | Seed for writing epoch selection and stroke phase. |
| edges_enable | bool | false | bool | Turn on or off sprocket holes / edge elements on the left and right frame edges. |
| edges_style | enum | "Sprockets Vertical B" | Sprockets Vertical A, Sprockets Vertical B, Single Vertical Sprocket | Sprocket pattern: 6 vertical holes per side (A), 10 per side (B), or one centered single vertical sprocket hole. |
| edges_center | vec2 | [0,0] | vec2 | Sprocket pattern offset in normalized frame-width units. |
| edges_size | float | 1.13 | 0.1..4 | Scales sprocket hole width, height and spacing. |
| edges_outline_color | color | "#ffffff" | color | Color of the outline ring around each sprocket hole. |
| edges_center_color | color | "#000000" | color | Color inside each sprocket hole. |
| scratches_enable | bool | true | bool | Turn on or off the two procedural scratch groups. |
| scratches1_amount | float | 0.5 | 0..2 | Density amount of the first scratch group (black by default, 3-frame epoch persistence). |
| scratches2_amount | float | 0.5 | 0..2 | Density amount of the second scratch group (gray by default, 9-frame epoch persistence). |
| scratches_width | float | 0.03 | 0.005..1 | Width of scratches in normalized units (scaled by min frame dimension * 0.08; minimum ~0.9 px). |
| scratches_opacity | float | 1 | 0..1 | Opacity of all scratches up to 1. |
| scratches_roughness | float | 0.5 | 0..4 | Roughens scratch edges via deterministic 1D noise displacement. |
| gaps | float | 0.11 | 0..1 | Amount of skipped/broken segments along each scratch. |
| scratches1_color | color | "#000000" | color | Color of the first scratch group. |
| scratches2_color | color | "#666666" | color | Color of the second scratch group. |
| hairs_stains_enable | bool | true | bool | Turn on or off hairs and stains. |
| hairs_amount | float | 1.5 | 0..8 | Number of hairs stuck on the projector (probability-gated across 3 wavy strands with 4-frame persistence). |
| hairs_opacity | float | 0.3 | 0..1 | Opacity of hairs up to 1. |
| hairs_color | color | "#000000" | color | Color of hairs. |
| stains_density | float | 0.5 | 0..16 | Stains per frame (a 6x4 probability-gated hash grid of soft blobs; fractional values act as probability). |
| stains_size | float | 0.5 | 0..4 | Scales the radius of each soft stain blob. |
| stains_opacity | float | 0.5 | 0..1 | Opacity of stains up to 1. |
| stains_color1 | color | "#000000" | color | Beginning color of each stain's random color range. |
| stains_color2 | color | "#606060" | color | End color of each stain's random color range. |
| dust_enable | bool | true | bool | Turn on or off deterministic dust specks. |
| dust_density | float | 140 | 0..300 | Average number of dust specks per frame (probability-gated cells in a hashed grid). |
| dust_size | float | 0.3 | 0.05..4 | Scales dust speck radius. |
| dust_opacity | float | 0.5 | 0..1 | Opacity of dust specks up to 1. |
| dust_color1 | color | "#ffffff" | color | Beginning color of each dust speck's random color range. |
| dust_color2 | color | "#8d8d8d" | color | End color of each dust speck's random color range. |
| grain_enable | bool | true | bool | Turn on or off film grain. |
| grain_amp | float | 1 | 0..2 | Scales the amplitude of film grain; 0 disables grain. |
| grain_size | float | 1 | 0.1..8 | Scales grain cell size (larger = coarser grain). |
| grain_amp_darks | float | 2 | 0..2 | Relative grain amplitude in dark regions (luma below 0.5). |
| grain_amp_mids | float | 1 | 0..2 | Relative grain amplitude in midtones (luma around 0.5). |
| grain_amp_brights | float | 0.5 | 0..2 | Relative grain amplitude in bright regions (luma above 0.5). |
| grain_mono | bool | false | bool | Off: independent per-channel grain hashes; On: same monochrome grain pattern for R/G/B (still scaled by per-channel amplitude weights). |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Background / second clip revealed by the dissolve. |

## Presets

| Preset | Description |
| --- | --- |
| start | 0%: exact source output. |
| quarter_clean | 25% linear clean dissolve at Dissolve Speed 1 with flashes, scratches, hairs/stains, dust and grain disabled. |
| half_defaults | 50% default dissolve with all three flashes and default film damage. |
| half_snappy | 45% with Dissolve Speed 20 so the clip mix snaps around the midpoint while burns/damage still span the duration. |
| half_cool_leak | 50% cool blue/cyan re-colored flash1 and flash2 centered in frame, Screen combine. |
| half_leader_countdown | 50% default burn with an always-on Countdown leader mark at center. |
| half_text_and_bars | 50% burn with Text leader and Horizontal Text writing bars. |
| half_wax_sprockets | 50% burn with Wax Pencil notes and 10-per-side vertical sprockets. |
| half_heavy_damage | 50% heavy archival damage with more dust, hairs, stains, scratches and coarse grain. |
| half_screen_bright | 50% bright Screen-combined leaks with boosted flash brightness and no heavy damage. |
| reverse_half | Reverse direction at 50% (same midpoint, reversed progress mapping). |
| full | 100%: exact to output. |

## Clean-room approximations and fuel

- Sapphire documents controls/defaults but not internal formulas. The Hermite Slow In/Out shaping, `pd = (p-0.5)*speed+0.5` dissolve compression, center scaling (`center*0.25`), motion travel factors, flash radius/mapping, hash-noise, analytic leader/writing/edges graphics, scratch/hair/stain/dust grids and grain kernel are clean-room NinoCut choices.
- The documented FilmBurnTransition table lists roughly 130+ controls (including per-flash `Noise Freq`, `Noise Freq Rel Y`, `Shape` polygon variants beyond 3..16, `Leader Color/Glow/Combine`, `Writing Color/Glow/Combine`, `Edges Color/Combine`, `Scratches Length/Vary Width/Opacity/Rough Freq/Area Center/Area Width/Weave Frequency`, `Hairs Persistence/Wiggle/Size/Vary Size/Combine`, `Stains Color/Combine`, `Dust Vary Size/Color/Combine`, `Grain Blur/Amp Color channels`, `Vary Leader Size/Position`, `Motion Freq`, `Vary Writing Size/Position`, `Vary Edges Pos`). This compact clean-room port exposes 120 curated typed controls covering all main groups/toggles: transitions, three full flashes (19 params each), combine, leader, writing, edges, scratches, hairs & stains, dust, grain. Omitted controls are folded into fixed documented defaults or cleaned-up approximations as described above; in particular, Leader/Writing/Edges use Normal-style overlays with their text/glow/combine sub-options folded away, and per-feature "Vary" randomization uses deterministic hash variation.
- Bounded clean-room ranges: Dissolve Speed 1..200 (documented default 50), flash size 0..12 (doc 0+), stretch 0.05..16 (doc 0+), brightness -4..4 (doc any), softness 0..4 (doc 0+), num_sides 3..16 (as documented), noise/flicker amps 0..8, motion_amount 0..10 (doc 0+), motion_delay 0..1 (doc 0+), leader/writing persistence 1..24 (doc default 4/7), writing/stains/dust densities, scratches amounts 0..2, grain_size 0.1..8. All other bounds follow the documented values or compact bounded equivalents listed in the parameter table.
- Sapphire's shared Mocha masks/tracking, OCIO color management, Load/Save Preset, host motion-blur and on-screen widgets are not exposed; the documented Flash/Leader/Writing/Edges/Scratch/etc. combine popups are replaced by fixed layer composite behavior except `flashes_combine`, which is fully exposed.
- **Fuel / limits:** two passes total (`fbt_base` + final shader), nearest input sampling only. The base pass reads at most 4 image channels of `to` per pixel plus current source channels; final early-out branches read 0 (source) or 4 (`to`) channels, and the intermediate branch reads no extra image inputs (only pass-buffer lookups). Flash loops are unrolled 3 blocks with zero loops; damage uses bounded non-nested or small loops: scratches 2 groups x 3 slots = 6 iterations, hairs 3 iterations, all other overlays branch-only analytic math. Under SDK 1.8.0 the host grants `min(max_fuel, 200,000,000 + width*height*1024)` fuel per invocation (default cap 2,000,000,000); no manifest fuel override exists.

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
