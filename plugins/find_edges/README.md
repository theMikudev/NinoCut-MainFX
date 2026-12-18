# Find Edges

NinoCut MainFX effect com.themikudev.mainfx.find_edges.

Runs a 3x3 Sobel gradient over Rec.709 luminance of straight RGB neighbors (premultiplied neighbors are unpremultiplied with their sampled alpha; bilinear/clamped sampling). With Invert off, flat areas are white and edges are dark lines (value = 1 - gradient magnitude); with Invert on, edges are bright on black (value = magnitude). The grey edge result is premultiplied by unchanged alpha and blended with the original by Blend With Original (0 = effect, 100 = original).

## After Effects reference
After Effects 27.0.1 -> Stylize -> Find Edges (catalog fx-native-find-edges: Invert, Blend With Original). NinoCut defaults: invert false, blend 0. Adobe does not document the exact edge kernel; Sobel on Rec.709 luminance is a NinoCut implementation choice.

## Parameters
| Name | Type | Default | Range | Description |
| --- | --- | --- | --- | --- |
| invert | bool | false | bool | Dark edges on white (off) vs bright edges on black (on). |
| blend_with_original | float | 0.0 | 0..100 (%) | 0 = effect, 100 = original. |
