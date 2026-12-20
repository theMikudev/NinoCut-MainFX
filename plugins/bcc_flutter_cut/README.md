# BCC+ Flutter Cut

NinoCut MainFX effect `com.themikudev.mainfx.bcc_flutter_cut` - a clean-room remake of the Boris FX Continuum 2027 **BCC+ Flutter Cut** (BCC Transitions), implemented only from public control descriptions in `research/parts/third_continuum.md`. No Boris FX source code, binaries or presets were used. Boris FX and Continuum are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.

Source is the outgoing clip; the required input **`to`** is the incoming clip. Output is premultiplied RGBA8 at source dimensions.

## Behavior

1. **Exact endpoints.** `completion <= 0` returns source; `completion >= 100` returns `to`. Both early-outs bypass the flutter selection, effects and grading.
2. **Animation Tuning.** Progress is eased by Ease In (`mix(t, t^2, ease_in)`) and Ease Out (`mix(u, 1-(1-u)^2, ease_out)`); the eased progress drives the flutter timeline.
3. **Flutter cycles.** The cycle count is `round(N / avg_cycle_frames)` clamped to 1..64, where `N = round(duration * fps)` and `avg_cycle_frames` is the average of each clip's start/end frame counts plus all color slots. Cycles share the progress timeline evenly. Within cycle `ci` (with `v = ci/(cycles-1)`):
   - Outgoing frame count `O = max(round(mix(Start, End, 1-(1-v)^acceleration)), 1)`; incoming count `I` likewise.
   - **Cycle layout:** `[O outgoing frames][slot A colors][I incoming frames][slot B colors]`. Color orders: **Before Incoming** and **After Outgoing** place frames in slot A; **After Incoming** places them in slot B; **After Both** places them in both slots; **Off** disables them. In a slot, Color 1 precedes Color 2; Color 1/2 Frames set the run length (0 disables).
4. **Effects Group.** Type chooses Off, Directional Blur, Film Grunge, Invert, Invert Monochrome, Monochrome, Video Glitch or X Ray. Target selects eligible clip frames: Outgoing, Incoming, Both or Custom Pattern. For the first three, eligible clip frames always receive the effect; for Custom Pattern, both clips are eligible only inside the repeating window `normal_frames_before / effect_frames / normal_frames_after` evaluated on the cycle-local frame index. Effect Amount blends the original pixel with the treated pixel:
   - *Directional Blur*: 5 bounded nearest taps along Direction; Blur 0..100 maps to 0..8% of `min(width, height)`.
   - *Film Grunge*: deterministic dirt specks (2x2 px cells) and vertical white scratch lines from hashes seeded by Randomize and frame.
   - *Invert*: `a - rgb` in premultiplied space; *Invert Monochrome*: `a - luma`; *Monochrome*: luma; *X Ray*: cool-tinted monochrome negative `(0.85, 0.95, 1.0) * (1 - luma/a) * a`.
   - *Video Glitch*: nearest resample of the chosen clip at deterministic horizontal row (1.5% frame height) and block (64x32 px) shifts seeded by Random Seed + cycle index; Intesity scales shift amplitude and block coverage.
5. **Outgoing Fadeout / Incoming Fadein.** Outgoing Fadeout dissolves a plain source copy over the sequence during the first `outgoing_fadeout%` of the timeline (`weight = clamp(1 - u/fade, 0, 1)`); Incoming Fadein dissolves toward plain `to` during the last `incoming_fadein%` (`weight = clamp(1 - (1-u)/fade, 0, 1)`). At 100 each spans the whole effect.
6. **Motion Blur Group.** When Enable is on, temporal motion blur averages up to **4** flutter selections (Samples clamped to 1..4) taken across the Shutter Angle window (offset `(s/(S-1)-0.5)*shutter/360 + phase/360` divided by `N` frames).
7. **Color Correct Group.** Applied to the final transition output weighted by the midpoint envelope `4u(1-u)`: channel gains, Temperature, Cyan/Magenta, Rec.709 saturation, hue rotation, brightness, contrast and gamma.

### Clean-room approximations and limits

