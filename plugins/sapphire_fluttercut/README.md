# FlutterCut

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_fluttercut` (clean-room remake of Boris FX Sapphire 2027 **FlutterCut**, `S_FlutterCut`, category Other Transitions). Output is `rgba8`, same dimensions, premultiplied RGBA. Source is the foreground/From clip; the required image input **`to`** is the Background/To clip (`--effect-input to=shot2.png`).

## Behavior

- **Progress** runs **0..1**. **Flutter Off to Bg** (default) uses progress directly; **Flutter On from Bg** reverses it. **Auto Trans** computes `frame / (duration*fps - 1)` over the rendered sequence. **Exact early-outs** on effective progress: `p <= 0.000001` returns source RGBA unchanged; `p >= 0.999999` returns `to` RGBA unchanged.
- **Timeline model:** `N = max(round(duration*fps), 1)`. The number of cycles is `clamp(round(N / avg_cycle_frames), 1, 64)`, where `avg_cycle_frames` is the average of From/To Start and End frame counts plus the color blocks per cycle. Cycle boundaries are evenly spaced along progress (`phase = p * cycles`), and the normalized position inside the cycle selects one of: Before-From colors, From clip, middle colors, To clip, end colors.
- **Cut lengths:** cycle fraction `v = cycle_index/(cycles-1)` drives `From_i = round(mix(FromStart, FromEnd, 1-(1-v)^FromAcceleration))` and the analogous To count. Acceleration 1 changes gradually and reaches the End count on the last cycle; higher values reach it sooner.
- **Colored frames:** Color1/Color2 each place `colorN_frames` solid frames per block. Positions: **Before From** (start of cycle), **After From** (middle, between From and To), **After To** (end of cycle), **After Both** (middle and end, but no end block after the last cycle). When both colors share a slot, Color1 precedes Color2.
- **Invert:** None; From Clip; To Clip; Both Clips (solid frames are never inverted); or **Custom Pattern**, an independent periodic pattern of `Normal Before` normal frames, `Invert Length` inverted frames, and `Normal After` normal frames indexed by global timeline frame `floor(p*(N-1))` and overlaid on all frame kinds (including solid colors). Inverted clip RGB is unpremultiplied, replaced by `1-rgb`, and re-premultiplied; solid inversions use `1-color`.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| progress | float | 0 | 0..1 | Timeline position 0..1 used to pick the cycle and frame of the flutter pattern. 0 exactly returns source and 1 exactly returns to. Ignored when Auto Trans is on. |
| transition_dir | enum | "Flutter Off to Bg" | Flutter Off to Bg, Flutter On from Bg | Flutter Off to Bg plays From (source) to To (to); Flutter On from Bg reverses the effective progress (0 = to, 1 = source). |
| auto_trans | bool | false | bool | Off: drive the pattern with Progress. On: compute progress automatically from frame/(duration*fps-1) across the rendered sequence. |
| from_start_frames | int | 2 | 1..60 | Number of frames of the From clip in the first flutter cycle (>= 1). |
| from_end_frames | int | 2 | 1..60 | Number of frames of the From clip in the last flutter cycle (>= 1). |
| from_acceleration | float | 1 | 1..8 | How quickly From cut lengths reach the End value: 1 changes gradually across cycles; higher values accelerate the change toward the End value sooner. |
| to_start_frames | int | 2 | 1..60 | Number of frames of the To clip in the first flutter cycle (>= 1). |
| to_end_frames | int | 2 | 1..60 | Number of frames of the To clip in the last flutter cycle (>= 1). |
| to_acceleration | float | 1 | 1..8 | How quickly To cut lengths reach the End value: 1 changes gradually; higher values reach the End value sooner. |
| color1 | color | "#000000" | color | Solid color 1 inserted into each cycle according to Color1 Position and Color1 Frames. |
| color1_frames | int | 0 | 0..60 | Number of Color1 frames per block; constant over the transition. |
| color1_pos | enum | "After Both" | Before From, After From, After To, After Both | Placement of Color1 within each cycle: Before From, After From (between From and To), After To, or After Both (middle and end, with the end block omitted after the last cycle). |
| color2 | color | "#ffffff" | color | Solid color 2 inserted into each cycle according to Color2 Position and Color2 Frames. |
| color2_frames | int | 0 | 0..60 | Number of Color2 frames per block; constant over the transition. |
| color2_pos | enum | "After Both" | Before From, After From, After To, After Both | Placement of Color2 within each cycle: Before From, After From, After To, or After Both. |
| invert | enum | "None" | None, From Clip, To Clip, Both Clips, Custom Pattern | Frame inversion mode: None, From Clip, To Clip, Both Clips (solid color frames are not inverted), or Custom Pattern (overlays an independent periodic invert pattern on all frames using Invert Length, Normal Before and Normal After). |
| invert_length | int | 1 | 0..60 | Consecutive inverted frames per custom-pattern period (0 disables inversion). Only used with Invert = Custom Pattern. |
| normal_before | int | 1 | 0..60 | Normal non-inverted frames before each custom invert group. |
| normal_after | int | 0 | 0..60 | Normal non-inverted frames after each custom invert group. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Second/To clip alternated with source and returned by effective progress 1. |

## Presets

| Preset | Description |
| --- | --- |
| start | 0%: exact source output. |
| quarter_shrink | 25%: From cuts shrink 3->1, To cuts grow 1->3 with acceleration 2; default color/invert off. |
| half_defaults | 50% with default 2-frame From and 2-frame To flutter. |
| half_fast_flutter | 50% with 2->1 frame cuts for faster fluttering. |
| half_color_cuts | 50% with one orange Color1 frame After From and one white Color2 frame After To. |
| half_framed_color | 50% with two blue frames Before From and one Color2 flash After Both. |
| half_invert_from | 50% invert From clip frames only. |
| half_invert_both | 50% invert both clips (colors stay solid, though none are enabled). |
| half_custom_invert | 50% with 1 normal / 1 inverted / 1 normal custom pattern. |
| half_cut_growth | 50% with From growing 1->5 and To shrinking 5->1. |
| reverse_quarter | Reverse direction at 25% (effective 75%): mostly to with reversed pattern. |
| full | 100%: exact to output. |

## Clean-room approximations and fuel

- Sapphire documents controls/defaults but not the exact bin-packing of accelerated cycles into the host layer duration. NinoCut clean-room choice: a bounded cycle count from the average natural cycle length, evenly distributed cycle shares across progress, and normalized per-cycle frame budgets. Cycle count is capped at 64; manual progress maps cycles directly while Auto Trans maps `frame/(duration*fps-1)`.
- FlutterCut's documented table lists no Transition Dir, Auto Trans or progress parameter (it is host-timeline driven). NinoCut exposes `progress` 0..1, `auto_trans` and `transition_dir` as clean-room helpers so the effect works both manually and automatically with exact endpoint early-outs.
- Inversion is interpreted on straight RGB (alpha preserved) via unpremultiply/invert/re-premultiply; custom-pattern global frame index is derived from the timeline position.
- Sapphire's shared Mocha/mattes, OCIO, Load/Save Preset and motion-blur framework controls are not exposed.
- **Fuel / limits:** single pass, no buffers/state, no loops, nearest sampling only; 0 input reads on solid-color frames and at most 4 nearest reads (source or `to` RGBA) on a clip frame. Under SDK 1.8.0 the host grants `min(max_fuel, 200,000,000 + width*height*1024)` fuel per invocation (default cap 2,000,000,000); no manifest fuel override exists.

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
