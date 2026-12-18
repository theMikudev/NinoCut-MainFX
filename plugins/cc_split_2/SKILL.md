---
name: mainfx-cc-split-2
description: mainfx-cc-split-2 usage notes for the NinoCut MainFX suite.
---

# CC Split 2

Use `com.themikudev.mainfx.cc_split_2` to split/crack a layer open between two points. `point_a`/`point_b` are normalized vec2 endpoints of the split line (default [0.25,0.5] to [0.75,0.5]); `split1` moves the +normal side (screen-below a left-to-right line) and `split2` the -normal side, -500..500 px (positive opens a transparent gap, negative folds across the line with + side on top); `split_percent` 0..100 limits the split to a centered portion of the segment; `profile` is a curve [[x,y],...] evaluated along the span for side + and mirrored 1-t for side - (asymmetric sides), with a 3% smooth end fade. Animate split1/split2 for mouth/zipper motion. Presets: closed, mouth_open, wide_gap, zipper, double_lobes, half_span, diagonal, overlap_fold.
