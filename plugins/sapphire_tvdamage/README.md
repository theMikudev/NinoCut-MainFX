# TVDamage

Clean-room NinoCut MainFX v3 effect `com.themikudev.mainfx.sapphire_tvdamage` - a single-shader remake of the documented Boris FX Sapphire 2027 **TVDamage** effect (Other Stylize), implemented from public documentation summaries and parameter descriptions only. No vendor code, binaries or presets were used.

- Plugin id: `com.themikudev.mainfx.sapphire_tvdamage`
- Output: `rgba8`, dimensions `same`
- Inputs: implicit `source` and optional matte `mask` (`--effect-input mask=<png>`)

## Behavior

Emulates television transmission and reception faults, VCR malfunctions and TV hardware problems inside one pass: static, colored interference, ghosting, horizontal and vertical hold, hum bars, color stripes, fast-forward torn bands, tape dropouts, visible scanlines, vignette, orthicon dark halos, color correction, fisheye and a CRT turn-off animation. `Reception Master` scales interference, ghosts, hold, bars and color stripes. `Mode` switches between color and black-and-white TV.

### Clean-room math (exact for this plugin)

1. **Frame and TV grid.** `fr = floor(time·24 + 0.5)` drives per-frame randomness. `tvpx = clamp(tv_pixels,1,4096)`, cell width `cw = W/tvpx`, cell indices `tx = floor(x/W·tvpx)`, `ty = floor(y/W·tvpx)` (square cells across the frame width, so vertical count follows aspect). With `downsample`, source sampling coordinates snap to cell centers `(tx+0.5)·cw-0.5, (ty+0.5)·cw-0.5`.
2. **Reception scale.** `rec = clamp(reception_master, 0, 5)` multiplies static, interference, ghosts, horizontal/vertical hold, hum bars and color stripes (bars use `min(rec,2)`).
3. **Fish Eye.** Radial source warp: normalized `dx=(bx-cx)/(W/2), dy=(by-cy)/(H/2), r²=min(dx²+dy²,2.5)`, scale `s = 1 - clamp(0.45·fisheye, -0.9, 0.9)·r²`; positive values expand the center (sample closer to center), negative pinch.
4. **Horizontal Hold.** Sums up to `min(h_octaves,4)` sine octaves over `by/H·h_frequency·(k+1)·0.63 + time·(0.17+0.14(k+1)) + seed·0.37(k+1)`, normalized by harmonic weights, adds a slow sine drift, multiplies by time envelope `1 + 0.35·h_time_vary·sin(2π(time·0.27+0.11·sin(time·0.13+seed)))` and shifts by `rec·horizontal_hold·0.075·W·wave`.
5. **Vertical Hold.** Roll phase `vph = fract(time·v_speed·0.11 + 0.07·v_random·noise1(time·0.73, seed+11) + 0.04·rec)`, gate `0.6+0.4·sin(2π(time·v_frequency·0.11 + 0.29·seed))`, shift `rec·vertical_hold·0.42·H·(2·vph-1)·gate`. The shift reaches up to roughly ±0.42·rec·vertical_hold frame heights.
6. **Blanking borders.** When held/shifted coordinates fall outside `[0,W-1]×[0,H-1]`, TV blanking is shown: dark blue-tinted base `0.015 + border_data·(0.14·[hash(dot)>0.84] + 0.05·[line hash>0.9])`, vertical extents multiplied by a 0.55..1.0 line pattern. Visible only within `border_width·W` horizontally and/or `border_height·H` vertically; farther out = black. Alpha 1 on borders, source alpha inside.
7. **Fast Forward.** For `fast_forward_amount > 0`: band index `bi = floor(y/H·band_frequency + band_shift + time·1.3 + fr·0.37)`, hash `u=hash2(bi·3.1+7.3, fr+seed·31)`; band active when `u < band_height` (smooth 0.02 transition). Active bands shift source horizontally by `(hash2(bi·7.7+1.3, fr·1.3+seed·13)-0.5)·2·W·0.16·min(ff,3)` and receive white noise of amplitude `0.28·min(ff,3)`.
8. **Static.** For cells where `hash3(tx+0.37fr, ty+1.13fr, seed·13+0.71fr) < static_density`, add black/white `(hash3(...)-0.5)·2·static_amplitude·rec·0.55` equally to RGB.
9. **Interference.** Jittered moving cell coordinates `ux = tx + dots_speed.x·time·0.06 + (hash-0.5)·jitter·0.03` (same for y), smooth value noise at `0.41·frequency`; where noise > 0.60 (smooth to 0.78), add independent RGB dot colors times `interference_amp·rec·0.45`.
10. **Ghosts.** `ng = clamp(num_ghosts,0,8)` (fuel cap; documented max 30), each ghost `gi` uses three hashes for distance, side, vertical offset and polarity. Horizontal offset `[shift·0.5 + side·spacing·(gi/ng)·(0.55+0.9·h1·vary_position)]·W`, vertical offset `(h3-0.5)·spacing·H·0.25·vary_position`, sample at shifted source minus offset; polarity negative when `h3 < negative_ghosts`, weight `ghost_amp·rec·0.35/ng`. Optional ghost-only blur averages a second tap offset by +(+blur,+blur) pixels.
11. **Hum Bars.** Main pulse `td_pulse(ph, bar1_width, 0.08/max(bar_sharpness,0.02))` and small pulse `td_pulse(ph·bar2_rel_frequency, 0.5, 0.08/max(bar2_sharpness,0.01))`, `ph = y/H·bar_frequency - time·bar_roll_speed·0.23`; multiply color by `max(1 + bars_brightness·min(rec,2)·((2·m1-1)·0.5 + (2·m2-1)·0.2), 0)`. Sharpness 0 removes the respective bar set.
12. **Color Stripes.** `cp = color_frequency·((x/W)cos(color_angle)+(y/H)sin(color_angle)) + time·roll_speed·0.13`; add `(sin 2πcp, sin 2π(cp+1/3), sin 2π(cp+2/3))·0.3·color_stripes_amplitude·rec`.
13. **Tape Dropouts.** Row noise `n = noise1(y/H·dropout_y_frequency·0.6+2, fr+seed·5)`, row on when `n > 1 - dropout_y_threshold` (smooth 0.04), frame on with probability `dropouts_always`, repeating white segments of length `dropout_length·W` every `(dropout_length+dropout_gap_length)·W`, amplitude `0.75·tape_dropout_brightness`.
14. **Scanlines.** Multiply RGB by `max(1 - clamp(scanlines,0,1.5)·(0.5+0.5·cos(2π·y/H·sfr)), 0)`, `sfr = scanlines_rel_frequency·tvpx·(H/W)·0.5`.
15. **Mono.** In `TVDamage Mono`, collapse RGB to Rec.709 luma before Orthicon and Color Correct.
16. **Orthicon.** Only when `orthicon > 0`: sample 4 cardinal neighbors of the shifted source at distance `0.05·min(W,H)·darks_width`, take their maximum luma `M`; multiply color by `clamp(1 - 0.35·orthicon·clamp(M - threshold, 0, 1), 0.1, 1)`. 12 extra reads only in this branch.
17. **Vignette.** Normalized elliptical distance `d = hypot((x-cx)/(W/2), ((y-cy)/(H/2))/vignette_rel_height)/vignette_radius`; multiply by `1 - vignette_darkness·smoothstep(1-soft, 1+soft, d)`.
18. **Color Correct.** Hue rotation matrix (Rodrigues around the neutral axis, angle `hue_shift`), saturation around Rec.709 luma, then `C = C·scale_lights·TintLights + offset_darks + TintDarks·(1 - clamp(luma,0,1))`.
19. **Turn Off (branch).** When `turn_off > 0`, this branch overrides other TV artifacts: collapse scales `ys = 1 - smoothstep(0,0.62,t)`, `xs = 1 - smoothstep(0.38,1,t)`; pixels inside the shrinking rectangle sample the scaled source, blend toward white by `smoothstep(0.15,0.95,t)`, brighten by `1+2.2t`, and fade by `clamp((1-t)/fade_out_time,0,1)`. A horizontal elliptical halo plus tiny core flash of amplitude `flare_brightness·exp(-((t-0.90)/(0.07·flare_width))²)` is added (widths scale with `flare_width`, floored to avoid division by zero). Alpha 1.
20. **Mask and output.** When a `mask` input is supplied, it is blurred by a 4-tap box when `blur_mask > 0`, converted via Mask Use Luma/Alpha, inverted if requested, and mixed between the untouched original source (black mask) and the damaged result (white mask). Output is straight RGB clamped 0..1, multiplied by alpha, RGBA8.

