# Displacement Map

NinoCut MainFX effect `com.themikudev.mainfx.displacement_map` (After Effects 27.0.1 Distort, catalog `fx-native-displacement-map`). Output is `rgba8`, same dimensions, premultiplied RGBA.

Displacement Map warps the source layer by sampling a required control map at each pixel and offsetting the source lookup horizontally and vertically by the map's red and green values.

## Required input

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| map | map | yes | Control map supplied with `--effect-input map=<image>`. Red drives horizontal displacement, Green drives vertical displacement; 128 is neutral. |

A declared `map` input with `required: true` makes the CLI/host reject renders without it. The map is sampled bilinearly in its own native pixel coordinate space (verified against NinoCut 1.5.1: extra image inputs are not resampled to the layer size). Map alpha is ignored and stored premultiplied R/G values are used directly. Use an opaque map matching the layer dimensions for predictable results.

## Formula (explicit NinoCut definition)

For each output pixel `(x, y)`:

1. Sample the control map bilinearly at `(x, y)` with wrap mode chosen by Displacement Map Behavior (clamp for Centered/Stretched, repeat for Tiled), giving stored `R, G` in 0..1.
2. Convert to signed displacement: `dx = (2 * R - 1) * Max Horizontal Displacement`, `dy = (2 * G - 1) * Max Vertical Displacement`. Stored value 0 gives maximum negative displacement, 128 (0.5) gives none, 255 (1.0) gives maximum positive displacement, matching the documented 0..255 -> -1..1 behavior.
3. Sample the premultiplied source bilinearly at `(x + dx, y + dy)`:
   - **Wrap Pixels Around on:** repeat wrapping (pixels displaced off one edge appear on the opposite edge). This takes precedence over Expand Output.
   - **Wrap off, Expand Output on:** clamped edge sampling (out-of-bounds coordinates replicate the layer border).
   - **Wrap off, Expand Output off:** pixels whose displaced coordinate falls outside `[0, W-1] x [0, H-1]` (0.0005 px tolerance; coordinates are clamped to the layer before sampling) become transparent `(0, 0, 0, 0)`.
Alpha is displaced together with premultiplied RGB.

## Defaults, ranges and NinoCut choices

Adobe does not document the exact parameter names, numeric defaults or ranges in the consulted sources (the part prose mentions only "the maximum displacement amount"). NinoCut exposes **Max Horizontal Displacement** and **Max Vertical Displacement** (100%). Defaults: 10 px each, Behavior Stretched, Expand Output off, Wrap Pixels Around off. Ranges: -1000..1000 px; Behavior Centered/Stretched/Tiled.

## Displacement Map Behavior limitation (NinoCut DSL)

The DSL samples extra image inputs in their own pixel space and exposes no builtin for extra-input dimensions (only source `width`/`height`). NinoCut therefore defines the behavior enum as map addressing at layer pixel coordinates:

- **Centered** and **Stretched** both sample the map 1:1 at `(x, y)` with clamped edges. They differ in AE only when the map has a different pixel size than the layer; NinoCut cannot detect that difference, so pre-size the control map to the layer (or use Tiled).
- **Tiled** samples at `(x, y)` with repeat wrapping, so a smaller control map repeats at its native pixel period across the layer.

## Expand Output limitation (fixed frame)

Plugin output dimensions are always the source dimensions (`dimensions: "same"`), so NinoCut cannot enlarge the layer bounds as AE does. Fixed-frame interpretation: with Expand Output on, displaced lookups outside the source are clamped to the nearest edge pixel so content stays visible across the whole fixed frame instead of being clipped; with it off, out-of-bounds lookups are transparent. Use Wrap Pixels Around when opposite-edge wrapping is wanted.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| max_horizontal_displacement | float | 10 | -1000..1000 (pixels) | Maximum horizontal displacement in pixels. Map red 0 gives -max (left), 128 gives 0, 255 gives +max (right). |
| max_vertical_displacement | float | 10 | -1000..1000 (pixels) | Maximum vertical displacement in pixels. Map green 0 gives -max (up), 128 gives 0, 255 gives +max (down). |
| displacement_map_behavior | enum | "Stretched" | Centered, Stretched, Tiled | How the control map is addressed. Centered and Stretched sample the map 1:1 at layer pixel coordinates with clamped edges; Tiled repeats the map at its native pixel period. NinoCut cannot read extra-input dimensions, so pre-size the map to the layer when resizing/centering is needed. |
| expand_output | bool | false | bool | Fixed-frame interpretation: when on, out-of-bounds source samples clamp to the layer edge instead of becoming transparent, so displaced content remains visible to the frame edges. |
| wrap_pixels_around | bool | false | bool | When on, source pixels displaced past one edge wrap to the opposite edge (repeat sampling). Takes precedence over Expand Output. |

## Limits

- Max displacements are clamped to -1000..1000 px by the manifest bounds.
- One bilinear map lookup and one bilinear source lookup per pixel (closed form, no loops); fuel use is constant per pixel.
- Strong displacements produce visible bilinear stretching at source edges; there is no multi-tap anti-aliasing.

## Presets

- **default**: 10 px maximum displacement on both axes, stretched map, clipped edges.
- **subtle_centered**: Gentle 6 px distortion with the centered-map behavior.
- **strong_horizontal**: 40 px horizontal-only displacement with wrapped pixels.
- **vertical_ripple**: 32 px vertical-only displacement keeping content visible with Expand Output.
- **wrap_tiles**: 24 px on both axes using a tiled map and wrapped source pixels.
- **expanded_edges**: 16 px on both axes with edge-clamped expansion.
