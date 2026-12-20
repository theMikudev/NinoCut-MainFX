---
name: mainfx-bcc-broadcast-safe
description: mainfx-bcc-broadcast-safe usage notes for the NinoCut MainFX suite.
---

# BCC Broadcast Safe

Use `com.themikudev.mainfx.bcc_broadcast_safe` for soft-knee delivery legalization of luma, chroma, composite peak and RGB. Pick a Broadcast Standard (or Custom), optionally override Color Range/Space, choose Color Mode, and render at the top of the comp. Neutral is an exact passthrough; alpha is preserved.

## Key parameters
- `broadcast_standard` enum (default Neutral): Neutral, EBU 103, EBU 103 Extra Safe, 0-100 % RGB, PAL, NTSC, NTSC No Setup, EBU 103 + PAL, EBU 103 + NTSC, EBU 103 + NTSC No Setup, Custom.
- `color_range` Automatic/Full Range/Video Range; `color_space` Rec. 601 (SD)/Rec. 709/1886 (HD).
- `view_mode` Final Output / Zebra Pattern / Clipped Pixels. Diagnostic views are rendered into the result; magenta marks Clipped Pixels, diagonal stripes mark Zebra.
- `color_mode` RGB, YRGB, Composite, Composite + RGB (default), Chroma. `composite_mode` NTSC with no Setup / NTSC with 7.5 IRE Setup / PAL refines Composite modes.
- Custom range controls: `low_clip` 0..1, `low_knee` 0..0.5, `high_clip` 0..1, `high_knee` 0..0.5, `chroma_clip` 0..0.75, `chroma_knee` 0..0.5. Only Custom uses them.
- `gpu_rendering` is a documented no-op for NinoCut WASM.

## Presets
`ebu_103`, `ebu_103_extra_safe`, `rgb_0_100`, `pal`, `ntsc`, `ntsc_no_setup`, `ebu_103_pal`, `ebu_103_ntsc`, `ebu_103_ntsc_no_setup`, `custom_soft_gamut`, `custom_hard_clip`, `zebra_check`, `clipped_pixels_check`.

## Notes
- Zero-tap closed-form single pass: no loops, passes, buffers, extra inputs or temporal state. Small fuel use at any resolution.
- Clean-room approximation: standards tables, formulas, knee widths, composite refinements and diagnostic colors are not published by Boris FX; all constants are clean-room choices. Separate documented IRE-range groups are consolidated into one Custom clip/knee set; no log file/masking/Compare Mode/Beat Reactor.
- Soft-knee limiters approach Clip asymptotically; zero knee gives a hard clip. `0-100 % RGB` with Automatic range is effectively identity on RGBA8 (its channels/knees are already 0..1). Output is source-sized RGBA8, straight RGB re-premultiplied by preserved alpha.
