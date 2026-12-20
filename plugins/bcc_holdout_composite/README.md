# BCC+ Holdout Composite

NinoCut MainFX effect `com.themikudev.mainfx.bcc_holdout_composite` (clean-room remake of **Boris FX Continuum 2027 -> BCC Key and Blend -> BCC+ Holdout Composite**). Implemented only from the public research notes in `research/parts/third_continuum.md` (function and 23-control table). No vendor source, binaries, presets or internal formulas were used.

## Function (documented)

BCC+ Holdout Composite is a two-layer/track effect for compositing images such as fire, explosions and smoke without an alpha channel. It builds a luminance matte from the foreground and applies it as black (or another color) over the background; a Blend Mode then places the foreground over that held-out background. Documented controls: View (Output, Foreground, Background, Holdout, Matte), Background, Blend (Add, Screen, Lighten), Level, Effect-controls Black Clip, Matte Group Black Clip / White Clip, Holdout Group Color / Opacity / Mix with Original, GPU Rendering. No formulas, defaults or ranges are documented.

## Clean-room model

### Inputs
- Implicit `source` = foreground, RGBA8 premultiplied.
- `background` (role background, optional, RGBA8 premultiplied; supply `--effect-input background=bg.png`). When absent the background is transparent black (premultiplied 0), so the holdout color shows over black.

### Luminance matte (Matte Group)
- `lum = 0.2126*R + 0.7152*G + 0.0722*B` computed from the **premultiplied** foreground, so rgba = (straight color * alpha) gives straight luma * alpha.
- `bl = black_clip/100`, `wh = white_clip/100`; `m = clamp((lum - bl) / max(1e-4, 1 - bl - wh), 0, 1)`. Black Clip suppresses matte gray in dark areas, White Clip clips matte values near white.

### Holdout Group
- `ho = holdout_opacity/100`, holdout weight `hm = m * ho`.
- Holdout color `hc` (straight RGB from `holdout_color`) applied over the premultiplied background:
  `held_pm = bg_pm * (1 - hm) + hc * hm`, `held_a = bg_a * (1 - hm) + hm`.
- Holdout Opacity 0 leaves the background untouched; 100 fully replaces background by the holdout color weighted by the matte.

### Foreground Level (Effect controls)
- `fcl = foreground_black_clip/100`; foreground luma `fl` (premultiplied); factor `ff = clamp((fl - fcl)/max(1e-4, 1 - fcl), 0, 1)`.
- `lv = (level/100) * ff` (level 0..200%); foreground `fg' = foreground_pm * lv` for RGB and `fg'_a = clamp(alpha * lv, 0, 1)`. At defaults (level 100, clip 0) `ff = 1` and the foreground is unchanged.

### Blend (Math Composite) and Output
Modes operate directly on premultiplied RGB and alpha (`f = fg'`, `h = held`):
- **Add**: `clamp(f + h, 0, 1)`.
- **Screen**: `clamp(1 - (1 - f)(1 - h), 0, 1)`.
- **Lighten**: `max(f, h)`.
- **Mix with Original** `mx = mix_with_original/100`: `out = clamp(mix(blended, source_pm, mx), 0, 1)` for RGB and alpha.

### Views
- `Output`: composite above. `Foreground`: untouched source. `Background`: background input as supplied. `Holdout`: held-out background. `Matte`: shaped luminance matte `m` as opaque grayscale.

## Clean-room notes and omitted vendor controls
All defaults and ranges (View Output, Blend Add, Level 100%, clips 0%, Color #000000, Opacity 100%, Mix 0%) are NinoCut choices because vendor docs state none. GPU Rendering selection, host layer pickers and PixelChooser/Compare Mode are omitted. Add/Screen/Lighten are applied to premultiplied channels rather than a separate straight-color formula.

## Presets, fuel
Presets: `fire_add`, `smoke_screen`, `spark_lighten`, `hard_matte`, `soft_holdout_red`, `holdout_only_view`, `matte_view`, `half_mix`, `dim_screen_clip`.

Fuel: single shader pass, zero loops, 4 background taps + centre source taps = 8 taps/pixel maximum; views Matte/Foreground/Background early-out before holdout and blend math. Output RGBA8, same dimensions.
