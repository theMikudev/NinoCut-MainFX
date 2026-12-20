# ParallaxStrips

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_parallaxstrips`. Clean-room remake of Boris FX Sapphire 2027 "ParallaxStrips" (`S_ParallaxStrips`, Warps & Shake / Distort) from public documentation; no vendor source was copied. Output is premultiplied `rgba8`, same dimensions.

## Documented behavior

Applies a collection of 3D refracting glass strips that break up the image. The image is shifted within each strip along the strip angle, strips move over time along the same angle, and they gradually fade in/out so the transition to the source is seamless.

- **Mode** Automatic (strips move with clip time; Manual Amount ignored) or Manual (Manual Amount controls evolution; with Fade:End 1 = starting position/strongest shift, 0 = original source; Fade:Start reverses).
- **N Strips** (1..1000, default 50), **Size** (image widths, 0.35), **Rel Height** (relative to width, 0.3), **Size Vary** X/Y [0.1,0.1].
- **Angle** (default 0 = horizontal), **Depth** (default 2; frontmost strips larger and faster), **Strip Speed** (0.4), **Strip Speed Vary**, **Shift Amount** (0.6), **Shift Vary**, **All Strips Shift**, **Z Dist** (1).
- **Show**: Result, Strips Over Source, Strips Over Black (gray rectangles with depth brightness).
- **Slow Fade** (0.9), **Full Height** (off), **Fade** Start/End, **Wrap** No/Tile/Reflect (Reflect), **Seed** (0.123), **Flip Tiles** (off).
- **Mask Use** Luma/Alpha, **Blur Mask** (0.05), **Invert Mask**; the Mask interpolates between result (white) and Source (black).

## Clean-room math (approximations documented)

- Work is done in coordinates rotated by -Angle around the frame center, in pixels; All Strips Shift is applied in screen pixels (frame-width units). Each strip `id` gets deterministic attributes from `hash1(id*const + seed*const + k)`: depth fraction h0, size variation X/Y (h1,h2), speed variation (h3), shift variation (h4), base center along the major axis (h5), base center across (h6).
- Depth factor `df = max(1 + h0*(Depth-1), 0.02)`: Depth 2 gives 1..2x, Depth 1 flat, Depth 0 down to 0.02x. Strip half-width `hw = max(0.5*Size*width*df*sizeVarX, 0.5)`; half-height `hh = Full Height ? frame diagonal : max(hw*Rel Height*sizeVarY, 0.5)`.
- Major-axis center wraps through a span of `width + 2*hw`: `cu = mod(h5*spanU + width*drive*Strip Speed*df*speedVar, spanU) - width/2 - hw`. Drive = `time` in Automatic, `(1 - Manual Amount)*2` in Manual. Minor-axis centers are random across the frame plus strip height.
- Fade strength: `t = 1 - clamp(time/duration)` in Automatic with Fade:End (time/duration with Fade:Start); Manual uses Manual Amount (1-amt for Fade:Start). `strength = clamp(t,0,1)^(1 + Slow Fade)`, so 0 = linear. Full coverage is not guaranteed (no Ensure Full Coverage button).
- The frontmost covering strip (largest depth factor `df`) is selected by rectangle containment only; no source sampling happens in the strip loop. Refraction shift along the major axis = `Shift Amount * width * strength * shiftVar * df`, softened by a rectangular edge fade (`smoothstep` over the outer 12% of the smaller strip half-dimension, capped at 24 px). Source sample = pixel minus shift along the strip direction, then Z Dist zoom about the frame center (inverse scale), then wrap.
- **Show debug modes**: covered strip = opaque gray `clamp(0.2 + 0.4*df, 0.1, 1)`; uncovered = source (Strips Over Source) or opaque black (Strips Over Black). Uncovered debug source is not Z Dist zoomed.
- **Flip Tiles** only acts with Wrap Tile: alternate tile rows are vertically mirrored manually while horizontal repeat is native. Reflect already mirrors natively. With No wrap, out-of-bounds samples are transparent black.
- **Mask/Matte** is gated by `input_available("matte")`: missing input leaves the result untouched. Blur Mask is a fixed 5-tap cross Gaussian approximation (sigma = Blur Mask * 0.5 * min(width,height)); Luma = Rec.709.
- Not implemented: Mocha suite, Ensure Full Coverage button, AE widgets.

## Parameters

| Name | Type | Default | Range | Description |
| --- | --- | --- | --- | --- |
| mode | enum | "Automatic" | Automatic, Manual | Automatic evolves with clip time; Manual uses Manual Amount. |
| manual_amount | float | 1 | 0..8 | Manual evolution strength (0..1 drives fade; clamped in shader). |
| n_strips | int | 50 | 1..1000 | Number of strips (shader tests at most 24 stratified candidates per pixel). |
| size | float | 0.35 | 0..4 | Strip size in image widths. |
| rel_height | float | 0.3 | 0.001..64 | Strip height relative to width. |
| size_vary | vec2 | [0.1,0.1] | 0..1 each | Random per-strip size variation. |
| angle | float | 0 | -360..360 deg | Strip angle; 0 = horizontal. |
| depth | float | 2 | 0..8 | Depth gain for size and movement. |
| strip_speed | float | 0.4 | -8..8 | Speed of strips along their major axis. |
| strip_speed_vary | float | 0 | 0..4 | Random per-strip speed variation. |
| shift_amount | float | 0.6 | -4..4 | Image shift inside strips, in image widths. |
| shift_vary | float | 0 | 0..4 | Random per-strip shift variation. |
| all_strips_shift | vec2 | [0,0] | frame-width offset | Moves all strips on screen. |
| z_dist | float | 1 | 0.001..64 | Zooms the source before applying strips (>1 zoom out). |
| show | enum | "Result" | Result, Strips Over Source, Strips Over Black | Result or gray-rectangle debug views. |
| slow_fade | float | 0.9 | 0..2 | Fade curve exponent offset (0 = linear). |
| full_height | bool | false | bool | Make strips full frame height, ignoring Rel Height. |
| fade | enum | "End" | Start, End | Fade in at start or out at end. |
| wrap | enum | "Reflect" | No, Tile, Reflect | Access outside the source. |
| seed | float | 0.123 | 0..100000 | Random seed. |
| flip_tiles | bool | false | bool | Vertically flip alternate tile rows when Wrap = Tile. |
| mask_use | enum | "Luma" | Luma, Alpha | Mask channel interpretation. |
| blur_mask | float | 0.05 | 0..8 | Mask blur (5-tap cross approximation). |
| invert_mask | bool | false | bool | Invert the mask. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| matte | matte | no | Optional Mask (`--effect-input matte=<image>`): white uses the strip result, black uses the Source. Ignored when not supplied. |

## Presets

| Preset | Description | Parameters |
| --- | --- | --- |
| default_parallax | Documented defaults. | {} |
| full_height_slide | Full-height sliding bars, 90% shift. | full_height=true, size=0.25, rel_height=1, shift_amount=0.9, n_strips=36 |
| manual_mid | Manual evolution at 60%, 30 strips, Fade:End. | mode="Manual", manual_amount=0.6, fade="End", n_strips=30 |
| manual_fade_in | Manual Fade:Start at 30% with nearly linear fade. | mode="Manual", manual_amount=0.3, fade="Start", slow_fade=0.2 |
| debug_strips | Gray strips over source debug view. | show="Strips Over Source", n_strips=20, size=0.3 |
| angled_glass | 25 degree strips, stronger shift, Reflect. | angle=25, size=0.4, rel_height=0.25, shift_amount=0.8, wrap="Reflect" |
| tile_flip | Tiled source with vertically flipped rows. | wrap="Tile", flip_tiles=true, n_strips=40 |

## Fuel limits and approximations

- **Candidate cap**: the strip search loop is strictly capped at **24 candidates per pixel**. For N Strips <= 24 every strip is tested. For larger N (default 50, max 1000) candidate `i` maps to strip id `floor(i*N/24)`, a deterministic stratified subset; the extra strips are not evaluated. This keeps the per-pixel loop constant-bounded independent of N Strips for HD safety.
- **One source sample per pixel** (nearest, filter 0) for Result; no per-strip source sampling. Neutral early-out when no strip covers the pixel, fade strength is 0, or Shift Amount is 0 (source preserved, Z Dist still applied).
- Optional matte adds 1 sample (Blur Mask ~0) or at most 5 nearest mask taps plus 4 source samples for the mix only when a matte input is connected.
- Approximations: 2D rectangles with soft depth-sorted overlap instead of raytraced 3D glass refraction; no Fresnel/reflection shading; edge fade is a simple smoothstep; N>24 stratified subset.
