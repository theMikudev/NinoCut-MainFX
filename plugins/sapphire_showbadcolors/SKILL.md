---
name: mainfx-sapphire-showbadcolors
description: mainfx-sapphire-showbadcolors usage notes for the NinoCut MainFX suite.
---

# ShowBadColors

Use `com.themikudev.mainfx.sapphire_showbadcolors` (catalog `fx-sapphire-showbadcolors`) for the clean-room Sapphire 2027 ShowBadColors effect: flags pixels outside channel, luma, chroma or per-channel RGB ranges.

- Defaults: Min 0, Max 1, Min/Max Luma 0/1, Min/Max Chroma 0/1, Min Rgb [0,0,0], Max Rgb [1,1,1], High Color [1,0,0], Low Color [0,0,1], Output Matte off, Invert Matte off. Defaults are an exact identity for RGBA8 input (neutral early-out).
- Formula: straight source RGB `S` (premultiplied input unpremultiplied by alpha); `Y = 0.2126R + 0.7152G + 0.0722B`; chroma `C = max(R,G,B) - min(R,G,B)`. High if any channel > Max, any channel > matching Max Rgb component, `Y > Max Luma`, or `C > Max Chroma`. Low if any channel < Min, any channel < matching Min Rgb component, `Y < Min Luma`, or `C < Min Chroma`. High precedence over Low. Bad pixels become High Color / Low Color (premultiplied by source alpha, alpha unchanged); good pixels pass through.
- Output Matte on: RGB = white for bad pixels, black for good pixels, alpha = 1; Invert Matte flips so black marks bad pixels. Invert Matte has no effect unless Output Matte is on.
- Presets: `default_identity`, `broadcast_legal`, `chroma_warnings`, `channel_clip_check`, `matte_bad_pixels`, `matte_inverted_crush`.
- Caps: all scalar range values 0..1, colors 0..1. Output premultiplied RGBA8, same dimensions. No extra inputs or mask controls (none documented). Clean-room chroma definition and precedence documented in README.md. Pure per-pixel shader, zero taps.
