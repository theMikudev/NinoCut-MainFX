# Flicker Cut (Universe)

NinoCut MainFX effect `com.themikudev.mainfx.universe_flicker_cut`, a clean-room remake of the Maxon / Red Giant **Universe** transition **Flicker Cut** (catalog `fx-rg-universe-flicker-cut`; vendor help page: <https://help.maxon.net/rg/en-us/Content/html/Transitions_flicker-cut.html>). Not affiliated with or endorsed by Maxon / Red Giant. Implemented only from the public help-page description in `research/parts/redgiant_u07.md`; no third-party code was used. **source** is the outgoing clip A; the required image input **`to`** is the incoming clip B.

## Behavior

- **Mix (0..100%, default 0):** animatable progress. `Mix <= 0` is an exact passthrough of source A (early-out); `Mix >= 100` is an exact passthrough of `to` B (early-out). In between, Mix is divided into `total = Cycles * patternLength` equal strobe steps: `step = clamp(floor(Mix * total), 0, total - 1)`, and the pattern position is `step mod patternLength`.
- **Pattern Select (default C/A/C/B):** each step shows A (graded outgoing source), B (graded incoming `to`) or C (Color over the background at Color Opacity). A = first source, B = second source, C = Color, as in the vendor's notation. Eight clean-room patterns are offered: `A/B` (A,B), `C/A` (C,A), `A/C/B` (A,C,B), `C/B` (C,B), `C/A/C/B` (C,A,C,B), `A/B/A/B`, `C/B/C/A/C/B`, `A/C/A/B/C/B`. The documented examples C/A and C/A/C/B are included; the full vendor list is unpublished.
- **Cycles (int 1..32, default 4):** number of pattern repetitions across Mix 0..100 (the vendor walkthrough uses four cycles).
- **Color / Color Opacity (0..100%, default 100%):** C events composite the chosen color over the underlying footage blend `mix(A, B, Mix)`: `out = mix(background, Color, opacity)`, `alpha = mix(bgAlpha, 1, opacity)`. With Color Opacity below 100% the current clip shows through the flash. Color has no effect when C is absent from the pattern.
- **Hold A/B Frames (default on):** forces the first strobe step to show the original A source and the final strobe step to show the original B source, overriding pattern tokens there (matching the documented note that the first C event is overridden so the transition starts on A).
- **End Behavior (default None):** applied over the final strobe step (the last `1/total` of Mix, tracked by `tail` 0→1 within that step): **None** leaves the step unchanged; **Solid Color** replaces the final step's token with C; **Fade Color** cross-fades from the C frame at the start of the final step into the final pattern token at its end; **Fade White** cross-fades from opaque white into the final pattern token. Mix 100 remains an exact passthrough of B.
- **Fade Clips (default off) / Fade Exposure (0..400%, default 100):** when enabled, per-cycle brightness gain is `mix(FadeExposure/100, 1.0, cyclePhase)`, where `cyclePhase` runs 0..1 inside each of the Cycles cycles. At 100 it is neutral; at 200 each cycle starts at 2x exposure and settles to 1x, producing the documented flashing (Color to A Flash uses 200).
- **Invert A Clip / Invert B Clip:** solarizes each clip by replacing premultiplied RGB with `alpha - rgb`, equivalent to inverting straight color `1 - c` while preserving alpha. The documented "Invert A Clip" worked example is available as a preset.
- **Contrast (0..400%, default 100):** applies `(straight - 0.5) * contrast/100 + 0.5` per RGB channel around mid-gray, preserving premultiplied alpha (transparent pixels stay transparent).
- **Noise (0..100%, default 0):** deterministic monochrome hash grain added to all three channels scaled by alpha: `(hash3(x*0.731 + 11.3, y*0.917 + 5.1, frame*0.37 + step*13.7 + 2.1) - 0.5) * noise/100 * 0.5`. It varies per frame and per strobe step, never uses ambient randomness.
- **Grading order per clip:** invert → contrast → exposure gain → noise. Output is premultiplied RGBA8 at source dimensions.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| mix | float | 0 | 0..100 % | Getting Started | Progress and strobe step position; keyframe 0..100. |
| pattern_select | enum | C/A/C/B | A/B, C/A, A/C/B, C/B, C/A/C/B, A/B/A/B, C/B/C/A/C/B, A/C/A/B/C/B | Modify the Transition | Strobe event pattern (A=source, B=to, C=color). |
| cycles | int | 4 | 1..32 | Modify the Transition | Pattern repetitions across Mix 0..100. |
| color | color | #ffffff | color | Modify the Transition | Color shown on C events. |
| color_opacity | float | 100 | 0..100 % | Modify the Transition | Color opacity over the underlying footage on C events. |
| end_behavior | enum | None | None, Solid Color, Fade Color, Fade White | Modify the Transition | Adjustment of the final strobe step. |
| hold_ab_frames | bool | true | bool | Modify the Transition | Force first step to A and last step to B. |
| fade_clips | bool | false | bool | Effects | Fade clip exposure each cycle. |
| fade_exposure | float | 100 | 0..400 % | Effects | Cycle-start exposure when Fade Clips is on (200 = flash). |
| invert_a_clip | bool | false | bool | Effects | Solarize/invert the A clip. |
| invert_b_clip | bool | false | bool | Effects | Solarize/invert the B clip. |
| contrast | float | 100 | 0..400 % | Effects | Contrast of both clips around mid-gray. |
| noise | float | 0 | 0..100 % | Effects | Deterministic per-frame/per-step grain. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Incoming clip B cut to by the strobe (`--effect-input to=<image>`). |

## Presets

| Preset | Description | Key values |
| --- | --- | --- |
| classic_strobe | Four cycles of C/A/C/B with white flashes. | mix=50, pattern_select="C/A/C/B", cycles=4, color="#ffffff", color_opacity=100 |
| color_a_inv_color_b | Documented look: red flashes, inverted A, normal B, contrast 120. | mix=50, pattern_select="C/A/C/B", cycles=4, color="#ff3b30", invert_a_clip=true, contrast=120 |
| color_to_a_flash | Documented preset: C/A pattern with Fade Clips and Fade Exposure 200. | mix=50, pattern_select="C/A", cycles=4, fade_clips=true, fade_exposure=200 |
| fade_white_ending | A/C/B over three cycles ending in a white fade, no held A/B frames. | mix=75, pattern_select="A/C/B", cycles=3, color="#ffe08a", color_opacity=90, end_behavior="Fade White", hold_ab_frames=false |
| solarized_noise | Both clips inverted, contrast 135, grain 25, cyan flashes, Solid Color ending. | mix=50, pattern_select="C/B/C/A/C/B", cycles=3, color="#00e5ff", color_opacity=85, end_behavior="Solid Color", invert_a_clip=true, invert_b_clip=true, contrast=135, noise=25 |
| soft_color_blend | Translucent 40% violet flash with light grain. | mix=50, pattern_select="A/C/B", cycles=2, color="#7c4dff", color_opacity=40, hold_ab_frames=false, noise=5 |

## Defaults, clean-room approximations and fuel

The vendor page documents the controls and qualitative behavior, the C/A and C/A/C/B pattern examples, the "Color - A Inv - Color B" and "Color to A Flash" (Fade Exposure 200) preset examples, and the four End Behavior names, but leaves the full pattern list, defaults, ranges and internal timing unpublished. Clean-room choices made here:

- Defaults: Mix 0, Pattern C/A/C/B, Cycles 4, Color white at 100% opacity, End Behavior None, Hold A/B Frames on, Fade Clips off, Fade Exposure 100%, Invert A/B off, Contrast 100%, Noise 0%.
- Ranges: Cycles 1..32, Color Opacity 0..100%, Fade Exposure 0..400%, Contrast 0..400%, Noise 0..100%. The eight-pattern list is a clean-room set built around the two documented patterns; "Color - A Inv - Color B" is represented by the `color_a_inv_color_b` preset (C/A/C/B with Invert A and boosted contrast).
- Strobe timing is driven purely by Mix, not wall-clock time: step = floor(Mix * Cycles * patternLength). End Behavior is modeled as an adjustment over the final strobe step (Solid token replacement, or Fade Color / Fade White cross-fade into the final token); the vendor's exact internal implementation is unpublished. Mix 0 and Mix 100 are exact passthroughs of A and B.
- Color Opacity composites C over `mix(A, B, Mix)` ("the background present"). Fade Exposure is modeled as a brightness gain at cycle start decaying linearly to 1.0 by cycle end. Inversion and contrast are computed in straight color while preserving alpha; noise is additive monochrome hash grain scaled by alpha.
- **Fuel:** single closed-form shader, no loops, passes, buffers or texture taps beyond reading A and B (1 nearest tap of `to`, 1 extra `to` alpha read; Mix 0 reads no `to` tap and Mix 100 reads only `to`). Constant fuel independent of Cycles, pattern or parameter values.

## Usage

```pwsh
ninocut render start project.json --output out.mp4 --frames 0:60 `
  --effect-plugin com.themikudev.mainfx.universe_flicker_cut `
  --effect-input to=./shot_b.png --effect-preset color_a_inv_color_b `
  --effect-params '{"mix":{"keyframes":[{"frame":0,"value":0},{"frame":59,"value":100}],"interpolation":"linear"}}' `
  --session-id <ID> --json
```
