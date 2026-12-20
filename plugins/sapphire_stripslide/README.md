# StripSlide

Clean-room NinoCut MainFX v3 effect `com.themikudev.mainfx.sapphire_stripslide` - a single-shader remake of the documented Boris FX Sapphire 2027 **StripSlide** effect (Other Stylize), implemented from public documentation summaries and parameter descriptions only. No vendor code, binaries or presets were used.

- Plugin id: `com.themikudev.mainfx.sapphire_stripslide`
- Output: `rgba8`, dimensions `same`
- Inputs: implicit `source` and optional `background` (`--effect-input background=<png>`); missing background is transparent black.

## Behavior

Divides the clip into strips and slides those strips off-screen one at a time. As they depart, the Background becomes visible. Amount 0 shows the full Source; Amount 1 shows only Background. Speed and Slow Start shape the per-strip motion; Order selects which strips leave first; Strip Angle rotates both the strip divisions and slide direction; Randomize Size and Seed vary strip widths and Random order.

### Clean-room math (exact for this plugin)

1. **Rotated coordinates.** Center `c = ((W-1)/2, (H-1)/2)`, `θ = strip_angle·π/180`, `u = (x-cx)cosθ + (y-cy)sinθ` (along travel) and `v = -(x-cx)sinθ + (y-cy)cosθ` (across strips). At 0 the strips are horizontal bands that slide to the right; at 90 they are vertical bands sliding along the rotated axis.
2. **Strip layout.** Let `s = clamp(strip_size, 0.01, 1)`, `r = clamp(randomize_size, 0, 1)`, `z = v/H + 0.5 + strip_shift·s` (H = frame height). Nominal cell `n0 = floor(z/s)`, boundaries `b_n = n·s + (hash1(n·12.9898 + seed·17) - 0.5)·2·r·0.42·s`. The strip index is `n0`, corrected to `n0-1` when `z < b_n0` or `n0+1` when `z >= b_n0+1`. With randomize 0 boundaries are exactly uniform strips; otherwise widths vary deterministically with Seed. Visual strip center coordinate `sn = (n+0.5)·s - strip_shift·s`.
3. **Order rank (0..1, lower departs earlier).** Top Down: `clamp(sn,0,1)`. Bottom Up: `1 - clamp(sn,0,1)`. Center Out: `clamp(|sn-0.5|·2,0,1)` (outward from center). Edges In: `1 - clamp(|sn-0.5|·2,0,1)`. Random: `hash1(n·7.31 + seed·17·3.1 + 0.37)`.
4. **Timing and easing.** `D = clamp(1/(1 + 0.12·speed), 0.05, 1)` is the fraction of the Amount timeline each strip spends sliding; strip start is `rank·(1-D)`; `p = clamp((Amount - rank·(1-D))/D, 0, 1)`. Slow Start blends linear and quadratic acceleration: `pe = p·mix(1, p, slow_start)`. Travel distance is `pe·span`, `span = |W cosθ| + |H sinθ| + strip_size·H + 4` pixels, enough for every strip to clear the frame at Amount 1. Low Speed gives long overlapping slides (wave/ripple); high Speed gives short, separated slides.
5. **Source lookup and motion blur.** For shutter fraction `f` in [0,1], the strip position along u is `u_src = u - pe·span + B·f`, converted back to frame pixels `(cx + u_src cosθ - v sinθ, cy + u_src sinθ + v cosθ)`. `B = min(motion_blur,20)·0.04·span` is the trailing shutter distance. Taps = 4 (equal weights, averaged) when `B > 0.25` px and the strip is currently moving, otherwise 1 tap.
6. **Leaving the frame.** A tap whose unshifted source coordinate lies outside `[0,W-1]×[0,H-1]` is uncovered (strip has left the frame) and reveals Background. Slid-off strips never wrap back into frame.
7. **Crop and Wrap.** Crop Left/Right/Top/Bottom (each clamped to ≤49% of its axis) define a rectangular input region `[x0,x1]×[y0,y1]`. Points inside the frame but outside that rectangle use Wrap: `No` = uncovered (Background/transparent), `Tile` = repeat the crop region, `Reflect` = mirror-tile the crop region.
8. **Compositing and Opacity.**
   - `Normal`: premultiplied source is unpremultiplied per tap and accumulated as straight·alpha; result is strip source over Background: `outA = sa + ba·(1-sa)`, `outRGB = srcPM + bgStraight·ba·(1-sa)` (premultiplied output).
   - `All Opaque`: stored RGB treated as opaque; uncovered area = Background stored RGB; alpha = 1.
   - `As Premult`: stored premultiplied strip RGB/alpha and stored Background RGB are composited directly with coverage; alpha = `mix(bgA, srcA, coverage)`.
   Background unavailable reads as transparent black, so uncovered pixels are transparent (or black in All Opaque).

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| amount | float | 0.5 | 0..1 | Progress of the slide effect. At 0 the source is fully visible; at 1 every strip has slid completely off-screen and only the Background (or transparent) remains. |
| motion_blur | float | 0.3 | 0..20 | Motion blur along each strip's travel direction: 4 capped taps average the strip over a trailing shutter distance up to ~0.8 x frame width. 0 disables multi-tap blur. |
| strip_size | float | 0.1 | 0.01..1 | Nominal strip width as a fraction of the frame reference span (0.1 = ten strips across the frame). Animating it changes strip layout and timing; keep static while animating Amount. |
| randomize_size | float | 0 | 0..1 | Makes strips larger and smaller at random: each boundary jitters by up to ±0.42 x strip_size x randomize_size using a repeatable hash of strip index and Seed. 0 = uniform strips. |
| strip_angle | float | 0 | -360..360 | Angle in degrees along which strips are divided and slide. 0 = horizontal strips sliding right; 90 = vertical strips sliding with the rotated axis. |
| strip_shift | float | 0 | -100..100 | Shifts strip boundaries along the across-strip axis, in strip widths (1.0 moves boundaries by one full strip). Animating is not recommended. |
| speed | float | 10 | 1..1000 | Speed of each strip and delay between strips. Higher = shorter, more separated slides; low values (1..3) overlap many strips into a wave/ripple. Clean-room timing: duration = 1/(1+0.12*Speed) of the Amount timeline. |
| slow_start | float | 1 | 0..1 | Acceleration easing per strip. 0 = strip starts at full speed (linear); 1 = quadratic slow start that accelerates to full speed. Values blend between linear and quadratic. |
| order | enum | "Top Down" | Top Down, Bottom Up, Random, Center Out, Edges In | Order in which strips slide off-screen. Top Down: from top to bottom. Bottom Up: bottom to top. Random: hashed by Seed. Center Out: outward from the center. Edges In: inward from the edges. |
| seed | float | 0.123 | 0..1000 | Seed for repeatable randomized strip sizes and Random order. Different seeds give different layouts; the same seed always repeats. Default 0.123. |
| opacity | enum | "Normal" | All Opaque, Normal, As Premult | Alpha handling. Normal: premultiplied source over premultiplied Background with straight processing; alpha composited normally. All Opaque: ignore alpha, treat stored RGB as opaque, output alpha 1. As Premult: process stored premultiplied RGB/alpha directly over Background. |
| crop_top | float | 0 | 0..8192 | Removes this many pixels from the top of the input region. Borders exposed by cropping are transparent with Wrap=No, or filled by tiling/reflecting the remaining crop with Wrap=Tile/Reflect. |
| crop_bottom | float | 0 | 0..8192 | Removes this many pixels from the bottom of the input region. |
| crop_left | float | 0 | 0..8192 | Removes this many pixels from the left of the input region. |
| crop_right | float | 0 | 0..8192 | Removes this many pixels from the right of the input region. |
| wrap | enum | "No" | No, Tile, Reflect | How exposed borders of the cropped input are filled. No: transparent (Background is revealed). Tile: repeats the remaining crop. Reflect: mirrors the remaining crop. Slid-off strips always leave the frame and reveal Background. |