- The research notes list 41 controls in 8 groups but publish no cycle math, kernels, defaults or ranges. Cycle model, color slots, effect implementations (blur length, grunge/glitch formulas, X Ray tint), fade curves, envelope-weighted grade and all numeric defaults/ranges are clean-room choices.
- Motion Blur: effective Samples are capped at 4 (the slider accepts 1..16) and the averaged selection is taken before treatment/fade/grade; Directional Blur and Video Glitch sample the final selected frame. This keeps per-pixel reads bounded.
- The four documented Color 1 Order choices are modeled as cycle slots (Before Incoming / After Outgoing = slot A, After Incoming = slot B, After Both = both); "Custom Pattern" target is the only target that applies the Normal/Effect Frames pattern, while Outgoing/Incoming/Both treat every frame of the target clip(s).
- HUD-only OSC Enable, GPU Rendering, motion-blur sub-frame interpolation and shared host controls (Mocha/Pixel Chooser, Compare Mode, Mix with Original, Preserve Alpha) are omitted.
- **Taps / fuel:** one shader pass, no buffers. Selection: 0-4 clip/color selections per pixel (1 sRGB read per channel for each clip selection). Optional Directional Blur adds 5 bounded nearest taps on one clip; Video Glitch adds 1 shifted nearest read. Worst case: 4 motion-blur selections + 5 directional taps + fade reads (2 clips) + grade-free math <= 11 clip reads per channel. Constant bounded loops (4 and 5 iterations), inside the host fuel budget (200M + 1024 per pixel, capped at 2B).

## Parameters

| Name | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- |
| completion | float | 0 | 0..100 | Main |
| outgoing_start_frames | int | 2 | 1..60 | Outgoing Clip Settings Group |
| outgoing_end_frames | int | 4 | 1..60 | Outgoing Clip Settings Group |
| outgoing_acceleration | float | 1 | 1..8 | Outgoing Clip Settings Group |
| outgoing_fadeout | float | 0 | 0..100 | Outgoing Clip Settings Group |
| incoming_start_frames | int | 2 | 1..60 | Incoming Clip Settings Group |
| incoming_end_frames | int | 4 | 1..60 | Incoming Clip Settings Group |
| incoming_acceleration | float | 1 | 1..8 | Incoming Clip Settings Group |
| incoming_fadein | float | 0 | 0..100 | Incoming Clip Settings Group |
| color1 | color | "#ffffff" | - | Colors Group |
| color1_frames | int | 0 | 0..30 | Colors Group |
| color1_order | enum | "Before Incoming" | Before Incoming, After Incoming, After Outgoing, After Both, Off | Colors Group |
| color2 | color | "#000000" | - | Colors Group |
| color2_frames | int | 0 | 0..30 | Colors Group |
| color2_order | enum | "Off" | Before Incoming, After Incoming, After Outgoing, After Both, Off | Colors Group |
| effect_type | enum | "Off" | Off, Directional Blur, Film Grunge, Invert, Invert Monochrome, Monochrome, Video Glitch, X Ray | Effects Group |
| effect_target | enum | "Both" | Outgoing, Incoming, Both, Custom Pattern | Effects Group |
| effect_amount | float | 100 | 0..100 | Effects Group |
| normal_frames_before | int | 0 | 0..60 | Effects Group |
| effect_frames | int | 2 | 0..60 | Effects Group |
| normal_frames_after | int | 0 | 0..60 | Effects Group |
| db_direction | float | 0 | -180..180 | Directional Blur |
| db_blur | float | 20 | 0..100 | Directional Blur |
| glitch_seed | float | 0 | 0..9999 | Video Glitch |
| glitch_intensity | float | 50 | 0..100 | Video Glitch |
| grunge_randomize | float | 50 | 0..100 | Film Grunge |
| mb_enable | bool | false | - | Motion Blur Group |
| mb_shutter_angle | float | 180 | 0..360 | Motion Blur Group |
| mb_shutter_phase | float | 0 | -180..180 | Motion Blur Group |
| mb_samples | int | 4 | 1..16 | Motion Blur Group |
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
| ease_out | float | 0 | 0..100 | Animation Tuning Group |

Full descriptions live in `marketplace.json`.

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Incoming clip fluttered against the outgoing source. |

## Presets

`half_default`, `half_fast_cut`, `half_color_cuts`, `half_invert`, `half_xray`, `half_glitch`, `half_dir_blur`, `half_grunge`, `custom_pattern`, `soft_fades`, `full`.

## Build and test

```pwsh
Build.exe --dir plugins/bcc_flutter_cut --check --json
Build.exe --dir plugins/bcc_flutter_cut --out dist/bcc_flutter_cut.wasm --no-package --json
```

Example: `--effect-plugin com.themikudev.mainfx.bcc_flutter_cut --effect-preset half_color_cuts --effect-params '{"completion":50}' --effect-input to=shot2.png`. MIT license.
