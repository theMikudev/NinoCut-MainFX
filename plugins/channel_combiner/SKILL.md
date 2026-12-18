---
name: mainfx-channel-combiner
description: mainfx-channel-combiner usage notes for the NinoCut MainFX suite.
---

# Channel Combiner

Use `com.themikudev.mainfx.channel_combiner` (AE Channel Combiner) to extract/remap channels, view channels as grayscale, convert RGB/HLS/YUV channel representations, or pull values from an optional second layer. Params: `use_second_layer` (default false; when true pass `--effect-input second_layer=layer.png`, sampled 1:1 bilinear clamp; missing reads transparent black), `from` (multichannel: RGB to RGB, RGB to HLS, HLS to RGB, RGB to YUV, YUV to RGB; scalar: Red, Green, Blue, Alpha, Hue, Lightness, Saturation, Saturation Multiplied, Min RGB, Max RGB), `to` (Red/Green/Blue/Alpha/Hue/Lightness/Saturation; Red Only/Green Only/Blue Only/Alpha Only/Hue Only/Lightness Only/Saturation Only; ignored by multichannel From), `invert` (flip scalar v to 1-v before To, or mapped RGB outputs; never alpha), `solid_alpha` (force alpha 1 after mapping). Defaults: Use 2nd Layer off, From Red, To Red Only, Invert off, Solid Alpha off. Saturation Multiplied = HSL S * min(maxRGB, 1-minRGB). Lightness Only writes grayscale (v,v,v); Alpha Only writes white straight RGB with alpha=v. Output premultiplied. Presets include red_grayscale, green_grayscale, blue_grayscale, saturation_multiplied_matte, hue_rainbow, alpha_from_luma, rgb_to_hls, hls_to_rgb, rgb_to_yuv, yuv_to_rgb and second_layer_* (supply second_layer).