## Presets

- `classic_slide`: Documented defaults: 50% progress, Top Down, strip size 0.1, speed 10, slow start 1, motion blur 0.3.
- `smooth_wave`: Low speed with many overlapping strips in a smooth ripple; strong slow start and extra motion blur.
- `fast_clean`: High speed, crisp separated strips and minimal motion blur.
- `center_burst`: Center Out order with tilted strips and randomized widths.
- `random_shuffle`: Random order with strongly varied strip sizes and reverse tilt.
- `edges_in_vertical`: Vertical strips closing in from the edges with Bottom Up/Edges In order.
- `bottom_up_slow`: Slow bottom-to-top fade-out with wide strips.
- `crop_wrap_tile`: Tiled cropped input with 10% borders removed on every side.

## Inputs

- `source` (implicit): RGBA8 premultiplied frame, divided into strips.
- `background` (optional, `role: background`): clip revealed as strips slide away. Supply with `--effect-input background=bg.png`. Absent = transparent black.

## Clean-room approximations and notes

- The vendor does not publish strip-index, timing, easing or ordering formulas. The hash-jittered strip boundaries, `D = 1/(1+0.12·Speed)` duration, quadratic slow-start blend, 4-tap trailing shutter and rank functions above are clean-room choices that satisfy the documented behavior and defaults.
- Strip Shift is interpreted in strip widths; Strip Angle 0 slides toward the right (positive image x), rotating with the angle. Randomize Size is floored at zero (cannot shrink strips below 16% of Strip Size).
- Crop is implemented as a source-region mask/wrap on the input coordinate rather than a separate compositing stage; borders are limited to 49% per side.
- Mocha, host preset browser and After Effects widgets are not implemented. Presets are clean-room NinoCut presets.

## Fuel

Single shader pass, 1 loop of at most 4 taps (motion blur). Each tap performs at most 4 bilinear source reads; the optional Background adds 4 reads per pixel. At defaults 0.3 blur the loop runs 4 taps only during active motion, so worst case is ~20 channel reads per pixel, far below the SDK 1.8.0 budget `min(2e9, 2e8 + width·height·1024)`. Safe for 64x64 and HD frames.
