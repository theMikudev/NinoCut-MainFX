# Scatter

NinoCut MainFX effect `com.themikudev.mainfx.scatter` (After Effects 27.0.1 Stylize, native Scatter, catalog `fx-native-scatter`).

Scatter redistributes the pixels of a layer randomly within the same general area as their original positions, creating a blurry or smeared appearance without changing the color of each individual pixel. Grain restricts scattering to a horizontal or vertical direction or allows all directions (None); Scatter Randomness and Randomize Every Frame control how the scatter pattern changes over time. Output is `rgba8`, same dimensions, premultiplied RGBA.

## Inputs

None (uses `source` only).

## Formula (explicit NinoCut definition)

Adobe documents the effect's behavior (pixels are redistributed randomly but stay in the same general area, keep their individual colors; Grain None/Horizontal/Vertical; Scatter Randomness and Randomize Every Frame) but not the numeric range, defaults or the redistribution algorithm. NinoCut uses a deterministic gather (jittered lookup) model, evaluated per output pixel `(x, y)`:

1. **Effective seed:** `seed = Scatter Randomness + (Randomize Every Frame ? frame * 97 : 0)`. With Randomize Every Frame off the pattern is identical on every frame; with it on, the pattern changes every frame.
2. **Hashes:** `h1 = hash3(x * 0.917 + 1.3, y * 0.613 + 7.7, seed * 1.37 + 3.0)` and `h2 = hash3(x * 0.713 + 5.9, y * 0.823 + 2.3, seed * 2.11 + 11.0)`, both in `[0, 1)`. `A = clamp(Scatter Amount, 0, 100)` pixels.
3. **Jitter offset** `(dx, dy)`:
   - **Grain = None** (all directions): uniform disk of radius A: `r = sqrt(h1) * A`, `angle = h2 * 2*pi`, `dx = r * cos(angle)`, `dy = r * sin(angle)`.
   - **Grain = Horizontal:** `dx = (h1 * 2 - 1) * A`, `dy = 0`.
   - **Grain = Vertical:** `dx = 0`, `dy = (h1 * 2 - 1) * A`.
4. **Source lookup:** the premultiplied source RGBA is sampled nearest-neighbor (filter 0, clamp wrap) at continuous coordinate `(x + dx, y + dy)`, i.e. the nearest pixel center. Pixels near the frame edge clamp to the border pixels. Each output pixel therefore copies one intact source pixel (color and alpha unchanged), never blending colors. At Scatter Amount 0 the offset is zero and the exact source is returned.

## Defaults and NinoCut choices

Adobe does not publish numeric defaults or ranges for Scatter. NinoCut defaults: Scatter Amount 10 px (range 0..100 px), Grain None, Scatter Randomness 1 (seed range 0..9999), Randomize Every Frame off. Scatter Randomness is implemented as the integer seed of the scatter hash; animating it or enabling Randomize Every Frame changes the pattern over time.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| scatter_amount | float | 10 | 0..100 (pixels) | Maximum pixel radius that each output pixel is displaced from: the source lookup is jittered by up to +/- Scatter Amount horizontally/vertically (Horizontal/Vertical) or uniformly inside a disk of that radius (None). 0 returns the exact source. |
| grain | enum | "None" | None, Horizontal, Vertical | Direction in which pixels are scattered: None scatters in all directions (uniform disk), Horizontal restricts jitter to the X axis, Vertical restricts jitter to the Y axis. |
| scatter_randomness | int | 1 | 0..9999 | Random seed of the scatter pattern. Changing it redistributes the jitter; keyframing it changes the scatter over time. Combined with Randomize Every Frame the hash seed advances by frame * 97. |
| randomize_every_frame | bool | false | bool | When true the scatter pattern changes every frame (seed = Scatter Randomness + frame * 97) so the scattering animates without keyframes. |

## Presets

- **default**: 10 px scatter in all directions, seed 1, static across frames.
- **subtle_2d**: Gentle 3 px scatter in all directions for a light grainy smear.
- **light_2d**: 6 px two-dimensional scatter.
- **heavy_2d**: Strong 25 px scatter in all directions.
- **extreme_2d**: Maximum-style 60 px scatter over the whole region for a dissolved smear.
- **horizontal_streak**: 18 px horizontal-only scatter producing sideways streaks.
- **vertical_streak**: 18 px vertical-only scatter producing downward/upward streaks.
- **subtle_horizontal**: Fine 4 px horizontal scatter for subtle edge noise.
- **animated_random**: 12 px two-dimensional scatter that changes every frame (seed advances with frame).
- **alt_seed**: 14 px two-dimensional scatter with seed 42 for a different fixed pattern.

## Limits and edge cases

- **Gather model, not forward splatting:** each output pixel pulls one nearest source pixel from within the jitter radius. This matches the documented "pixels keep their individual colors" behavior and needs a single nearest lookup per pixel; it does not simulate collisions between scattered particles (a source pixel may be sampled zero, one or several times).
- **Clamped edges:** samples beyond the frame edge read the border pixel (no wrap-around), so content never leaves the frame.
- **Nearest sampling:** fractional jitter offsets resolve to the nearest pixel center, preserving crisp pixel copies; there is no bilinear color mixing.
- **Animation:** with Randomize Every Frame on, the seed advances by 97 per frame; the scatter also responds to keyframed Scatter Amount and Scatter Randomness.
- **Fuel:** two hash3 evaluations and one nearest lookup (4 channel reads) per pixel; fixed cost, no loops.
