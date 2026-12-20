# BCC+ Film Roll

NinoCut MainFX effect `com.themikudev.mainfx.bcc_film_roll` - a clean-room remake of the Boris FX Continuum 2027 **BCC+ Film Roll** (BCC Transitions), implemented only from public control descriptions in `research/parts/third_continuum.md`. No Boris FX source code, binaries or presets were used. Boris FX and Continuum are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.

Source is the outgoing clip; the required input **`to`** is the incoming clip. Output is premultiplied RGBA8 at source dimensions.

## Behavior

1. **Exact endpoints.** `completion <= 0` returns source; `completion >= 100` returns `to`. Both early-outs bypass all passes, grunge, glow and grading.
2. **Pass `fr_mix` (rgba32f).** Timed underlying dissolve: `d = clamp(0.5 + (t-0.5)/max(dissolve_duration/100, 0.0001), 0, 1)`.
3. **Pass `fr_blur` (rgba32f).** Bounded 9-tap cross film blur of `fr_mix`: vertical radius `min(0.035*blur%*height, 12%)`, horizontal radius = vertical x `perpendicular_blur%` (aspect-scaled by width/height). Blur Quality selects the tap weights: **Box** 5-tap (1,1,0), **Pyramid** 2-2-1, **Pyramid Smoother** 4-2-1, **Gaussian** 0.30/0.13/0.045. Edge Mode: Transparent skips out-of-frame taps, Repeat clamps, Reflect mirrors. With Blur 0 all taps collapse to the center pixel.
4. **Passes `fr_glow` and `fr_glow2` (rgba32f).** Extract the primary and secondary glow sources from `fr_blur`: unpremultiply, apply each glow's Desaturation toward luma, threshold luma per RGB channel with `smoothstep(thr + Threshold Color_c, thr + Threshold Color_c + 0.25, luma)`, and apply the shared Glow From Alpha mode (Color, Alpha, Color and Alpha). RGB stores thresholded color, alpha stores the max matte.
5. **Envelope.** Eased progress `u` (Ease In, Ease Out, smoothstep Ease Mid) gives `env = (4u(1-u))^(1+Ease Mid)`, zero at both ends and peaking mid-transition. Film Roll's grunge, glow, vignette, grain, flicker and grade amplitudes are all scaled by `env`, so the film-roll look automatically rises and falls over the transition and endpoints stay clean.
6. **Gate Weave.** Deterministic `noise1(time * weave_speed * 1.7)` drives horizontal/vertical offsets of `fr_blur` reads (100 = 2% of the frame dimension); Amount Gang makes Y follow X. Edge Mode: Transparent (zero outside), Repeat (clamp), Reflect (mirror). Auto-scale is always effectively on; the toggle is kept for preset compatibility.
7. **Film Glow (Primary + Secondary).**
   - *Primary*: bounded 3x3 taps on `fr_glow` (weights 4/2/1 over 16), radius Glow Radius x X/Y x `env`, optional RGB Independent Glows scaling via Red/Green/Blue Scale; Glow Color and Glow Intensity x `env`. Edge Handling shares Transparent/Repeat/Reflect (max 27 pass reads).
   - *Secondary*: bounded 5-tap cross on `fr_glow2` (weights 2-1-1-1-1 over 6) with its own intensity (or linked to Glow Intensity), color, radius X/Y, desaturation, threshold and under-source weight (15 pass reads).
   - *Composite*: Glow Apply Mode Screen (default), Add, Lighten or Overlay; Glow Under Source / Secondary Glow Under Source blend between glow-over and glow-under (glow added beneath the image using source alpha); Glow Boost Alpha raises alpha of non-opaque pixels. Pre/Post selects whether both glows are applied before or after Film Grunge.
8. **Film Grunge (direct procedural, no sprites).** Randomize seeds all groups; masks are evaluated from hashes/noise and converted into an affine color transform `Grunge(c) = c * A + B` so Pre and Post placement of the glow both work in one composite path. Each group has Opacity, Amount, Size and Type:
   - *Dirt*: jittered spots on a quantized grid; *Hair*: one line segment per grid cell; *Scratches*: vertical lines with Width, Length, Variance, noise Roughness, re-seeded every second frame; *Stains*: low-frequency FBM blotches; *Splotches*: higher-frequency FBM marks.
   - Type **Positive (Black)** multiplies color toward black; **Negative (White)** multiplies and adds `alpha * mask` (premultiplied white). All masks are scaled by `env`.
9. **Flicker, Vignette, Grain.** Flicker: deterministic per-frame exposure gain from `noise1(round(frame) * flicker_speed * 1.3)`. Vignette: colored, rotatable, aspect-adjustable shape blending square and circle by Roundness, softness falloff, optional FBM edge distortion (Distortion, Distortion Size, Randomize). Grain: hashed block grain blended toward smooth value noise by Softness (Enable, Monochrome, Size, RGB amounts, luminance Response Position/Range/Minimum).
10. **Color Correct Group.** Weighted by `env`: per-channel gains, Temperature (+/-20% R/B), Cyan/Magenta (+/-10% R/B vs G), Rec.709 saturation, hue rotation, brightness, contrast around 0.5 and gamma. View offers Output, Glow (primary+secondary), Threshold (glow matte) and Source (weaved/blurred dissolve).