### Worked check

Clean signal preset (Reception Master 0, all artifact amps 0, scanlines 0, vignette 0, fisheye 0, turn-off 0, fast-forward 0, dropouts 0, orthicon 0, defaults for Color Correct): source is sampled (snapped to TV cells when Downsample is on), default bar/static/interference/ghost/hold/stripes products are all zero, scanline/vignette branches are skipped, hue 0/saturation 1/scale 1/tints white+black/offset 0 is identity, so output equals the source sampled at the TV grid (or exact source when downsample is off).

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| mode | enum | "TVDamage Color" | TVDamage Color, TVDamage Mono | Type of TV to simulate: Color simulates a color TV; Mono converts the damaged signal to black-and-white before Color Correct. |
| reception_master | float | 0.4 | 0..5 | Master scale for reception artifacts: interference, ghosting, horizontal/vertical hold, hum bars and color stripes. 0 gives perfect reception with all of those artifacts removed. Default 0.4. |
| tv_pixels | float | 720 | 1..4096 | Number of TV pixels across the frame width. Controls the cell size of static, interference, dropouts, scanlines and (with Downsample) source resolution. Default 720. |
| downsample | bool | true | true | When on, source sampling snaps to TV pixel cell centers, reducing resolution according to TV Pixels. Turn off to keep full-resolution source sampling while keeping TV-sized noise and scanlines. |
| seed | float | 0.123 | 0..1000 | Seed for the repeatable random generator used by static, interference, ghosts, fast-forward bands, dropouts and borders. Same seed reproduces the same result. Default 0.123. |
| interference_amp | float | 0.6 | 0..10 | Amplitude of semi-regular random color-dot interference from nearby electrical devices, scaled by Reception Master. Dot size follows TV Pixels. Default 0.6. |
| ghost_amp | float | 0.6 | 0..10 | Strength of multipath ghost copies of the image, scaled by Reception Master. 0 disables ghosts. Default 0.6. |
| horizontal_hold | float | 0.5 | 0..10 | Amount of semi-random horizontal image shifting from a weak horizontal-hold circuit, scaled by Reception Master. 0 disables. Default 0.5. |
| vertical_hold | float | 0.8 | 0..10 | Amount of vertical rolling motion from a weak vertical hold, scaled by Reception Master. 0 disables. Default 0.8. |
| bars_brightness | float | 0.3 | 0..10 | Overall strength of two mutually interfering rolling hum bars, scaled by Reception Master. 0 disables bars. Default 0.3. |
| color_stripes_amplitude | float | 0.2 | 0..10 | Overall brightness of rolling color stripes from chroma phase shifts, scaled by Reception Master. 0 disables. Default 0.2. |
| static_amplitude | float | 0.8 | 0..10 | Brightness of TV static noise pixels, scaled by Reception Master. Dot size follows TV Pixels. Default 0.8. |
| static_density | float | 0.7 | 0.01..1 | Fraction of TV pixel cells filled with static: higher = more static pixels, lower = only occasional dots. Default 0.7. |
| frequency | float | 1.28 | 0..500 | Interference pattern frequency; fractional values (e.g. 0.3, 1.23, 1.28) give the most natural semi-regular dot interference. Default 1.28. |
| dots_speed | vec2 | [100,-10] | [100,-10] | Horizontal and vertical speed of the interference dot pattern over time. Default [100, -10]. |
| jitter_amount | float | 10 | 0..1000 | Random per-frame jitter added to the interference dot pattern for extra realism. Default 10. |
| num_ghosts | int | 5 | 0..30 | Number of ghost copies spread across the frame. Documented range 0..30; the shader caps evaluation at 8 ghosts per pixel for fuel safety. Default 5. |
| negative_ghosts | float | 0.5 | 0..1 | Fraction of ghost copies that are negative (subtracted/inverted) on average. 0 = positive ghosts only, 1 = all negative. Default 0.5. |
| spacing | float | 0.2 | 0..2 | Fraction of image width over which ghost images are spread out. Default 0.2. |
| vary_position | float | 0.3 | 0..1 | Regularity of ghost spacing: 0 = evenly spaced ghosts, 1 = random positions/sides. Default 0.3. |
| shift | float | 0.5 | -1..1 | Shifts all ghost copies left or right together (fraction of width) without moving the main image. Default 0.5. |
| blur | float | 0 | 0..100 | Softens ghost copies only with a 2-tap diagonal box of this pixel radius; main image and other artifacts stay sharp. 0 disables. Default 0. |
| h_frequency | float | 1.25 | 0..50 | Vertical frequency of horizontal-hold waves in cycles per frame height. Default 1.25. |
| h_time_vary | float | 0.5 | 0..10 | Modulates amplitude of horizontal-hold waves over time so some frames shift more and others less. Default 0.5. |
| h_octaves | int | 3 | 1..10 | Octaves of horizontal-hold waves for a spikier look; shader caps summed octaves at 4 for fuel safety. Default 3. |
| border_width | float | 0.05 | 0..1 | Width (fraction of frame width) of the dark TV border visible when horizontal hold shifts the image beyond the frame. 0 disables border visibility (outside = black). Default 0.05. |
| v_frequency | float | 2 | 0..50 | Frequency of vertical hold roll/jump modulation. Default 2. |
| v_speed | float | 2 | 0..50 | Average speed of vertical hold rolling over time. Default 2. |
| v_random | float | 0.1 | 0..10 | Adds smooth randomness to the vertical roll phase; 0 = smooth rolling, larger = jittery. Default 0.1. |
| border_height | float | 0.1 | 0..1 | Height (fraction of frame height) of the vertical blanking border visible when vertical hold shifts the image beyond the frame. Default 0.1. |
| border_data | float | 1 | 0..10 | Brightness of dots and lines shown inside exposed vertical/horizontal blanking borders. Default 1. |
| bar_roll_speed | float | 0.5 | -10..10 | Speed the hum bars roll vertically; negative rolls downward. Default 0.5. |
| bar_sharpness | float | 0.5 | 0.1..10 | Sharpness of the main bar edges (larger = crisper). 0 disables main bars so only small bars remain. Default 0.5. |
| bar_frequency | float | 1 | 0.1..50 | Vertical frequency of the main bars; higher gives more, thinner bars. Default 1. |
| bar1_width | float | 0.35 | 0..1 | Fraction of each main-bar period that is light; the rest is dark. Default 0.35. |
| bar2_rel_frequency | float | 6 | 1..50 | Relative frequency of the smaller interfering bars compared with the main bars. Default 6. |
| bar2_sharpness | float | 0.5 | 0.01..10 | Sharpness of the small bar edges; 0 disables the small bars. Default 0.5. |
| color_frequency | float | 10 | 1..40 | Spatial frequency of the rolling color stripes. Default 10. |
| color_angle | float | 160 | -360..360 | Angle of the color stripes in degrees. Default 160. |
| roll_speed | float | 3 | 0..100 | How fast the color stripes roll over time. Default 3. |
| fast_forward_amount | float | 0 | 0..10 | Amount of VCR fast-forward look: torn bars of horizontally shifted picture and noise across the screen. 0 disables. Default 0. |
| band_frequency | float | 4 | 0..100 | Number of fast-forward tear bands across the frame. Default 4. |
| band_shift | float | 0.1 | 0..100 | Shifts fast-forward bands up or down. Default 0.1. |
| band_height | float | 0.16 | 0..1 | Fraction of bands that are active tears; 0 disables tearing, 1 tears every band. Default 0.16. |
| tape_dropout_brightness | float | 0 | 0..10 | Brightness of VCR tape dropouts: bright horizontal segments on selected scanlines and frames. 0 disables. Default 0. |
| dropout_length | float | 0.25 | 0..1 | Average length of each bright dropout segment as a fraction of frame width. Default 0.25. |
| dropout_gap_length | float | 0.2 | 0..2 | Average gap between dropout segments as a fraction of frame width. Default 0.2. |
| dropout_y_frequency | float | 5 | 0..50 | Vertical frequency of dropout scanline bands: low = few large bands, high = many small bands. Default 5. |
| dropout_y_threshold | float | 0.75 | 0..1 | Higher values cover more scanlines with dropouts on active frames; lower covers less. Default 0.75. |
| dropouts_always | float | 1 | 0..1 | Fraction of frames on which dropouts can appear: 0 = never, 1 = every frame. Default 1. |
| scanlines | float | 0.1 | 0..10 | Intensity of visible CRT scan lines. 0 disables. Width follows TV Pixels and Scanlines Rel Freq. Default 0.1. |
| scanlines_rel_frequency | float | 1 | 0..20 | Relative frequency of scan lines: higher gives more, thinner lines. Default 1. |
| vignette_darkness | float | 0 | 0..1 | Corner/side darkening amount. 0 = none, 1 = maximum darkening. Default 0. |
| vignette_radius | float | 1 | 0..5 | Normalized distance from center where vignetting begins. Default 1. |
| vignette_edge_softness | float | 0.5 | 0..5 | Width of the vignette's soft edge; larger values soften the transition. Default 0.5. |
| vignette_rel_height | float | 0.75 | 0.1..5 | Vertical aspect factor of the vignette ellipse (smaller compresses the ellipse vertically). Default 0.75. |
| orthicon | float | 0 | 0..10 | Dark halo around bright areas to simulate a 1950s orthicon TV camera; most useful in Mono mode. 0 disables (and skips neighbor taps). Default 0. |
| threshold | float | 0.7 | 0..2 | Source luminance above which neighboring pixels produce darkening halos. 0.9 = only brightest spots, 0 = all non-black areas. Default 0.7. |
| darks_width | float | 0.2 | 0..5 | Scales the distance of the 4 cardinal neighbor taps used for the orthicon dark halo (fraction of min(W,H) × 0.05 × Darks Width). Default 0.2. |
| hue_shift | float | 0 | -360..360 | Rotates color hues by this many degrees around the neutral axis. Default 0. |
| saturation | float | 1 | 0..10 | Scales color saturation around Rec.709 luma: 0 = monochrome, 1 = unchanged, >1 more intense. Default 1. |
| scale_lights | float | 1 | 0..10 | Scales the graded result by this gray value. Default 1. |
| offset_darks | float | 0 | -8..2 | Adds this gray value to the result (subtracts if negative), lifting or crushing darks. Default 0. |
| tint_lights | color | "#ffffff" | "#ffffff" | Per-channel color multiplier tinting the lighter regions. Default white (no tint). |
| tint_darks | color | "#000000" | "#000000" | Per-channel color added to darker regions, weighted by (1 - luma). Default black (no tint). |
| turn_off | float | 0 | 0..1 | Animate 0 to 1 to simulate a CRT TV turning off: the image collapses to a bright line then a center dot, whitening and flashing near the end. Above 0 this clean-room branch overrides the other TV artifacts. Default 0. |
| flare_width | float | 1 | 0..10 | Width of the flash/halo near the end of the turn-off sequence. 0 removes the wide halo (core dot remains tiny). Default 1. |
| flare_brightness | float | 2 | 0..20 | Brightness of the turn-off flash and center dot. Default 2. |
| fade_out_time | float | 0.7 | 0..1 | Length of the fade to black during Turn Off: 1 = smooth gradual fade across the whole sequence; smaller = fade starts later and quicker; 0 = cut to black at Turn Off 1. Default 0.7. |
| fisheye | float | 0 | -2..2 | Positive values expand the center like a fisheye lens (old rounded-TV look), negative values pinch it. Clean-room mapped as radial source scale 1 - 0.45*fisheye*r² (clamped ±0.9). Default 0. |
| mask_use | enum | "Luma" | Luma, Alpha | How the optional mask input becomes monochrome: Luma = Rec.709 luminance of straight RGB; Alpha = alpha channel only. Ignored when no mask is supplied. Default Luma. |
| blur_mask | float | 0.05 | 0..200 | Softens the optional mask with a 4-tap box at (+-r, +-r) before use. Only affects renders that supply a mask input. Default 0.05. |
| invert_mask | bool | false | false | Inverts the mask so the effect applies to black mask areas and original source is kept in white areas. Ignored when no mask is supplied. |

