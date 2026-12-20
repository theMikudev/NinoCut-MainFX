# Rowbyte TV Pixel

NinoCut MainFX effect `com.themikudev.mainfx.rowbyte_tv_pixel`. Clean-room remake of the documented **Rowbyte TV Pixel** (TV Distortion Bundle) controls from `research/parts/vendor_rowbyte_b.md`; no vendor source or binaries were used. Official defaults, ranges and internal formulas are unpublished, so every value below is an explicit clean-room definition.

## Function

Creates small pixels like an LCD matrix or digital TV screen. The picture is pixelated into a grid of cells sized by Pixel Width and Pixel Height; each cell is rendered as R, G and B subpixel stripes with optional background fill and blend back to the original.

## Behavior and formulas

- **Pixel cell:** `ix = floor(x / pw)`, `iy = floor(y / ph)`, local `lx = x - ix*pw`, `ly = y - iy*ph`, with `pw = clamp(Pixel Width, 2, 64)`, `ph = clamp(Pixel Height, 2, 64)`. The whole cell uses one nearest source sample at its center `((ix+0.5)*pw - 0.5, (iy+0.5)*ph - 0.5)`, clamped at frame edges (premultiplied RGBA).
- **RGB subpixels:** stripe width `sw = pw/3`; stripe index `col = clamp(floor(lx/sw), 0, 2)`; local stripe coordinate `ux = lx - col*sw`. Left stripe (col 0) emits only red `min(cellR * gain, cellA)`; middle (col 1) only green `min(cellG * gain, cellA)`; right (col 2) only blue `min(cellB * gain, cellA)`, where `gain = Subpixel Gain/100` and cell values are the sampled premultiplied channels. Other channels are zero in that stripe.
- **Black matrix gap:** `gap = Subpixel Gap/100`, horizontal margin `gapx = sw*gap/2` on each stripe side, vertical margin `gapy = ph*gap/2` on top and bottom. Coverage uses soft 0.75 px edges: `cx0 = clamp((ux-gapx)/0.75+0.5,0,1)`, `cx1 = clamp(((sw-gapx)-ux)/0.75+0.5,0,1)`, similarly `cy0/cy1` on `ly`; `cov = cx0*cx1*cy0*cy1`. At Subpixel Gap 0 the stripes touch with half-coverage at the first column edge.
- **Compositing:** lit subpixel premultiplied color is `(sr*cov, sg*cov, sb*cov)` with alpha `cellA*cov`. If **Fill Background** is off (documented default) the gaps are transparent. If on, gaps add `BGColor.rgb * BGColor.a * (1-cov)` and `BGColor.a * (1-cov)` alpha. Composite RGB is clamped to composite alpha.
- **Blend w/Original:** premultiplied `mix(pixelResult, source, Blend/100)`; 0 = pixel result, 100 = original.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| `pixel_width` | float | 12 px | 2..64 | Pixel Grid | Width of one RGB pixel cell. |
| `pixel_height` | float | 8 px | 2..64 | Pixel Grid | Height of one RGB pixel cell. |
| `subpixel_gap` | float | 14 % | 0..50 | Pixel Grid | Clean-room black-matrix gap around each stripe. |
| `subpixel_gain` | float | 160 % | 50..300 | Pixel Grid | Clean-room brightness gain for the single lit stripe. |
| `fill_background` | bool | false | — | Background | Fill gaps with BG Color instead of transparency. |
| `bg_color` | color | #000000 | color | Background | Gap fill color (alpha = opacity). |
| `blend_original` | float | 0 % | 0..100 | Mix | 0 = RGB pixel result, 100 = original. |

## Presets

| Preset | Description |
| --- | --- |
| `lcd_rgb_stripes` | Default 12x8 px RGB stripes, 14% gap, 160% gain. |
| `crt_sharp_pixels` | Sharp 4x4 px triads with narrow gap and bright stripes. |
| `led_wall` | Coarse 14x14 px cells over near-black filled matrix. |
| `retro_rgb_tv` | Chunky 24x16 px cells, wide gap, dark filled matrix. |
| `transparent_overlay` | Fine 8x6 px transparent-gap pixels blended into the source. |
| `bold_macro_pixels` | Bold 40x24 px cells with opaque black matrix. |
| `subtle_lcd_screen` | Fine 3x3 px screen-door pixels blended half-way with the source. |

## Clean-room definition, limits and approximations

- **Defaults/ranges:** documented publicly only as adjustable with gaps transparent by default and Fill Background/BG Color/Blend controls; concrete Pixel Width 12 px, Pixel Height 8 px, Fill Background off, BG Color #000000, Blend 0% and the clean-room controls `subpixel_gap` (14%) and `subpixel_gain` (160%) are chosen here.
- **Approximations:** each pixel cell contains three vertical RGB stripes rendered from one nearest cell-center sample; no real LCD aperture shape, phosphor simulation, subpixel-specific resolution scaling, or optical glow. Brightness compensation for single-channel subpixels is the explicit `subpixel_gain` control. Antialiasing is a 0.75 px linear edge. Alpha is cell alpha inside lit stripes, so transparent source cells stay transparent even when Fill Background is on (gaps still fill).
- **Not implemented:** vendor registration/watermark, display-specific color spaces/primaries, motion blur, undocumented factory presets. **Fidelity:** clean-room approximation, not pixel-identical to Rowbyte.
- **Performance / fuel:** single shader, no passes/loops. Exactly 4 nearest source taps (cell center R, G, B, alpha), analytic stripe coverage with 8 clamps, one optional color fill. Output RGBA8 source-sized. Budget: `min(2,000,000,000, 200,000,000 + width*height*1024)`; no CLI renders were run in this wave.
- **Determinism:** stateless, deterministic pure function of pixel and parameters.
