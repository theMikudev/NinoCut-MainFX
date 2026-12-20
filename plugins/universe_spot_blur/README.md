# Spot Blur (Universe)

NinoCut MainFX effect `com.themikudev.mainfx.universe_spot_blur`, a clean-room remake of the Maxon / Red Giant **Universe** Blurs and Glows effect Spot Blur (vendor help page: <https://help.maxon.net/rg/en-us/Content/html/Blurs-and-Glows-spot-blur.html>). Not affiliated with or endorsed by Maxon / Red Giant. Implemented only from the public help-page description in the local research notes; no third-party code was used.

## Behavior

- **Mask:** the pixel is transformed into mask space around Position, rotated by Angle, and normalised by half of Width/Height (percent of frame dimensions). Ellipse uses radial distance `hypot(nx, ny)`; Rectangle uses `max(|nx|, |ny|)`; distance <= 1 is inside.
- **Feather:** mask weight = `1 - smoothstep(1 - f, 1 + f, d)` with `f = Feather Size/100 * 0.8`; Feather Size 0 gives a hard step. Invert replaces the weight with `1 - weight` so the blur applies outside the shape.
- **Blur:** 9 nearest taps of source RGBA at `d = Blur Size * 0.3` px: center weight 0.24, 4 axis taps weight 0.11 each, 4 diagonal taps weight 0.08 each. Output is `mix(source, blurred, maskWeight)`.
- **Show Mask:** inside the affected area, output is tinted towards red (R lifted toward 0.85 * alpha, G/B scaled to 22%).
- **Early-outs:** `Blur Size <= 0` without Show Mask, or a pixel with zero mask weight, returns the exact source pixel (no blur taps).

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| blur_size | float | 50 | 0..500 px | Spot Blur | Intensity and spread of the blur as a tap-radius scale (0 = no blur; research compares 25 and 250). |
| shape | enum | "Ellipse" | Ellipse, Rectangle | Spot Blur | Mask shape of the spot: ellipse or rectangle. |
| feather_size | float | 20 | 0..100 % | Spot Blur | Softness of the mask edge; 0 gives a hard edge, high values spread the blur transition far beyond the shape (100 = ramp half-width 0.8x shape radius). |
| position | vec2 | [0.5,0.5] | - | Spot Blur | Mask center in normalized layer coordinates (0..1). |
| width | float | 50 | 1..200 % | Spot Blur | Mask width as a percentage of the frame width (50 = half the frame wide). |
| height | float | 50 | 1..200 % | Spot Blur | Mask height as a percentage of the frame height. |
| angle | float | 0 | -180..180 deg | Spot Blur | Rotation of the mask around its center in degrees. |
| invert | bool | false | bool | Spot Blur | When on, the blur occurs outside the mask shape instead of inside. |
| show_mask | bool | false | bool | Spot Blur | Preview: highlights the blurred area in red, like the vendor's Show Mask option. |

## Inputs and output

No extra inputs; the effect is applied to the source layer.

- Output formats: `rgba8`; dimensions: `same`.

## Presets

| Preset | Description | Key values |
| --- | --- | --- |
| soft_spotlight | Classic feathered elliptical center spot with moderate blur. | blur_size=60, shape="Ellipse", feather_size=35, position=[0.5,0.5], width=55, height=55 |
| hard_tile_blur | Hard-edged rectangular region blur, useful for censoring a tile. | blur_size=140, shape="Rectangle", feather_size=0, position=[0.5,0.5], width=40, height=30, angle=0 |
| inverted_focus | Sharp center subject with a blurred elliptical surround. | blur_size=110, shape="Ellipse", feather_size=45, position=[0.5,0.5], width=48, height=62, invert=true |
| rotated_diamond | Rotated square-rectangle spot with strongly feathered edges. | blur_size=180, shape="Rectangle", feather_size=70, angle=45, width=45, height=45 |
| letterbox_band | Wide feathered horizontal band blur across the middle of the frame. | blur_size=220, shape="Rectangle", feather_size=25, width=130, height=22 |
| mask_preview | Shows the blurred region tinted red while also blurring it. | blur_size=80, shape="Ellipse", feather_size=15, position=[0.35,0.4], width=35, height=45, show_mask=true |

## Notes and approximations

- Clean-room from the public help-page description only. The vendor's eight bundled preset names and all numeric defaults/ranges are unpublished, so defaults and ranges here are clean-room choices; the eight vendor presets are approximated by six clean-room presets.
- Compact approximation: the blur is a fixed 9-tap cross+diagonal kernel with nearest sampling and a radius proportional to Blur Size (not a true Gaussian and not iterative), so large sizes look like ghosted copies of the source. Fuel: 9 RGBA taps per affected pixel (~36 source reads) plus 4 reads for the untouched branch; HD frames are comfortable but blur-size extremes are identical in cost.