## Presets

- `classic_broadcast`: Documented defaults: reception master 0.4 with light static, interference, ghosts, hold wobble, hum bars, scanlines 0.1 and color stripes.
- `clean_signal`: Bypass-like clean signal: Reception Master 0, no scanlines, vignette, fisheye, turn-off, dropouts or fast-forward.
- `mono_vintage`: Black-and-white 1950s TV: Mono mode, stronger reception artifacts, heavy scanlines, vignette and orthicon halos.
- `static_storm`: Heavy static and interference storm with fast jitter, strong hum bars and horizontal tearing.
- `vhs_tracking`: VHS tracking problems: strong horizontal/vertical hold, hum bars, tape dropouts and a touch of fast-forward tearing.
- `ghost_echo`: Strong multipath ghosting: 8 ghosts with mixed polarity, wide spacing, position variation and ghost-only blur.
- `fast_forward_torn`: VCR fast-forward with many torn bands and noise, plus dropouts and mild reception faults.
- `crt_turn_off`: CRT power-off at mid-collapse with bright flash parameters ready to animate Turn Off 0 to 1.
- `fisheye_old_tv`: Old rounded-tube look: fisheye expansion, vignette, color stripes and subtle scanlines.
- `masked_damage`: TV damage applied only through a blurred Luma mask (supply --effect-input mask=matte.png).

