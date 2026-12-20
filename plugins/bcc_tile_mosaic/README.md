# BCC Tile Mosaic

NinoCut MainFX effect `com.themikudev.mainfx.bcc_tile_mosaic` - a clean-room, single-pass remake of the documented Boris FX Continuum 2027 effect **BCC Tile Mosaic** (BCC Art Looks), implemented only from public research notes and published control descriptions. No Boris FX source code, binaries or presets were used.

## Behavior

The documented purpose of BCC Tile Mosaic is to emulate an image formed from cut ceramic or glass tiles, with symmetric grid tiles or random ragged cut shapes controlled by Shape, grout gaps, an optional embossed bevel and surface noise.

### Clean-room model

1. **Grid**: `tx = clamp(tile_size_x, 4, 512)`, `ty = lock_to_scale_x ? tx : clamp(tile_size_y, 4, 512)`; cell coordinates `u = (x+0.5)/tx`, `v = (y+0.5)/ty`.
2. **Ragged Shape** (early-out at Shape = 0): shifts in cell units `du = rag * ((noise2(v*1.15 + seed*0.37 + 3.1, 2.7, seed+1) - 0.5) * 0.8 + (noise2(v*3.9 + 9.1, 5.3, seed+2) - 0.5) * 0.35)` and `dv = rag * ((noise2(u*1.15 + seed*0.53 + 7.7, 8.9, seed+3) - 0.5) * 0.8 + (noise2(u*3.9 + 4.3, 1.9, seed+4) - 0.5) * 0.35)` with `rag = shape/100 * 0.62`. Vertical seams thus bend with y and horizontal seams with x (jagged cut tiles); 0 remains a perfect square grid.
3. **Tile colour**: cell index `(floor(u+du), floor(v+dv))`; the tile centre is mapped back to source coordinates `((ci+0.5-du)*tx-0.5, (cj+0.5-dv)*ty-0.5)` and sampled once with nearest filtering (clamp edges); premultiplied colour is un-premultiplied to straight RGB (zero when alpha <= 0.00001).
4. **Grout**: edge distances `ex = (0.5-|fract(u+du)-0.5|)*tx`, `ey = (0.5-|fract(v+dv)-0.5|)*ty`, `ed = min(ex, ey)`; tile mask `smoothstep(gap/2 - 0.75, gap/2 + 0.75, ed)` (1 on tiles, 0 in grout; gap 0 = all tiles). Output = `mix(tile_gap_color, tile_rgb, mask)`.
5. **Emboss** (Emboss On, Relief > 0, tile pixels only): bevel width `bw = clamp(0.14*min(tx,ty), 1, 24)` px; `bev = clamp(1 - ed/bw, 0, 1)`; outward edge normal dotted with the light vector `(cos direction, sin direction)` (y-down degrees, default 225 = upper-left): `nrm = ex < ey ? sign(fu)*lx : sign(fv)*ly`; `delta = nrm * bev * relief/100 * (0.25 + 1.25*contrast/100) * tilemask`; each channel becomes `clamp(c*(1 + 0.9*delta) + 0.18*delta, 0, 1)`.
6. **Noise grit** (Amount > 0, tile pixels only): `g = noise2(x/size*0.9 + seed*3.1, y/size*0.9 + seed*5.7, seed*1.9 + 11) - 0.5`; adds `g * amount/100 * 0.6 * tilemask` to tile RGB.
7. **Alpha and Mix**: source alpha is preserved; RGB is premultiplied by it, then **Mix With Original** `k`: output premultiplied RGB = `mix(result*alpha, source_premul, k)`, alpha = source alpha.

All numeric curves (seam noise, rag amplitude, grout edge width, bevel width/profile, emboss gain, grit scale) are clean-room approximations. GPU Rendering, Mocha/PixelChooser and Compare Mode are shared Continuum controls and are not implemented.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| seed | int | 1 | 0..9999 | Seam and grit noise seed. |
| shape | float | 30 | 0..100 % | 0 = square grid; higher = more jagged seams. |
| lock_to_scale_x | bool | false | - | Use Tile Size X for both axes. |
| tile_size_x / tile_size_y | float | 64 / 64 | 4..512 px | Tile width / height. |
| tile_gap_width | float | 4 | 0..64 px | Grout width. |
| tile_gap_color | color | "#808080" | - | Grout color. |
| direction | float | 225 | 0..360 deg | Light direction (y-down; 225 = upper-left). |
| relief | float | 30 | 0..100 % | Bevel height / emboss depth. |
| contrast | float | 50 | 0..100 % | Emboss light multiplier 0.25 + 1.25*c/100. |
| emboss_on | bool | true | - | Enable edge bevel emboss. |
| noise_amount / noise_size | float | 8 / 2 | 0..100 % / 0.5..64 px | Surface grit amount and cell size. |
| mix_with_original | float | 0 | 0..100 % | 0 = tiles, 100 = source. |

## Presets

| Preset | Description | Key settings |
| --- | --- | --- |
| ceramic_grid | Clean square ceramic tiles, light grout, soft bevel. | shape 0, 64x64, gap 5 #d8d0c0, relief 35, contrast 55 |
| glass_tiles | Large smooth glass tiles, dark thin grout, strong bevel. | shape 15, 96x96, gap 3 #1a1a1a, relief 60, noise 0 |
| ragged_stone | Jagged hand-cut stone, deep grout, gritty surface. | shape 75, 72x72, gap 8 #3b3630, relief 50, noise 25 |
| mosaic_small | Small tesserae with cream grout. | shape 20, 24x24, gap 2 #f0e6d2, noise 10 |
| wide_bricks | Rectangular brick layout with thin mortar. | 128x48, gap 6 #c9c2b6, shape 10 |
| flat_groutless | Pure square mosaic, no gaps, emboss or grit. | shape 0, 48x48, gap 0, emboss off, noise 0 |
| locked_squares | Square tiles locked to Tile Size X, crisp dark grout. | lock true, 40 px, gap 4 #222222, shape 5 |

## Fuel budget and verified limits

SDK 1.8.0 budget: `min(2,000,000,000, 200,000,000 + width*height*1024)`. Constant per-pixel work: one nearest source tap (4 scalar fetches) for the tile colour; Shape > 0 adds 4 `noise2` calls (2 early-out at Shape 0), Noise Amount > 0 adds 1 `noise2` call (early-out at 0), Emboss On is closed-form math. No loops, no buffers, no extra inputs, no extra passes. Build validation with SDK 1.8.0 `Build.exe --check` and build pass; render validation is performed by the suite harness.
