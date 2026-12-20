---
name: mainfx-sapphire-tvdamage
description: mainfx-sapphire-tvdamage usage notes for the NinoCut MainFX suite.
---

# TVDamage

Clean-room NinoCut effect `com.themikudev.mainfx.sapphire_tvdamage` emulates TV reception faults, VCR damage and CRT hardware problems in one pass: static, interference dots, ghosts, horizontal/vertical hold, hum bars, color stripes, fast-forward tearing, tape dropouts, scanlines, vignette, orthicon halos, color correction, fisheye and a CRT turn-off animation.

## When to use

- Retro broadcast / CRT / VHS / camcorder-damage looks on footage, titles and UI.
- Quick clean bypass: preset `clean_signal` (Reception Master 0, artifacts off; set `downsample` false for pixel-exact source passthrough at CC defaults).
- Mono 1950s TV: preset `mono_vintage` or `mode` = TVDamage Mono.
- VCR fast-forward / tracking / dropouts: presets `vhs_tracking`, `fast_forward_torn`.
- Multipath echo: preset `ghost_echo`.
- CRT power-off: animate `turn_off` 0→1 (branch overrides other artifacts); tune `flare_width`, `flare_brightness`, `fade_out_time`.
- Masked damage: `--effect-input mask=<png>` (white = damaged, black = original source).

## Key groups and controls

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

## Examples

- Default broadcast wear: `--effect-plugin com.themikudev.mainfx.sapphire_tvdamage --effect-preset classic_broadcast`
- Static storm: `static_storm`; VHS tracking: `vhs_tracking`; fast-forward: `fast_forward_torn`
- Ghosts: `ghost_echo`; monochrome: `mono_vintage`; old tube: `fisheye_old_tv`
- CRT off: `crt_turn_off` or keyframe `turn_off` from 0 to 1
- Masked: `--effect-input mask=matte.png` with `mask_use` Luma/Alpha, `blur_mask`, `invert_mask`

## Notes and clean-room approximations

- `reception_master` scales interference, ghosts, horizontal/vertical hold, bars and color stripes; static is scaled by it too. Set it to 0 with artifact amps 0 for a clean image.
- Caps: ghosts evaluated up to 8 (param allows 0..30), hold octaves summed up to 4 (param 1..10), orthicon uses 4 cardinal taps, ghost blur 2-tap box, mask blur 4-tap box.
- `turn_off > 0` uses the dedicated collapse/whiteout/flash branch and skips regular artifacts; alpha 1 there.
- `downsample` snaps source sampling to the TV pixel grid without changing output dimensions (RGBA8, same).
- Formulas for hold waves, roll, static, interference, ghosts, hum bars, color stripes, fast-forward bands, dropouts, orthicon, vignette, CC, fisheye and turn-off are clean-room approximations from public docs (see README). Mocha/host widgets are not implemented.
- Fuel: one pass; baseline ~24 reads/pixel (4 + 5 ghosts×4), worst optional branches ~100 reads/pixel; under the 200M/frame SDK 1.8.0 budget; 64x64-safe.
