---
name: mainfx-cc-block-load
description: mainfx-cc-block-load usage notes for the NinoCut MainFX suite.
---

# CC Block Load

Use `com.themikudev.mainfx.cc_block_load` to simulate a progressive image load. Keyframe `completion` 0..100% (default 0); `scans` 1..32 (default 8) sets how many resolution refinement stages (geometric block sizes down to 1 px) run before full resolution; `start_cleared` true starts transparent at Completion 0, false starts with the first coarsest scan completed; `bilinear` true softens the block scans. At `completion` 100 the output is the exact source. Presets: start_cleared, first_scan, quarter, half, three_quarter_bilinear, loaded, single_scan, fine_scans.
