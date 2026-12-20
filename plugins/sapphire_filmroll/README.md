# FilmRoll

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_filmroll` (clean-room remake of Boris FX Sapphire 2027 **FilmRoll**, `S_FilmRoll`, category Other Transitions). Output is `rgba8`, same dimensions, premultiplied RGBA. Source is the foreground/outgoing clip; the required image input **`to`** is the background/incoming clip (`--effect-input to=shot2.png`).

## Behavior

- **Progress** runs **0..1** (the documented Film Percent/Amount range, not 0..100). **Wipe Off to Bg** (default) maps 0 = source, 1 = `to`; **Wipe On from Bg** reverses. **Auto Trans** uses `frame/(duration*fps - 1)`. **Slow In / Slow Out** (defaults 0.5/0.5, 0..1) shape effective progress with a monotone cubic Hermite curve.
- **Exact early-outs** on effective progress: `p <= 0.000001` returns source RGBA unchanged; `p >= 0.999999` returns `to` RGBA unchanged.
- **Film strip roll:** let `K = roll_speed` (integer 1..8) and `roll = p*K*height`. For sample row `ys = y + shake`, strip coordinate `s = roll + ys` and seam coordinate `sb = s - K*height`. For `sb < -border/2`, source is sampled at row `mod(s, height)`; for `sb > +border/2`, `to` is sampled at row `mod(sb, to_height)`. For K=1 this is a standard upward roll: source scrolls off the top while `to` enters from the bottom. For K>1 the outgoing clip repeats seamlessly as the strip scrolls K screen heights and the incoming clip enters over the final screen height, ending at its normal position. Rev/On-from-Bg plays the strip backward through reversed progress.
- **5-tap nearest blur:** a single pass loop over 5 fixed taps. With Defocus active, taps are center (weight 0.4), up/down (0.15 each) and left/right (0.15 each), with vertical reach `defocus_radius + motion_blur_reach`. With only Motion Blur active, taps are center (0.5) and up/down (0.25 each); with neither, only the center tap has weight 1. Motion blur reach is `motion_blur * |shake_px| * 0.35`. Defocus radius is `damage_envelope * defocus * 2 * (min_dim/540)` times a deterministic temporal factor from random/wave amplitude and frequency.
- **Gate shake:** vertical displacement per frame computed from `jumpiness`, `shake_random` and a sine term, seeded by `seed`, scaled by `damage_envelope * damage_amount * shake_amplitude * height * 0.04`.
- **Damage overlays** use a straight-RGB workspace after un-premultiplying the tap average:
  - **Stains:** an 8x5 hash grid of probability-gated soft blobs colored between `stain_color1` and `stain_color2`; density uses `clamp(stain_density/14,0,1) * damage_clamp`.
  - **Dust:** one hashed probability-gated cell per pixel of size `max(3, min_dim*0.012)`, with a soft dark speck scaled by `dust_size`.
  - **Hairs:** 4 probability-gated wavy vertical strands (persisting 3 frames), width scaled by `hair_size`, colored by `hair_color`.
  - **Scratches:** 4 probability-gated woven/rough strands; dark strands persist about 10 frames, rare white strands (10%) about 2 frames; deterministic roughness from 1D noise and segment gaps.
  - **Flicker:** straight RGB multiplier, `1 + damage_envelope * damage_amount * flicker * (random + wave)`, clamped 0..4.
  - **Vignette:** elliptical smoothstep darkening from `vignette_radius`, `vignette_edge_softness` and `vignette_rel_height`, scaled by darkness and damage.
- **Border and glow:** seam band half-width is `border_height*height/2` with a 1-2 px antialiased edge, shown in warm border color (0.96, 0.92, 0.84). A warm additive glow (1.0, 0.82, 0.52) with Gaussian falloff width `glow_width*min_dim` and peak `glow_brightness * sin(pi*p)` surrounds the seam and adds to output alpha where needed. Both fade automatically toward the transition endpoints.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| progress | float | 0 | 0..1 | Transition ratio 0..1 (Sapphire's documented Film Percent/Amount range). Wipe Off to Bg: 0 = source, 1 = to; Wipe On from Bg reverses. Ignored when Auto Trans is on. |
| transition_dir | enum | "Wipe Off to Bg" | Wipe Off to Bg, Wipe On from Bg | Wipe Off to Bg rolls from source to to; Wipe On from Bg rolls from to back to source. |
| auto_trans | bool | false | bool | Off: use Progress. On: compute progress from frame/(duration*fps-1) across the rendered sequence. |
| slow_in | float | 0.5 | 0..1 | Eases the start of the roll with a monotone cubic Hermite ratio curve (0 = linear start, 1 = zero-slope soft start). |
| slow_out | float | 0.5 | 0..1 | Eases the end of the roll with a monotone cubic Hermite ratio curve (0 = linear end, 1 = zero-slope soft end). |
| roll_speed | int | 1 | 1..8 | Vertical rolling distance over the full transition, in screen heights (documented default 1, integer; bounded 1..8). With speed K the film strip scrolls K screen heights and the incoming clip enters over the final screen height. |
| motion_blur | float | 0.5 | 0..8 | Vertical motion-blur reach proportional to the current shake displacement; folded into the 5-tap nearest blur along with Defocus. |
| border_height | float | 0.1 | 0..1 | Height of the warm border band between the outgoing and incoming clips, in screen heights (0 disables the border). |
| glow_brightness | float | 0.5 | 0..4 | Peak brightness of the glowing border; automatically fades to zero at both transition endpoints. |
| glow_width | float | 0.224 | 0..1 | Width of the glowing border falloff in frame heights (scaled by the smaller frame dimension). |
| damage_amount | float | 2 | 0..4 | Peak multiplier for all film damage (stains, dust, hairs, scratches, shake, flicker, defocus, vignette), fading to zero at the transition endpoints. |
| seed | float | 0.123 | 0..1000 | Deterministic seed for shake, scratches, stains, dust, hairs, flicker and defocus. Same seed/frame gives repeatable damage. |
| stain_density | float | 2 | 0..16 | Stains per frame (fractional values act as probability). Clean-room bounded 0..16; the shader samples an 8x5 hash grid of potential stains. |
| stain_size | float | 1 | 0..4 | Scales the radius of each soft stain blob. |
| stain_opacity | float | 0.5 | 0..1 | Opacity of each stain up to 1. |
| stain_color1 | color | "#000000" | color | Beginning color of the per-stain color range. |
| stain_color2 | color | "#402000" | color | End color of the per-stain color range (documented default dark brown RGB 0.25, 0.125, 0). |
| dust_density | float | 60 | 0..200 | Average number of dust specks per frame (bounded 0..200); probability-gated cells in a hashed grid. |
| dust_size | float | 1 | 0..4 | Scales dust speck radius. |
| dust_opacity | float | 0.8 | 0..1 | Opacity of dust specks up to 1. |
| hairs | float | 2 | 0..8 | Number of hairs stuck in the projector gate (bounded 0..8); probability-gated across 4 hair slots persisting for 3 frames. |
| hair_size | float | 1 | 0..4 | Scales hair width. |
| hair_opacity | float | 1 | 0..1 | Opacity of hair strokes up to 1. |
| hair_color | color | "#000000" | color | Color of hair strokes. |
| scratches | float | 5 | 0..20 | Average number of scratches per frame (bounded 0..20); probability-gated across 4 scratch slots, with dark lines dominating and rare white lines. |
| scratch_width | float | 0.15 | 0.01..4 | Average scratch width in approximate NTSC-scaled pixels (scaled by frame height/480). |
| scratch_opacity | float | 1 | 0..1 | Maximum opacity of scratches. |
| scratch_roughness | float | 1 | 0..4 | Roughens scratch edges with deterministic 1D noise displacement. |
| gaps | float | 0.28 | 0..1 | Probability-like amount of skipped/broken segments along each scratch. |
| weave_amount | float | 1 | 0..4 | Horizontal weave amplitude of scratches across the frame. |
| weave_frequency | float | 0.1 | 0.01..2 | Weave oscillation frequency along each scratch (cycles per frame, clean-room bounded 0.01..2). |
| shake_amplitude | float | 0.2 | 0..2 | Amplitude of vertical gate shake as a fraction of frame height. |
| shake_frequency | float | 1 | 0..8 | Scales how quickly the deterministic shake pattern changes per frame. |
| shake_jumpiness | float | 1 | 0..4 | Weight of large-scale frame-to-frame jumps in the shake signal. |
| shake_random | float | 0.1 | 0..2 | Weight of small-scale random jitter in the shake signal. |
| vignette_darkness | float | 0.5 | 0..1 | How strongly frame corners darken (0 = none, 1 = maximum). |
| vignette_radius | float | 1 | 0.1..4 | Radius of the vignette ellipse where edge darkening begins. |
| vignette_edge_softness | float | 0.5 | 0..4 | Width of the soft vignette transition around the radius. |
| vignette_rel_height | float | 0.75 | 0.1..4 | Aspect ratio (relative height) of the vignette ellipse; 0.75 matches NTSC-style 4:3 relative sizing. |
| flicker | float | 1 | 0..4 | Peak brightness flicker strength (0 disables), fading with Damage Amount and the transition envelope. |
| flicker_rand_amp | float | 1 | 0..4 | Amplitude of random frame-to-frame brightness flicker. |
| flicker_rand_freq | float | 10 | 0..60 | Frequency scaling of random flicker over sequence frames. |
| flicker_wave_amp | float | 0 | 0..4 | Amplitude of periodic sine-wave brightness flicker. |
| flicker_wave_freq | float | 5 | 0.1..30 | Frequency of periodic brightness flicker in cycles per second (time based). |
| defocus | float | 0.5 | 0..4 | Base projector defocus amount in pixels (scaled by frame size / 540 and Damage Amount). |
| defocus_rand_amp | float | 1 | 0..4 | Amplitude of random temporal variation in defocus radius. |
| defocus_rand_freq | float | 10 | 0..60 | Frequency scaling of random defocus variation over sequence frames. |
| defocus_wave_amp | float | 0 | 0..4 | Amplitude of periodic temporal variation in defocus radius. |
| defocus_wave_freq | float | 5 | 0.1..30 | Frequency of periodic defocus wave variation. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Incoming clip that rolls on as the source rolls off. |

## Presets

| Preset | Description |
| --- | --- |
| start | 0%: exact source output. |
| quarter_clean | 25% roll with clean film (damage_amount 0, border_height 0.1, glow 0.5). |
| half_defaults | 50% default film roll with full default damage, border and glow. |
| half_clean | 50% clean roll with no damage, a 0.16 border and strong warm glow. |
| half_speed2 | 50% at Roll Speed 2 with shift-free doubled scroll and default damage. |
| half_heavy_damage | 50% heavy archival damage (3.5x) with strong shake, scratches, stains and defocus. |
| half_linear_clean | 50% linear roll with damage_amount 0 and 0.24 border. |
| half_borderless_damage | 50% roll with only shakes, flicker and dust (border 0, glow 0, other damage reduced). |
| three_quarter | 75% roll near the incoming clip with default damage. |
| reverse_quarter | Reverse direction at 25% (effective 75%, mostly to). |
| full | 100%: exact to output. |

## Clean-room approximations and fuel

- Sapphire documents controls/defaults but not strip packing, damage generators, glow color or internal kernels. The repeating multi-band film strip, rolling final screen height, probability-gated cell overlays, 4-slot hair/scratch accumulators, 5-tap nearest blur, deterministic hash formulas and warm border/glow colors are clean-room NinoCut choices.
- Documented ranges marked "any" or very wide are bounded: Roll Speed 1..8 (integer; no reverse-speed parameter in this clean-room port), Stain Density 0..16 (documented 0..500), Dust Density 0..200, Hairs 0..8, Scratches 0..20, Scratch Width 0.01..4, Damage Amount/Flicker/Defocus/Wave amps 0..4, Frequency parameters bounded as listed. Sapphire's full Stain Print/Negative, Dust On Print/Negative, Vary Density/Size/Color, Hair Persistence/Wiggle, Scratches length/area center/width/taper, Fill/Flip Stamps and per-feature Combine popups are not exposed; each remaining parameter is a compact clean-room approximation.
- The border color/glow tint and the warm stain default `#402000` approximate documented RGB [0.25, 0.125, 0] and generic glow elements.
- Sapphire's shared Mocha/mattes, OCIO, Load/Save Preset, host motion-blur and on-screen widgets are not exposed.
- **Fuel / limits:** single pass, no buffers/state, nearest input sampling only. Fixed 5-tap loop (early-outs bypass it), max 20 nearest image-input reads per pixel (5 taps x 4 channels; taps with zero weight perform no reads or still skip sampling via weight guard). Additionally bounded loops of 4 hair slots and 4 scratch slots per pixel, each lightweight hash/trig/noise arithmetic. Under SDK 1.8.0 the host grants `min(max_fuel, 200,000,000 + width*height*1024)` fuel per invocation (default cap 2,000,000,000); no manifest fuel override exists.

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
