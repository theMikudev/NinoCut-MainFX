---
name: mainfx-bcc-make-alpha-key
description: mainfx-bcc-make-alpha-key usage notes for the NinoCut MainFX suite.
---

# BCC Make Alpha Key

Use `com.themikudev.mainfx.bcc_make_alpha_key` (clean-room BCC Make Alpha Key) to turn an image channel into a new matte, grade it, choke it, soften it and output a composite, matte or mask view.

- `alpha_from_channel` (default Luminance): Luminance, Red, Green, Blue, Alpha, Full On, Full Off, Luma/Red/Green/Blue Inverse, Luma/Red/Green/Blue Folded. Luminance = Rec.709; Inverse = 1-x; Folded = 1-|2x-1|.
- `alpha_source_layer` (None default) + optional `alpha_source` input: None reads the source layer; Alpha Source Layer reads `--effect-input alpha_source=layer.png` (falls back to source if absent).
- Levels: `input_black` (0), `input_white` (1), `gamma` (100%, 1..400, pow(t, 100/gamma)), `output_black` (0), `output_white` (1).
- `alpha_offset` (-255..255, 1/255 units, default 0): added to matte; -255 keys out, +255 opaque.
- `choke` (-100..100 px, default 0): positive expands (dilate/max), negative contracts (erode/min) via bounded cross morphology, max 11 taps/axis; pass-through when |choke| < 0.5.
- `post_blur` (0..50 px, default 0): 5-tap variance-matched Gaussian after choke; pass-through at 0.
- `output`: Composite (default, new alpha = matte), Composite Inv Alpha (1-matte), Show Matte, Show Invert Matte, Mask Transparent Pixels (opaque source + red mask weighted by 1-matte).
- Presets: `luma_key`, `luma_inverse_key`, `red_screen_key`, `blue_key`, `luma_folded`, `soft_luma`, `show_matte`, `show_invert_matte`, `mask_transparent`, `expand_soft_red`, `alpha_offset_fade`.
- Fuel: 5 linear passes; worst case ~32 alpha taps/pixel, defaults skip choke/blur loops. RGBA8, same dimensions.
