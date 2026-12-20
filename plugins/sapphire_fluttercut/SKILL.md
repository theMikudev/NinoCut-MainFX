---
name: mainfx-sapphire-fluttercut
description: mainfx-sapphire-fluttercut usage notes for the NinoCut MainFX suite.
---

# FlutterCut

Use `com.themikudev.mainfx.sapphire_fluttercut` for frame-flutter transition cuts between two clips. Required image input: `--effect-input to=<image>` (source = From/outgoing, `to` = To/incoming).

- `progress` 0..1 with exact early-outs: effective 0 returns source, effective 1 returns `to`. `transition_dir` "Flutter Off to Bg" (default) / "Flutter On from Bg" reverses; `auto_trans=true` ramps by `frame/(duration*fps-1)`.
- Cut lengths: `from_start_frames`/`from_end_frames` (defaults 2/2, 1..60), `from_acceleration` (1..8); `to_start_frames`/`to_end_frames`, `to_acceleration`.
- Colored frames: `color1`/`color2` (default black/white), `color1_frames`/`color2_frames` (default 0), `color1_pos`/`color2_pos`: Before From | After From | After To | After Both.
- Invert: `invert` None (default) | From Clip | To Clip | Both Clips | Custom Pattern; custom uses `invert_length`, `normal_before`, `normal_after`. Inversion applies to straight RGB; solid frames are not inverted except under Custom Pattern.
- Clean-room model: cycles evenly share the progress timeline; cycle count = round(N/avg_cycle_frames) clamped 1..64; acceleration maps v via 1-(1-v)^accel. Timeline-driven clean-room helpers `progress`, `auto_trans`, `transition_dir` are exposed because the research table lists none.
- Presets: start, quarter_shrink, half_defaults, half_fast_flutter, half_color_cuts, half_framed_color, half_invert_from, half_invert_both, half_custom_invert, half_cut_growth, reverse_quarter, full.
- Fuel/limits: single pass, no loops, nearest sampling, 0-4 nearest reads/pixel, no buffers/state. Host fuel = min(2,000,000,000, 200,000,000 + width*height*1024); no manifest override. Example: `--effect-plugin com.themikudev.mainfx.sapphire_fluttercut --effect-preset half_fast_flutter --effect-input to=shot2.png`.