### Clean-room approximations and limits

- The research notes list 105 controls in 16 groups without formulas, defaults or ranges. All kernels, procedural grunge/vignette/grain formulas, weave/flicker curves, envelope scaling, grade constants and numeric defaults/ranges are clean-room choices. Per-axis Red/Green/Blue Scale X/Y sliders are folded into the uniform Red/Green/Blue Scale multipliers; Hair uses one segment per grid cell; Stains/Splotches are FBM thresholds rather than simulated fluid marks; Dirt/Hair masks are clipped to their grid cell.
- `weave_autoscale` is accepted but always behaves as enabled. `randomize` shifts the deterministic seeds (there is no ambient randomness).
- HUD-only OSC Enable, GPU Rendering, Mocha/Pixel Chooser, Compare Mode, Mix with Original and Preserve Alpha are omitted.
- **Taps / fuel:** 4 passes + shader. `fr_mix`: 8 input reads; `fr_blur`: up to 9 taps x 4 channels = 36 pass reads (skipped for zero weights / transparent); `fr_glow`/`fr_glow2`: 4 reads each; shader: 4 weave reads + up to 27 primary glow reads + 15 secondary glow reads = 46 pass reads, plus direct procedural hashes/FBM (no sprite textures). Constant bounded loops (9 blur taps, 3x3 glow, 5 secondary taps), inside the host fuel budget (200M + 1024 per pixel, capped at 2B).

## Parameters

