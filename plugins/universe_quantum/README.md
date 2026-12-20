# Quantum (Universe)

NinoCut MainFX effect `com.themikudev.mainfx.universe_quantum`, a clean-room remake of the Maxon / Red Giant **Universe** Blurs and Glows effect Quantum (vendor help page: <https://help.maxon.net/rg/en-us/Content/html/Blurs-and-Glows-quantum.html>). Not affiliated with or endorsed by Maxon / Red Giant. Implemented only from the public help-page description in the local research notes; no third-party code was used.

## Behavior

- **Emission:** the selected Input Channel is gated by Threshold with a soft ramp (Threshold Softness plus part of Threshold Blur).
- **Streaks:** each enabled glow takes two nearest samples along the line from the pixel toward Position (at 38% and 80% of `Streak Length * Glow Length`, 0.75 * max(width,height) reach). Negative Streak Length samples the opposite direction. Colors come from the glow's Shadows -> Midtones -> Highlights swatches keyed by local emission.
- **Shimmer:** a looped 3D value-noise fractal evaluated on periodic ray-direction coordinates (`cos(ray)`, `sin(ray)`) at phase `fract(time / Loop Duration)` modulates reach and intensity; Scale, Complexity and Animation Speed shape the loop.
- **Post Glow / Inner Glow:** Post Glow takes a center plus one diagonal tap on highlights above Glow Threshold; Inner Glow taps the center with a threshold lowered by Inner Radius and tints by Inner Glow Color. Both are gated by the Mask.
- **Mask:** elliptical or rectangular shape around Mask Position with rotation, width/height (percent of frame), linked dimensions, feather ramp and Invert. Show Masked Area tints the active area red.
- **Composite:** glow is blended over the source (scaled by Source Opacity) using Screen, Add, Normal, Lighten or Overlay; Quantum Opacity scales the glow stack. Output alpha grows with the glow and RGB is clamped to alpha (premultiplied RGBA8).
- **Early-out:** when Quantum Opacity, Post Glow Mix and Inner Glow Mix are all 0 and Show Masked Area is off, the shader returns source * Source Opacity without sampling glows.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| position | vec2 | [0.5,0.5] | - | Main | Point the light trails radiate toward/from, in normalized layer coordinates (0..1). May lie off-frame to set the streak angle. |
| input_channel | enum | "Alpha" | Alpha, Luminance, Lightness, Red, Green, Blue | Main | Layer channel the glow emanates from. Alpha has little effect on opaque footage; Luminance or Lightness is usually stronger. |
| threshold | float | 0 | 0..100 % | Main | Emission level above which highlights are picked up by the glow (0..100% mapped to 0..1). |
| threshold_softness | float | 20 | 0..100 % | Main | Softness of the threshold boundary: ramp half-width = Softness/100 * 0.5. |
| threshold_blur | float | 10 | 0..100 % | Main | Softens the picked-up edge before streaking. Clean-room: widens the emission ramp (up to +0.4) and biases streak taps further out. |
| streak_length | float | 50 | -100..100 % | Main | Reach of rays between the layer and Position as a percentage of 0.75 * max(width,height). Negative values sample the opposite direction, reversing the trail. |
| boost_light | float | 35 | 0..100 % | Main | Overall brightness multiplier of the accumulated glows (0..100% -> 0..1.5x). |
| glow1_enable | bool | true | bool | Glow 1 | Toggles Glow 1, the longest/tightest trail. |
| glow1_length | float | 100 | 0..100 % | Glow 1 | How far along Streak Length Glow 1 reaches. |
| glow1_intensity | float | 70 | 0..100 % | Glow 1 | Brightness of Glow 1; higher values make the glow layer stronger (clean-room mapping of the vendor's intensity note). |
| glow1_highlights | color | "#ffffff" | - | Glow 1 | Core/highlight color of Glow 1's color map. |
| glow1_midtones | color | "#66ccff" | - | Glow 1 | Midtone color of Glow 1's color map. |
| glow1_shadows | color | "#1030ff" | - | Glow 1 | Shadow/outer color of Glow 1's color map. |
| glow2_enable | bool | true | bool | Glow 2 | Toggles Glow 2, the medium trail. |
| glow2_length | float | 65 | 0..100 % | Glow 2 | How far along Streak Length Glow 2 reaches. |
| glow2_intensity | float | 50 | 0..100 % | Glow 2 | Brightness of Glow 2. |
| glow2_highlights | color | "#ffffff" | - | Glow 2 | Highlight color of Glow 2. |
| glow2_midtones | color | "#ff66d9" | - | Glow 2 | Midtone color of Glow 2. |
| glow2_shadows | color | "#7a10ff" | - | Glow 2 | Shadow color of Glow 2. |
| glow3_enable | bool | true | bool | Glow 3 | Toggles Glow 3, the shortest hot trail. |
| glow3_length | float | 35 | 0..100 % | Glow 3 | How far along Streak Length Glow 3 reaches. |
| glow3_intensity | float | 45 | 0..100 % | Glow 3 | Brightness of Glow 3. |
| glow3_highlights | color | "#fffbe0" | - | Glow 3 | Highlight color of Glow 3. |
| glow3_midtones | color | "#ffb020" | - | Glow 3 | Midtone color of Glow 3. |
| glow3_shadows | color | "#ff3010" | - | Glow 3 | Shadow color of Glow 3. |
| shimmer_amount | float | 0 | 0..100 % | Shimmer | How strongly the fractal shimmer modulates ray length and intensity (0 = off). |
| shimmer_scale | float | 3 | 0.1..20 | Shimmer | Fractal scale; higher values give thinner rays, lower values wider rays. |
| shimmer_complexity | int | 3 | 1..5 | Shimmer | Fractal granularity (1..5): lower gives fewer rays, higher more rays. |
| shimmer_speed | float | 100 | 0..400 | Shimmer | Speed of the fractal shimmer evolution across the loop (0..400). |
| shimmer_loop | float | 2 | 0.05..30 s | Shimmer | Duration of one looped shimmer cycle in seconds; the fractal phase repeats every loop. |
| postglow_threshold | float | 50 | 0..100 % | Post Glow | Highlight level above which the post glow picks up source pixels. |
| postglow_mix | float | 0 | 0..100 % | Post Glow | Opacity of the post glow layered over the streaks (0 = off). |
| postglow_radius | float | 15 | 0..100 % | Post Glow | Size of the post glow sampling offset relative to frame size (2-tap clean-room bloom). |
| inner_radius | float | 30 | 0..100 % | Post Glow | Scales the inner glow's threshold inward, letting it pick up dimmer source pixels (100% = threshold lowered by 80%). |
| inner_mix | float | 0 | 0..100 % | Post Glow | Opacity of the inner glow onto the source (0 = off). |
| inner_color | color | "#ffffff" | - | Post Glow | Tint color of the inner glow. |
| use_mask | bool | false | bool | Mask | Enable to constrain the glow to the mask shape. |
| show_masked_area | bool | false | bool | Mask | Preview: tints the area currently affected by the mask red. |
| mask_shape | enum | "Elliptical" | Elliptical, Rectangular | Mask | Mask shape used to constrain the glow. |
| mask_position | vec2 | [0.5,0.5] | - | Mask | Mask center in normalized layer coordinates (0..1). |
| mask_width | float | 50 | 0..200 % | Mask | Mask width as a percentage of frame width. |
| mask_height | float | 50 | 0..200 % | Mask | Mask height as a percentage of frame height; ignored while Link Width/Height is on. |
| link_width_height | bool | true | bool | Mask | When on, Mask Height follows Mask Width (as a percentage of the frame). |
| mask_rotation | float | 0 | -360..360 deg | Mask | Rotation of the mask shape around its center. |
| mask_feather | float | 20 | 0..100 % | Mask | Edge softness of the mask (0 = hard edge, 100 = wide gradient). |
| invert_mask | bool | false | bool | Mask | When on, the glow is constrained outside the mask shape instead of inside. |
| quantum_opacity | float | 100 | 0..100 % | Composite | Opacity of the glow/streak layer over the source. |
| source_opacity | float | 100 | 0..100 % | Composite | Opacity of the source layer underneath the glow. |
| blend_mode | enum | "Screen" | Screen, Add, Normal, Lighten, Overlay | Composite | Blend mode compositing the Quantum glow result with the source. The vendor's full list is unpublished; these five standard modes are clean-room choices. |

## Inputs and output

No extra inputs; the effect is applied to the source layer.

- Output formats: `rgba8`; dimensions: `same`.

## Presets

| Preset | Description | Key values |
| --- | --- | --- |
| blue_hyperstreak | Long cyan-blue light trails with soft shimmer and a gentle boost. | streak_length=70, boost_light=45, shimmer_amount=25, shimmer_scale=3, blend_mode="Screen" |
| magenta_warp | Hot magenta/violet trails with stronger shimmer and additive punch. | streak_length=95, boost_light=60, glow1_midtones="#ff66d9", glow1_shadows="#7a10ff", glow2_midtones="#ffb060", glow2_shadows="#ff2050", glow3_length=55, shimmer_amount=50, shimmer_scale=2, blend_mode="Add" |
| luminous_title | Luminance-driven trails for bright titles with inner glow bloom. | input_channel="Luminance", threshold=35, threshold_softness=30, threshold_blur=20, streak_length=35, boost_light=30, postglow_mix=35, postglow_radius=12, inner_mix=25, inner_radius=40 |
| reverse_amber | Negative Streak Length samples the opposite side with warm amber tones. | streak_length=-60, boost_light=40, glow1_midtones="#ffb020", glow1_shadows="#ff3010", glow2_midtones="#ffe080", glow2_shadows="#ff7000", glow3_length=25 |
| masked_halo | Glow restricted to an elliptical feathered mask around the upper center. | use_mask=true, mask_position=[0.5,0.42], mask_width=62, mask_shape="Elliptical", mask_feather=45, streak_length=55, boost_light=40, shimmer_amount=20 |
| inverted_soft_trail | Rectangular inverted mask keeps the faint outer glow with soft Normal blending. | use_mask=true, invert_mask=true, mask_shape="Rectangular", mask_width=45, mask_feather=35, streak_length=40, boost_light=25, blend_mode="Normal", quantum_opacity=70 |

## Notes and approximations

- Clean-room from the public help-page description only. Undocumented defaults/ranges (positions, thresholds, glow lengths/intensities, color swatches, shimmer values, mask values) and the vendor's Color Map preset names are approximated with documented defaults; five standard Blend Modes are offered because the vendor list is unpublished.
- Tap budget: 6 streak emission taps + 2 post-glow taps + 1 inner-glow tap = 9 nearest samples of the source, plus the source pixel itself. Every emission sample evaluates the Input Channel (up to 4 source reads), so fuel use is higher than the raw tap count. HD frames are near the default fuel budget; prefer disabling unused glows or using lower resolutions for heavy parameter combinations.
