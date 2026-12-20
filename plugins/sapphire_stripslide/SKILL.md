---
name: mainfx-sapphire-stripslide
description: mainfx-sapphire-stripslide usage notes for the NinoCut MainFX suite.
---

# StripSlide

Clean-room NinoCut effect `com.themikudev.mainfx.sapphire_stripslide` divides the source into rotated strips that slide off one at a time, revealing an optional Background clip. Animate `amount` from 0 to 1 for a transition; add `--effect-input background=bg.png` for the revealed clip (transparent if absent).

## Key controls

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

## Usage

- Default: `--effect-plugin com.themikudev.mainfx.sapphire_stripslide --effect-preset classic_slide`
- With a background: add `--effect-input background=bg.png` (role background, optional).
- Animate `amount` (0 = full source, 1 = full background). Keep `strip_size`, `strip_angle`, `strip_shift`, `speed`, `seed`, `order` static during a shot; animate only `amount` (and optionally `motion_blur`).
- Orders: `Top Down`, `Bottom Up`, `Center Out`, `Edges In`, `Random` (seeded). Strip Angle 0 = horizontal strips sliding right; 90 = vertical rotated axis.
- Crop + Wrap: remove borders with `crop_top/bottom/left/right` (px). `wrap` No = Background/transparent border, Tile = repeat crop, Reflect = mirror crop. Slid-off strips always reveal Background.
- Opacity: `Normal` (premultiplied over Background), `All Opaque` (alpha 1), `As Premult` (stored premultiplied RGBA composited directly).

## Clean-room notes

Hash-jittered strip boundaries, timing `D=1/(1+0.12*speed)`, quadratic `slow_start` blend, 4-tap motion blur, crop-region wrap and rank functions are clean-room approximations (see README). Output RGBA8, same dimensions. Single pass, ≤4 taps × 4 reads + 4 background reads; fuel is low and 64x64-safe.
