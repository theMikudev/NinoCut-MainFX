# VHS Transition (Universe)

NinoCut MainFX effect `com.themikudev.mainfx.universe_vhs_transition`, a clean-room remake of the Maxon / Red Giant **Universe** Transitions effect VHS Transition (vendor help page: <https://help.maxon.net/rg/en-us/Content/html/Transitions_vhs-transition.html>). Not affiliated with or endorsed by Maxon / Red Giant. Implemented only from the public help-page description in the local research notes; no third-party code was used. **source** is the outgoing clip A; the required image input **`to`** is the incoming clip B (supply with `--effect-input to=shot2.png`).

## Behavior

- **Progress early-outs:** `Mix <= 0` returns exact source pixels; `Mix >= 100` returns exact `to` input pixels (direct nearest copies, no VHS stages). Intermediate values use envelope `sin(pi*Mix)` to fade tape effects in and out so the shots resolve cleanly at both ends.
- **Transition geometry (one clip per pixel):** Slide Down moves B in from the top edge with boundary `yb = (1-Mix)*H` (B sampled at `y - yb`); Slide Up moves B in from the bottom with `yb = Mix*H` (B sampled at `y + (1-Mix)*H`); Wipe switches to B at `x >= Mix*W`; Cut switches at `Mix >= 0.5`.
- **Tape Distortion:** per-band hash offsets on a ~26 px (540p-scaled) band grid plus a traveling sine wave give horizontal shifts of `Tape Distortion * scale * (0.05*bandHash + 0.02*wave)` px (-500..500, negative reverses direction).
- **Wrinkle Distortion:** a horizontal band centered at `(Mix*1.4 - 0.2)*H` with radius `Wrinkle Size/100 * H` (max 20%) pinches Y by `wk*cos(wk*pi/2)*radius*0.35`, shifts X by `cos(wk*pi/2)*radius*0.45*envelope`, and applies a subtle light/dark shading ridge.
- **Frame Jitter / Skew:** hash jitter updates at a 15 Hz tick (`floor(time*15+1)`); skew shears X by `Skew/100 * 0.35 * (y - H/2)`.
- **Color Controls:** RGB channels are sampled independently with horizontal offsets (sample X = base - Offset * 0.25 * scale * envelope; negative shifts the channel left, positive right), optional 3-tap horizontal blur per channel (center + left/right), plus chroma offset X/Y applied to red/blue. Luminance Blur (0..20) and Chroma Blur are folded into the per-channel blur radii. After sampling, unpremultiplied colour gets Black Level lift/cut, Saturation (multiplier `1 + Saturation/100`, Monochrome forces 0), and wrinkle shading.
- **Tape Noise Type:** Color Noise adds independent RGB grain; Bad Tracking / Very Bad Tracking add hash-gated horizontal row tears to sampling plus coarse row streaks and grain; Degauss adds expanding rainbow rings from the center with speckle modulation; None disables all of it. Random Noise adds RGB speckle that flickers on/off per tick.
- **Stroke:** optional opaque stroke of Stroke Width (540p-scaled diameter) and Stroke Color along the Slide boundary line or Wipe boundary (not for Cut).
- **Frame Style 4:3:** when the frame is wider than 4:3, centered side bars are filled opaque black.
- Sampling is nearest-neighbour with clamped borders; RGB is clamped to output alpha.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| mix | float | 0 | 0..100 % | Getting Started | Transition progress from the outgoing source (0%) to input 'to' (100%). Keyframe 0..100; 0 and 100 are exact passthroughs. |
| transition_type | enum | "Slide Down" | Slide Down, Slide Up, Wipe, Cut | Modify the Transition | Overall shot movement: Slide Down (B slides in from the top), Slide Up (B slides in from the bottom), Wipe (left-to-right boundary) or Cut (hard switch at 50% with tape noise still active). |
| tape_noise_type | enum | "Color Noise" | None, Color Noise, Bad Tracking, Very Bad Tracking, Degauss | Tape Noise | Stylization of the VHS noise: None, Color Noise (RGB grain), Bad Tracking / Very Bad Tracking (row tearing plus grain), or Degauss (rainbow rings and speckles). |
| tape_noise | float | 60 | 0..200 | Tape Noise | Amount of noise covering the shots during the transition (research compares 25 and 175; clean-room range 0..200). |
| tape_distortion | float | 0 | -500..500 | Tape Noise | Banded horizontal skew of the shot; 0..500 pushes distortion one way and -500..0 the opposite way (documented range -500..500). |
| random_noise | float | 0 | 0..100 % | Tape Noise | Secondary noise amount that flickers on and off the image over time (documented maximum 100). |
| stroke_enable | bool | false | bool | Stroke | Toggles the optional stroke visible between the shots (Slide Down, Slide Up and Wipe). |
| stroke_width | float | 25 | 0..100 px | Stroke | Diameter of the stroke in pixels at 540p reference (scaled with frame height). |
| stroke_color | color | "#1a2a6c" | - | Stroke | Color of the stroke (vendor default is described only as dark blue). |
| wrinkle_distortion | bool | true | bool | Wrinkle | Toggles the tape wrinkle that pinches and pushes the image as it passes vertically through the frame during the transition. |
| wrinkle_size | float | 8 | 0..20 % | Wrinkle | Diameter of the wrinkle as a percentage of frame height (vendor maximum 20%). |
| red_offset | float | -50 | -200..200 px | Color Controls | Horizontal position offset of the red channel; negative shifts red left, positive right (research default -50). |
| green_offset | float | 0 | -200..200 px | Color Controls | Horizontal position offset of the green channel; negative shifts green left, positive right (research compares -100). |
| blue_offset | float | 50 | -200..200 px | Color Controls | Horizontal position offset of the blue channel; negative shifts blue left, positive right (research compares 100). |
| red_blur | float | 0 | 0..100 px | Color Controls | Horizontal fuzziness of the red channel (3-tap blur radius = Red Blur * 0.35 * height/540). |
| green_blur | float | 0 | 0..100 px | Color Controls | Horizontal fuzziness of the green channel. |
| blue_blur | float | 0 | 0..100 px | Color Controls | Horizontal fuzziness of the blue channel. |
| black_level | float | 10 | -100..100 | Color Controls | What the colour stage considers black: higher values brighten (lift up to +0.5 at 100), lower values darken (down to 0.5x at -100). Research default 10. |
| saturation | float | 0 | -200..200 | Color Controls | Saturation offset: 0 is neutral, -100 removes all color, -200 inverts color, positive boosts chroma (multiplier = 1 + Saturation/100). |
| luminance_blur | float | 0 | 0..20 | Color Controls | Fuzziness of the brighter parts of the image (documented maximum 20); folded into the per-channel blur radius as +1.5 * value px. |
| chroma_blur | float | 0 | 0..100 px | Color Controls | Chroma fuzziness; adds 0.4 * value px to the red/blue blur radius and half to green. |
| chroma_offset_x | float | 0 | -100..100 px | Color Controls | Horizontal shift of chroma (red/blue) relative to green. |
| chroma_offset_y | float | 0 | -100..100 px | Color Controls | Vertical shift of chroma (red/blue) relative to luma. |
| frame_jitter | float | 0 | 0..100 | Frame | How much the entire frame wriggles around during the transition (hash-jittered each 15 Hz tick, scaled by the transition envelope). |
| skew | float | 0 | -100..100 | Frame | Slants the frame during the transition: horizontal shear proportional to vertical distance from center (0.35 * Skew/100 slope). |
| monochrome | bool | false | bool | Frame | Removes all saturation from source footage during the transition. |
| frame_style | enum | "Original" | Original, 4:3 | Frame | Original preserves the frame; 4:3 restricts the visible picture to a centered 4:3 region with black side bars. |

## Inputs and output

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Incoming footage (Transition B / shot B) that slides, wipes or cuts in; supply with --effect-input to=<image>. |

- Output formats: `rgba8`; dimensions: `same`.

## Presets

| Preset | Description | Key values |
| --- | --- | --- |
| slide_down_classic | Classic VHS slide down from the top with color noise, chroma split and soft tracking wobble. | transition_type="Slide Down", tape_noise_type="Color Noise", tape_noise=80, tape_distortion=80, red_offset=-50, blue_offset=50 |
| slide_up_wrinkle | Shot slides up from the bottom with a visible wrinkle sweeping through and a stroke. | transition_type="Slide Up", tape_noise_type="Color Noise", tape_noise=50, tape_distortion=-60, wrinkle_distortion=true, wrinkle_size=12, stroke_enable=true, stroke_width=30, stroke_color="#e01020" |
| bad_tracking_wipe | Left-to-right VHS wipe with Bad Tracking tears, jitter, skew and channel blur. | transition_type="Wipe", tape_noise_type="Bad Tracking", tape_noise=140, tape_distortion=180, red_blur=30, blue_blur=45, frame_jitter=35, skew=20, stroke_enable=true, stroke_width=18 |
| very_bad_degauss | Extreme Very Bad Tracking with strong banded distortion and degauss rainbow noise. | transition_type="Slide Down", tape_noise_type="Very Bad Tracking", tape_noise=175, tape_distortion=-320, frame_jitter=60, skew=-35, saturation=40, random_noise=35, wrinkle_size=16 |
| degauss_cut | Hard cut with Degauss rainbow rings, reduced saturation and wide 4:3 framing. | transition_type="Cut", tape_noise_type="Degauss", tape_noise=150, frame_style="4:3", saturation=-40, monochrome=false, tape_distortion=40 |
| mono_clean_vhs | Restrained monochrome VHS wipe with luminance blur and knocked-back black level. | transition_type="Wipe", tape_noise_type="Color Noise", tape_noise=35, tape_distortion=120, monochrome=true, luminance_blur=8, black_level=-10, frame_jitter=8, red_blur=15, green_blur=15, blue_blur=15 |

## Notes and approximations

- Clean-room from the public help-page description only. Documented facts used: Transition Type list and Slide Down default, Tape Noise Type list, Tape Noise comparison 25/175, Tape Distortion -500..500, Random Noise max 100, Stroke toggles/Width/Color, Wrinkle Size max 20%, Red Offset default -50 with Green/Red/Blue offset comparisons, Black Level default 10 and -100..100, Saturation down to -200, Luminance Blur max 20, Wrinkle/Stroke/Monochrome/Frame Style options. Undocumented items are clean-room choices: numeric defaults for tape noise (60), distortion (0), offsets (green 0, blue 50), blur ranges, stroke color (dark blue hex #1a2a6c), wrinkle on by default with 8% size, Tape Noise range 0..200, no Tape Noise Type default claim, and the exact geometric/noise formulas.
- Approximations: single clip is sampled per pixel (Wipe/Cut edges are hard, normally hidden by the optional stroke); luminance/chroma blur are folded into per-channel horizontal 3-tap blurs instead of selectively blurring only bright areas; Degauss is an additive rainbow ring pattern; 4:3 bars are opaque black.
- Fuel: up to 9 RGB taps (3 per channel when blurred; 3 taps total when unblurred) + 1 alpha tap + hashes per pixel. Heavy blur presets at HD frames approach the default fuel budget; lowering blur or using 540p stays cheaper.
