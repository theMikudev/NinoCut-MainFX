---
name: mainfx-universe-multitone
description: mainfx-universe-multitone usage notes for the NinoCut MainFX suite.
---

# MultiTone

Clean-room remake of Universe MultiTone (`com.themikudev.mainfx.universe_multitone`, catalog `fx-rg-universe-multitone`): maps luminance contrast into a two- or three-color palette while preserving source alpha.

## Controls and defaults

- `color_scheme`: `Duotone` (default) or `Tritone`. Non-animatable.
- `contrast`: 0..100, default 50 (neutral). Lower flattens (14.3 is a soft solarized look); 90 gives strong separation. Animatable.
- `midpoint`: 0..100, default 50 (neutral). Higher moves tones toward Shadow, lower toward Highlight. Animatable.
- `highlight`, `midtone`, `shadow`: colors, defaults `#ffffff`, `#808080`, `#000000`. `midtone` is used only in Tritone mode.

## Presets

- `neutral_duotone` - neutral black-and-white mapping.
- `zinnia` - warm Tritone at the documented Contrast 14.3.
- `red_white_blue` - red highlights, white midtones, blue shadows.
- `solarized_duotone` - amber highlights and deep blue shadows at Contrast 90.
- `cyanotype`, `sepia_vintage`, `neon_nights`, `soft_pastel` - additional stylized Tritone/Duotone looks.

## Tips

- Use Duotone for posterized/duotone stills and Tritone for split-tone grades.
- Animate `contrast` or `midpoint` with ease keyframes for tonal reveals.
- Alpha is preserved and RGB stays premultiplied. Transparent pixels remain transparent.
- Fuel: one direct per-pixel pass, no loops or extra samples.
