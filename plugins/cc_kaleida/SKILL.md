---
name: mainfx-cc-kaleida
description: mainfx-cc-kaleida usage notes for the NinoCut MainFX suite.
---

# CC Kaleida

Use `com.themikudev.mainfx.cc_kaleida` for kaleidoscope mirroring. `mirroring` (default Wheel) selects one of nine styles: Unfold, Wheel, Fish Head, Can Meas, Flip Flop, Flower, Dia Cross, Flipper, Starlish. `size` 0.05..1.5 normalized to min(W,H) (default 0.35); `rotation` degrees (-360..360); `floating_center` false keeps the kaleidoscope centered on the layer (default), true centers it on `center` (normalized vec2, default [0.5,0.5]). Presets cover all nine styles plus floating_wheel and rotated_flower.