| Name | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- |
| completion | float | 0 | 0..100 | Main |
| randomize | float | 0 | 0..100 | Film Grunge Group |
| dirt_opacity | float | 35 | 0..100 | Dirt Group |
| dirt_amount | float | 35 | 0..100 | Dirt Group |
| dirt_size | float | 4 | 0.5..20 | Dirt Group |
| dirt_type | enum | "Positive (Black)" | Positive (Black), Negative (White) | Dirt Group |
| hair_opacity | float | 25 | 0..100 | Hair Group |
| hair_amount | float | 25 | 0..100 | Hair Group |
| hair_size | float | 4 | 0.5..20 | Hair Group |
| hair_type | enum | "Positive (Black)" | Positive (Black), Negative (White) | Hair Group |
| scratches_opacity | float | 40 | 0..100 | Scratches Group |
| scratches_amount | float | 30 | 0..100 | Scratches Group |
| scratches_width | float | 2 | 0.5..20 | Scratches Group |
| scratches_length | float | 60 | 0..100 | Scratches Group |
| scratches_variance | float | 40 | 0..100 | Scratches Group |
| scratches_roughness | float | 30 | 0..100 | Scratches Group |
| scratches_type | enum | "Negative (White)" | Positive (Black), Negative (White) | Scratches Group |
| stains_opacity | float | 25 | 0..100 | Stains Group |
| stains_amount | float | 30 | 0..100 | Stains Group |
| stains_size | float | 6 | 0.5..20 | Stains Group |
| stains_type | enum | "Positive (Black)" | Positive (Black), Negative (White) | Stains Group |
| splotches_opacity | float | 20 | 0..100 | Splotches Group |
| splotches_amount | float | 25 | 0..100 | Splotches Group |
| splotches_size | float | 5 | 0.5..20 | Splotches Group |
| splotches_type | enum | "Positive (Black)" | Positive (Black), Negative (White) | Splotches Group |
| weave_x | float | 12 | 0..100 | Gate Weave Group |
| weave_y | float | 8 | 0..100 | Gate Weave Group |
| weave_gang | bool | false | - | Gate Weave Group |
| weave_speed | float | 1 | 0.1..10 | Gate Weave Group |
| weave_autoscale | bool | true | - | Gate Weave Group |
| weave_edge_mode | enum | "Repeat" | Transparent, Repeat, Reflect | Gate Weave Group |
| flicker_amount | float | 0 | 0..100 | Flicker Group |
| flicker_speed | float | 1 | 0.1..20 | Flicker Group |
| vignette_opacity | float | 35 | 0..100 | Vignette Group |
| vignette_color | color | "#000000" | - | Vignette Group |
| vignette_position | vec2 | [0.5,0.5] | - | Vignette Group |
| vignette_roundness | float | 50 | 0..100 | Vignette Group |
| vignette_size | float | 85 | 0..200 | Vignette Group |
| aspect_ratio | float | 0 | -100..100 | Vignette Group |
| vignette_rotation | float | 0 | -180..180 | Vignette Group |
| vignette_distortion | float | 0 | 0..100 | Vignette Group |
| distortion_size | float | 50 | 0..100 | Vignette Group |
| vignette_randomize | float | 0 | 0..100 | Vignette Group |
| vignette_softness | float | 50 | 0..100 | Vignette Group |
| grain_enable | bool | true | - | Grain Group |
| grain_monochrome | bool | true | - | Grain Group |
| grain_size | float | 2 | 1..20 | Grain Group |
| red_amount | float | 35 | 0..100 | Grain Group |
| green_amount | float | 35 | 0..100 | Grain Group |
| blue_amount | float | 35 | 0..100 | Grain Group |
| grain_softness | float | 50 | 0..100 | Grain Group |
| response_position | float | 50 | 0..100 | Grain Group |
| response_range | float | 60 | 0..100 | Grain Group |
| response_minimum | float | 20 | 0..100 | Grain Group |
| pre_post | enum | "Post Film Grunge" | Pre Film Grunge, Post Film Grunge | Film Glow Group |
| view | enum | "Output" | Output, Glow, Threshold, Source | Film Glow Group |
| glow_intensity | float | 110 | 0..400 | Film Glow Group |
| glow_color | color | "#ffffff" | - | Film Glow Group |
| glow_radius | float | 24 | 1..200 | Film Glow Group |
| glow_radius_x | float | 1 | 0.1..4 | Film Glow Group |
| glow_radius_y | float | 1 | 0.1..4 | Film Glow Group |
| glow_desaturation | float | 0 | 0..100 | Film Glow Group |
| glow_threshold | float | 55 | 0..100 | Film Glow Group |
| glow_from_alpha | enum | "Color" | Color, Alpha, Color and Alpha | Film Glow Group |
| glow_boost_alpha | float | 0 | 0..100 | Film Glow Group |
| glow_under_source | float | 0 | 0..100 | Film Glow Group |
| glow_edge_handling | enum | "Repeat" | Transparent, Repeat, Reflect | Film Glow Group |
| rgb_independent | bool | false | - | Film Glow Group |
| red_scale | float | 1 | 0.25..4 | Film Glow Group |
| green_scale | float | 1 | 0.25..4 | Film Glow Group |
| blue_scale | float | 1 | 0.25..4 | Film Glow Group |
| link_secondary | bool | false | - | Secondary Glow Group |
| secondary_intensity | float | 60 | 0..400 | Secondary Glow Group |
| secondary_color | color | "#ffffff" | - | Secondary Glow Group |
| secondary_radius | float | 48 | 1..400 | Secondary Glow Group |
| secondary_radius_x | float | 1 | 0.1..4 | Secondary Glow Group |
| secondary_radius_y | float | 1 | 0.1..4 | Secondary Glow Group |
| secondary_desaturation | float | 30 | 0..100 | Secondary Glow Group |
| secondary_threshold | float | 50 | 0..100 | Secondary Glow Group |
| secondary_under_source | float | 0 | 0..100 | Secondary Glow Group |
| threshold_color | color | "#000000" | - | Extras Group |
| glow_apply_mode | enum | "Screen" | Screen, Add, Lighten, Overlay | Extras Group |
| blur_quality | enum | "Pyramid" | Box, Pyramid, Pyramid Smoother, Gaussian | Blur Group |
| blur | float | 0 | 0..100 | Blur Group |
| blur_edge_mode | enum | "Repeat" | Transparent, Repeat, Reflect | Blur Group |
| perpendicular_blur | float | 100 | 0..100 | Blur Group |
| hue | float | 0 | -180..180 | Color Correct Group |
| saturation | float | 100 | 0..400 | Color Correct Group |
| brightness | float | 0 | -100..100 | Color Correct Group |
| contrast | float | 100 | 0..400 | Color Correct Group |
| gamma | float | 1 | 0.1..4 | Color Correct Group |
| temperature | float | 0 | -100..100 | Color Correct Group |
| cyan_magenta | float | 0 | -100..100 | Color Correct Group |
| red | float | 100 | 0..400 | Color Correct Group |
| green | float | 100 | 0..400 | Color Correct Group |
| blue | float | 100 | 0..400 | Color Correct Group |
| ease_in | float | 0 | 0..100 | Animation Tuning Group |
| ease_mid | float | 0 | 0..100 | Animation Tuning Group |
| ease_out | float | 0 | 0..100 | Animation Tuning Group |
| dissolve_duration | float | 100 | 0..100 | Animation Tuning Group |

Full descriptions live in `marketplace.json`.

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Incoming clip; dissolved in beneath the film-roll look. |

## Presets

`classic_roll`, `heavy_grunge`, `pristine_weave`, `weave_max`, `pre_glow_warm`, `post_glow_rgb`, `vignette_flicker`, `silent_grain`, `grade_only`, `full`.

## Build and test

```pwsh
Build.exe --dir plugins/bcc_film_roll --check --json
Build.exe --dir plugins/bcc_film_roll --out dist/bcc_film_roll.wasm --no-package --json
```

Example: `--effect-plugin com.themikudev.mainfx.bcc_film_roll --effect-preset heavy_grunge --effect-params '{"completion":50}' --effect-input to=shot2.png`. MIT license.
