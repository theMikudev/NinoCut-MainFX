# Carousel

NinoCut MainFX effect `com.themikudev.mainfx.universe_carousel` - clean-room remake of Maxon / Red Giant **Universe - Carousel** (Universe | Stylize, catalog `fx-rg-universe-carousel`). Output: source-sized premultiplied `rgba8`.

Written only from the public documentation notes in `research/parts/redgiant_u04.md` and the Maxon help page `Stylize_carousel.md`. No Red Giant code, binaries or presets were used. The docs describe the controls and qualitative behavior but publish no formulas, ranges, defaults or preset looks; every formula, default, range and preset below is an explicit clean-room choice.

## Behavior

1. **Image Offset.** The picture is sampled with nearest filtering at `round(x - image_offset/100 * width)` (positive values move the clip right, negative left). Samples outside the source become transparent black.
2. **Color Process.** Channel loads are `T_c = clamp(color_process_c * weight_c / 50, 0, 1)` with `weight = red/green/blue` (50 = neutral). Each channel is graded with `c' = clamp(c * (1 + 0.8*(T_c - 0.5)) + 0.12*(0.5 - T_c), 0, 1)`, a clean-room cross-process curve that multiplies highlights by the swatch and offsets the opposite way in the shadows. A neutral swatch at 50/50/50 is an exact identity.
3. **Fading.** `c = mix(c, 0.11 + c*0.78, fading/100)`: higher values lift blacks and compress whites for a flat faded print.
4. **Contrast.** `c = clamp((c - 0.5) * 2^(contrast/100) + 0.5, 0, 1)`.
5. **Vignette.** `d = hypot(2u-1, 2v-1)/sqrt(2)`; `c *= 1 - vignette/100 * smoothstep(0.35, 1.0, d)`.
6. **Light Leaks.** Style selects a directional coordinate `dc` (Diagonal Left: `0.85u + 0.5(1-v)`; Diagonal Right: `0.85(1-u) + 0.5(1-v)`; Top: `v`; Bottom: `1-v`; Corner: `hypot(u,v)/sqrt(2)`). Flip Light Leak mirrors `u` and `v` first. A wide band `exp(-((dc-c)/s)^2)` (c=0.12, s=0.30; edge styles c=0, s=0.32; corner c=0, s=0.42) plus a narrow 3.125x core form the leak field. Flicker uses a per-frame hash strobe at `6*flicker_speed` plus a sine wave: `flick = 1 - strength*(0.65*hash + 0.35*wave)`. The leak is screen-blended: `c = 1 - (1-c)*(1 - leakColor*amount)`, with the core lifted 35% toward white.
7. **Frame Style.** 16x9 fits a 16:9 gate centered in the frame; Square fits a 1:1 gate. Hard styles cut sharply at the gate; soft styles feather 8% of the smaller half-extent with smoothstep. Outside the gate output is transparent black (premultiplied RGB=0, alpha=0).

## Parameters

15 parameters across Frame & Vignette / Color / Light Leaks: `frame_style`, `image_offset`, `vignette_amount`, `color_process`, `red`, `green`, `blue`, `fading`, `contrast`, `light_style`, `light_opacity`, `flicker_strength`, `flicker_speed`, `light_color`, `flip_light_leak`. See `marketplace.json` for types, defaults, ranges, labels and descriptions.

## Presets

`vintage_cross_process`, `faded_70s_film`, `soft_square_slide`, `hard_16x9_cinema`, `golden_leak`, `cool_cyan_fade`, `red_corner_burn`, `noir_vignette`.

## Clean-room approximations and limits

- Documented: Frame Style options (16x9, Square, 16x9 Soft, Square Soft, None), Image Offset direction, Vignette Amount, Color Process, Red/Green/Blue mix, Fading, Contrast, Light Style orientations, Opacity, Flicker Strength/Speed, Color, Flip Light Leak, and that Carousel bundles 10 presets. No numeric ranges/defaults, color math, leak shapes, flicker math or preset names are published.
- Color Process is modeled as a per-channel gain + shadow lift around neutral 0.5; the real cross-process curves are undocumented.
- Light leaks are clean-room procedural Gaussians (band + core) in six named placements, not photographic leak plates; the official Light Style names are not published individually, so this plugin uses descriptive names.
- Strobe flicker combines a deterministic per-frame hash with a sine wave; it is driven only by `time` and `flicker_speed` (no random clock).
- Frames are centered gates with fixed 8% soft feather; there is no adjustable aspect beyond the 16x9/Square choices.
- Transparent areas from Image Offset and outside the frame are output as transparent black; compositing over black yields the classic black matte.
- Nearest sampling only (filter 0), single pass.

## Performance and fuel

Single-pass direct shader, no loops, buffers, passes or extra inputs. One nearest source read (4 channels) per pixel, skipped entirely when the offset sample falls outside the source. Light leak hash/sine math runs only when a Light Style other than None and Opacity > 0 are set. Constant, low fuel per pixel.

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\universe_carousel' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\universe_carousel' --out 'D:\fx\ninocut-fx-test\wave7\universe_carousel\plugin.wasm' --no-package --json
```

License MIT. Original NinoCut DSL v3 implementation.