## Inputs

- `source` (implicit): RGBA8 premultiplied frame.
- `mask` (optional, `role: matte`): white = damaged result, black = original source. `mask_use`, `blur_mask`, `invert_mask`.

## Clean-room approximations, caps and omissions

- Vendor internals are undocumented. Every formula above (sine-octave hold, roll phase, pulse bars, hash-grid static/interference, ghost placement, fast-forward bands, segment dropouts, orthicon halo, turn-off geometry and flash, color-stripe sines) is a clean-room approximation built only from behavior, controls, defaults and ranges in public documentation.
- **Fuel caps:** `num_ghosts` is documented 0..30 but evaluated up to 8; `h_octaves` documented 1..10 but summed up to 4; scanlines/stripes static cells are hashes without extra buffer passes. Presets stay within these caps.
- `Downsample` snaps source sampling to TV pixel cell centers rather than resizing the output buffer (output dimensions stay `same`). `Tape Dropout Brightness` dropouts are white horizontal segments; the separate black/white streak-head model of related Sapphire tape effects is not present here (TVDamage's own table lists only Tape Dropout Brightness).
- `Turn Off` overrides regular TV artifacts (it is an independent terminal branch) and uses a clean-room collapse + whiteout + fade + flare formula. `fisheye` maps as a radial scale with clamp ±0.9.
- Orthicon uses 4 neighbor taps (not a full blur) to keep fuel bounded. Ghost blur is a 2-tap diagonal box. Mask blur is a 4-tap box.
- No Mocha, host preset browser, or After Effects widgets exist in NinoCut. Presets here are clean-room NinoCut presets, not Boris FX presets.
- `offset_darks` is bounded -8..2, `saturation` 0..10, `hue_shift` ±360; docs say "any" for some controls and clean-room slider caps are used.

## Fuel

Single shader pass. Clean/baseline path: 4 source reads + up to 8 ghosts × 4 reads (default 5 ghosts) = ~24 reads/pixel; Turn Off branch: 4 reads + math. Optional branches: ghost blur doubles ghost reads, orthicon +12 reads, mask +4..20 reads, no buffers/state. Worst case ~100 reads/pixel, far below the SDK 1.8.0 per-call budget `min(2,000,000,000, 200,000,000 + width·height·1024)`; 64x64 and HD renders are safe.
