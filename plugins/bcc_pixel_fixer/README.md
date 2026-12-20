# BCC Pixel Fixer

NinoCut MainFX effect `com.themikudev.mainfx.bcc_pixel_fixer` - a clean-room, single-pass remake of the documented Boris FX Continuum 2027 effect **BCC Pixel Fixer** (catalog `fx-bcc-bcc-image-restoration-bcc-pixel-fixer`, category BCC Image Restoration), implemented only from public research notes and published control descriptions. No Boris FX source code, binaries or presets were used.

## Behavior

The docs describe BCC Pixel Fixer as fixing bad pixels caused by camera sensors, with **Use Shape 1 for All**, **Blur Tuning**, **Point 1 Enable**, **Point 1**, Size controls (**Lock**, **X**, **Y**), and **More Points** containing points 2-10. Size Y "controls the number of pixels to be erased on each side of the bad pixel", is locked to X by default, and pushing past 5-6 "will usually show an obvious box in the render". No algorithm, defaults or ranges are published.

### Clean-room model

1. **Neutral early-outs**: if no point is enabled, or the pixel is fully transparent (`alpha <= 0.00001`), channels stay at the source values. Each point is also skipped without sampling when its enable is false or the pixel lies outside its patch.
2. **Points**: each enabled `Point i` is `vec2` normalized layer coordinates multiplied by `width/height` (clamped -0.5..1.5). Point 1 is enabled by default at [0.5,0.5]; points 2-10 are disabled by default and placed at distinct starting positions.
3. **Sizes**: `Size i X/Y` are integer radii in pixels, 1..24 (clean-room cap). `Lock Size X/Y` (default on) forces every point's Y radius to its X radius; turn it off for separate elliptical radii. `Use Shape 1 for All` (default off) makes every enabled point use Point 1's X and Y radii and ignores the per-point sizes of points 2-10.
4. **Patch footprint**: for a pixel center `(x+0.5, y+0.5)`, `r = hypot((x+0.5-px)/SizeX, (y+0.5-py)/SizeY)` around the point `(px,py)`. Mask = `1 - smoothstep(1.0, 1.25, r)`: pixels inside normalized radius 1.0 are fully repaired; the ring from 1.0 to 1.25 feathers smoothly to zero; pixels beyond 1.25 are untouched. The ellipse covers about Size X/Y pixels on each side of the point.
5. **Background fill**: four nearest source samples are taken at `(px -/+ ox, py)` and `(px, py -/+ oy)`, where `ox = 1.26*SizeX + 1.5 + 4*BlurTuning/100` and `oy = 1.26*SizeY + 1.5 + 4*BlurTuning/100`. This places the taps just outside the feathered patch and lets Blur Tuning widen the background average (the clean-room interpretation of "blurring the background image around the bad spot"). RGB fill is the average of those four premultiplied samples, multiplied by the center's alpha and blended into the center by the patch mask; alpha is preserved from the center.
6. **Order**: points 1 to 10 are evaluated in order. Overlapping enabled points blend sequentially, so later points build on earlier fills. Every point block is unrolled in the DSL so disabled points cost only a boolean branch and pixels outside a spot do no sampling.

No `gpu_rendering` control is exposed because the Pixel Fixer documentation page does not list one. Host-level Mocha/PixelChooser masks, Compare Mode and Beat Reactor are not implemented.

## Clean-room approximations and limits

- BCC does not publish the hidden repair algorithm or whether the patch is square. This remake uses an elliptical patch with a 25% smooth edge (instead of a hard box) and four axial background taps. That is an approximation of "erased on each side" and of "blurring the background image around the bad spot"; for large sizes the fill can still look like a soft box, as the vendor docs warn.
- The four fill samples sit on the horizontal/vertical axes only, at a distance set by size and Blur Tuning; there is no full 2D background blur or frequency reconstruction.
- Points 2-10 have separate Size X/Y entries; Lock Size X/Y links each Y to its own X, and Use Shape 1 for All forces Point 1's X/Y on all points. There is no per-point lock toggle.
- Default coordinates, default sizes, the 1..24 px cap, the 25% feather and Blur Tuning mapping are clean-room choices. Alpha is preserved; RGB is replaced in premultiplied form.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| use_shape_1_for_all | bool | false | - | Reuse Point 1's size for every enabled point. |
| blur_tuning | float | 50 | 0..100 % | Moves the four background fill taps up to 4 px farther out. |
| lock_size_xy | bool | true | - | Links every Size Y to its Size X. |
| point_1_enable | bool | true | - | Enable repair point 1. |
| point_1 | vec2 | [0.5, 0.5] | normalized, clamped -0.5..1.5 | Position of point 1. |
| size_1_x / size_1_y | int | 2 / 2 | 1..24 px | Repair radii for point 1 (Y follows X while locked). |
| point_2_enable..point_10_enable | bool | false | - | Enable points 2-10. |
| point_2..point_10 | vec2 | [0.35,0.35], [0.65,0.35], [0.35,0.65], [0.65,0.65], [0.2,0.5], [0.8,0.5], [0.5,0.2], [0.5,0.8], [0.5,0.65] | normalized, clamped -0.5..1.5 | Positions of points 2-10. |
| size_2_x..size_10_x, size_2_y..size_10_y | int | 2 | 1..24 px | Per-point repair radii; Y follows X while locked and both are overridden by Shape 1 when Use Shape 1 for All is on. |

## Presets

| Preset | Description | Key settings |
| --- | --- | --- |
| center_hot_pixel | Single 2 px repair at center. | point 1 [0.5,0.5], size 2, blur 50 |
| off_center_dust_spot | One elliptical 5x3 dust spot. | point 1 off, point 2 [0.42,0.38], size 5x3, lock off |
| vertical_hot_line | Three 1 px spots on a vertical line. | points 1-3 [0.5,0.4/0.48/0.56], size 1x1, lock off |
| dust_cluster | Four medium quadrant spots. | points 1-4, sizes 4/3/3/4, blur 60 |
| same_shape_all_points | Five repairs all using Shape 1. | Use Shape 1 for All on, Point 1 size 3, points 1-5 |
| wide_soft_spot | Large 8x6 center spot, high blur. | point 1 size 8x6, blur 85, lock off |
| zero_blur_tight_patch | Tight patch with closest background taps. | point 1 size 2x2, blur 0 |

## Fuel and performance

SDK 1.8.0 budget per image call is `min(2,000,000,000, 200,000,000 + width*height*1024)` (about 1195 fuel/pixel at 1080x1080). The shader is single-pass with no loops, passes, buffers, extra inputs or state. Pixels outside every active spot and runs with all points disabled do zero sampling; disabled points cost one boolean branch. A pixel inside an active spot performs closed-form ellipse math and, only inside the mask, 4 nearest RGB fill taps (12 scalar fetches; center + 4 taps = 5-tap cap). Because a pixel covered by every enabled point can repeat that work per point, keep only the points you need and keep sizes tight. Build validation uses SDK 1.8.0 `Build.exe --check` / build.

## Files

`marketplace.json`, `effect.ncut`, `README.md`, `SKILL.md`.
