# Magic Bullet Film

NinoCut MainFX clean-room effect `com.themikudev.mainfx.magicbullet_film` (catalog slug `magicbullet_film`, type effect).

## Clean-room note

Magic Bullet Film is a Maxon (Red Giant) plug-in that emulates the photochemical process from negative to print stock. Public documentation lists the slider controls, the 22 negative-stock names and the 4 print-stock names, but not measured curves, LUTs, profile coefficients, defaults beyond the documented slider notes, or formulas. This plugin is a clean-room remake: all 22 negative profiles and 4 print profiles are hand-authored parameter tables (saturation, contrast, gamma, lift, RGB cast, grain scale, B&W flag) and every formula is an independent NinoCut choice. No vendor LUTs, measurements, presets or code are used.

## Behavior and formulas

**Pipeline** (straight RGB, premultiplied again at the end): unpremultiply -> Footage decode -> Exposure -> Color Temperature/Tint -> Negative profile (B&W mix or saturation, gamma, S-curve, lift, cast) -> Print profile (gamma, S-curve, toe, shoulder, saturation, cast) -> user Contrast -> user Saturation -> Skin Tone -> Vintage/Modern -> Grain -> Vignette -> Strength -> clamp/premultiply by untouched alpha.

**Footage decode**: `sc(v,k) = mix(v, v*v*(3-2v), k)` on clamped v. Flat = identity. Video = `sc(v, 0.38)` then saturation x1.05. LOG = `sc(((v-0.05)/0.90)^1.20, 0.62)` then saturation x1.13.

**Exposure / Temperature / Tint**: gain `2^(exposure/50)` (range 0.25..4); `tp = color_temperature/100`, `tn = tint/100`; `R *= (1+0.20tp)(1+0.05tn)`, `G *= (1+0.02tp)(1-0.16tn)`, `B *= (1-0.20tp)(1+0.05tn)`.

**Negative profiles** (index 0..21 in manifest order; columns: sat, contrast, gamma, lift, cast R/G/B, grain scale; stocks 6 and 7 are B&W with luma `0.36R+0.50G+0.14B`):
| # | Stock | Sat | Con | Gam | Lift | Cast R,G,B | Grain |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 5201 Vision 50D | 1.08 | 1.06 | 0.98 | 0 | 1.02,1.00,0.98 | 0.80 |
| 1 | 5205 Vision2 250D | 1.04 | 1.04 | 1.00 | 0.004 | 1.02,1.00,0.97 | 1.00 |
| 2 | 5207 Vision3 250D | 1.06 | 1.05 | 0.99 | 0.002 | 1.01,1.00,0.98 | 0.90 |
| 3 | 5218 Vision2 500T | 1.02 | 1.08 | 1.03 | 0.010 | 0.94,0.99,1.10 | 1.20 |
| 4 | 5219 Vision3 500T (default) | 1.05 | 1.07 | 1.02 | 0.008 | 0.95,0.99,1.09 | 1.10 |
| 5 | 5229 Vision2 500T | 1.00 | 1.10 | 1.05 | 0.012 | 0.92,0.99,1.12 | 1.25 |
| 6 | 5222 Double-X Push 3 (B&W) | - | 1.32 | 0.95 | 0.006 | 1,1,1 | 1.60 |
| 7 | 5231 Plus-X Push 2 (B&W) | - | 1.22 | 1.00 | 0.004 | 1,1,1 | 1.35 |
| 8 | 8543 Eterna Vivid 160 | 1.18 | 1.12 | 0.97 | 0.004 | 0.99,1.01,0.99 | 0.90 |
| 9 | 8546 Eterna Vivid 250D | 1.20 | 1.10 | 0.98 | 0.003 | 1.00,1.01,0.99 | 1.00 |
| 10 | 8553 Eterna 250 | 1.02 | 1.04 | 1.00 | 0.008 | 0.98,1.02,1.00 | 1.00 |
| 11 | Eterna 500T | 1.00 | 1.06 | 1.03 | 0.010 | 0.93,1.00,1.08 | 1.15 |
| 12 | Reala 500D | 1.08 | 1.05 | 0.99 | 0.004 | 1.01,1.01,0.97 | 1.05 |
| 13 | F64D | 1.14 | 1.10 | 0.96 | 0 | 0.99,1.01,0.98 | 0.80 |
| 14 | F125 | 1.10 | 1.06 | 0.99 | 0 | 1.00,1.01,0.98 | 0.85 |
| 15 | Prolochrome P4300 | 1.10 | 1.06 | 0.98 | 0.005 | 1.03,1.00,0.95 | 1.00 |
| 16 | Prolochrome P4350 | 1.08 | 1.08 | 1.00 | 0.004 | 1.02,1.00,0.96 | 1.05 |
| 17 | Prolochrome P4400 | 1.05 | 1.05 | 1.01 | 0.006 | 1.03,1.00,0.94 | 1.10 |
| 18 | Prolochrome P4450 | 1.03 | 1.07 | 1.02 | 0.006 | 1.04,1.00,0.92 | 1.15 |
| 19 | Prolochrome P2000 | 1.00 | 1.10 | 1.03 | 0.008 | 1.04,0.99,0.92 | 1.20 |
| 20 | Prolochrome P2050 | 1.04 | 1.08 | 1.01 | 0.006 | 1.03,1.00,0.93 | 1.10 |
| 21 | Prolochrome P2100 | 1.06 | 1.06 | 1.00 | 0.004 | 1.04,1.00,0.92 | 1.05 |
Colour path: `mix(luma, c, neg_sat)`; B&W path: `y = 0.36R+0.50G+0.14B`. Then `c^gamma`, S-curve `sc(c, clamp((con-1)*2.2,0,0.85))`, lift `l + (1-l)c`, then multiply by cast.

**Print profiles** (0 Kodak 2383, 1 Kodak 2395, 2 Fujifilm 3510, 3 Fujifilm 3521XD):
| # | Print | Gam | Con | Sat | Toe | Shoulder | Cast R,G,B |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | Kodak 2383 (default) | 0.96 | 1.12 | 1.04 | 0.10 | 0.85 | 1.02,1.00,0.96 |
| 1 | Kodak 2395 | 1.00 | 1.06 | 1.00 | 0.06 | 0.90 | 1,1,1 |
| 2 | Fujifilm 3510 | 1.02 | 1.05 | 0.98 | 0.08 | 0.88 | 0.98,1.01,0.99 |
| 3 | Fujifilm 3521XD | 0.94 | 1.14 | 1.08 | 0.12 | 0.80 | 1,1,0.99 |
Print stages: `c^gam`; S-curve `sc(c, clamp((con-1)*2.4,0,0.85))`; toe `v < t ? t*(v/t)^(1+2t) : v`; shoulder `v <= k ? v : k + (1-k)(1-exp(-(v-k)/(1-k)))`; saturation x sat around luma; cast multiply; clamp 0..1.

**User grading**: contrast `uc > 0`: `sc(c, 0.62uc)`; `uc < 0`: `0.5 + (c-0.5)(1+0.72uc)`. Saturation `mix(luma, c, saturation/100)`. Skin mask = hue in 0.015..0.15 with chroma/luma gates (same window as Mojo): `skin_tone/100 = v`: `R *= 1+0.035v*sk`, `G *= 1-0.115v*sk`, `B *= 1+0.060v*sk`.

**Vintage/Modern** (`vm = vintage_modern/100`, `skm` = skin mask, `L` = luma): for `vm > 0` (`w = 0.75vm`): `R += w*(0.070skm - 0.020(1-skm) - 0.025(1-shadow_w(L)))`, `G += w*(0.010skm - 0.010(1-skm))`, `B += w*(-0.060skm + 0.075(1-skm) + 0.055(1-shadow_w2(L)))` where `shadow_w = smoothstep(0,0.5,L)`, `shadow_w2 = smoothstep(0,0.6,L)`. For `vm < 0` (`a = -vm`): `R = R(1-0.12a)+0.070a`, `G = G(1-0.12a)+0.058a`, `B = B(1-0.14a)+0.042a`, then chroma is scaled by `1-0.12a` (blended 75%) for a flatter vintage finish.

**Grain** (`g = grain/100`): amplitude `amp = 0.13*g*neg_grain(stock)`; temporal seed `sl = frame`; three smooth 4-tap value-noise fields `nr, ng, nb` at 1.6 px cells (offsets/seeds 11/5, 23/17, 37/29, hash `hash3(ix*0.731+off+1.37, iy*0.911+4.37+0.31off, sl*7.31+sl*4.37*0.07+0.13off)*2-1`). `nm = 0.5*(nr+ng+nb)/3 + 0.5*(0.5nr+0.3ng+0.2nb)`, channel noise = `0.55nm + 0.45n_c`; added as `c += noise*amp`.

**Vignette** (`vg = vignette/100`): normalized `u,v in [-1,1]`, `d = sqrt(u^2+v^2)`, `w = smoothstep(0.55,1.30,d)`, RGB multiplied by `1-0.48*vg*w`. **Strength** (`s = strength/100`): `out = mix(source, graded, s)` in straight RGB, clamp 0..1, premultiply by source alpha. **Early-outs**: Strength 0 or alpha 0 returns the source unchanged.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| `footage` | enum | Flat | Flat / Video / LOG | Input | Input interpretation before the film pipeline: Flat = no adjustment, Video = mild contrast S-curve and slight saturation recovery, LOG = clean-room expand-and-S-curve approximation for flat log footage (no camera LUTs). |
| `negative_stock` | enum | Kodak 5219 Vision3 500T | Kodak 5201 Vision 50D / Kodak 5205 Vision2 250D / Kodak 5207 Vision3 250D / Kodak 5218 Vision2 500T / Kodak 5219 Vision3 500T / Kodak 5229 Vision2 500T / Kodak 5222 Double-X Push 3 / Kodak 5231 Plus-X Push 2 / Fujifilm 8543 Eterna Vivid 160 / Fujifilm 8546 Eterna Vivid 250D / Fujifilm 8553 Eterna 250 / Fujifilm Eterna 500T / Fujifilm Reala 500D / Fujifilm F64D / Fujifilm F125 / Prolochrome P4300 / Prolochrome P4350 / Prolochrome P4400 / Prolochrome P4450 / Prolochrome P2000 / Prolochrome P2050 / Prolochrome P2100 | Film Stocks | Film negative stock profile (22 documented names; all values are clean-room profiles). Kodak 5222 Double-X Push 3 and Kodak 5231 Plus-X Push 2 are monochrome (B&W). Each profile sets saturation, contrast, gamma, lift, cast, grain scale and B&W mode. |
| `print_stock` | enum | Kodak 2383 | Kodak 2383 / Kodak 2395 / Fujifilm 3510 / Fujifilm 3521XD | Film Stocks | Film print stock profile applied after the negative: gamma, contrast, toe crush, highlight shoulder, saturation and cast. |
| `color_temperature` | float | 0 | -100..100 | Color | Overall color temperature: positive values warm the image (red gain up, blue gain down), negative values cool it. |
| `tint` | float | 0 | -100..100 | Color | Overall green/magenta balance: positive values shift colors toward magenta (green down), negative values toward green. |
| `exposure` | float | 0 | -100..100 | Color | Overall exposure: RGB gain 2^(exposure/50), plus or minus 2 stops at the ends. Use for brightness compensation after other controls. |
| `contrast` | float | 0 | -100..100 | Color | Luminance contrast: positive values steepen channels with an S-curve, negative values flatten toward mid-gray. |
| `saturation` | float | 100 | 50..150 | Color | Colorfulness: 100 leaves saturation unchanged, 50 drains toward grayscale, 150 adds intensity. |
| `skin_tone` | float | 0 | -100..100 | Color | Targeted skin-hue shift: positive values shift skin toward magenta, negative values toward green, without changing the overall tint. |
| `vintage_modern` | float | 0 | -100..100 | Color | Stylistic control: positive values add modern orange-skin / blue-background separation plus cool shadows; negative values create a flatter vintage look with warmer, lifted shadows. |
| `grain` | float | 50 | 0..100 | Film Look | Amount of procedural frame-animated film grain added on top of the image, scaled by the selected negative stock's grain factor. 0 removes all added grain. |
| `vignette` | float | 0 | 0..100 | Film Look | Adds a radial real-world lens vignette that darkens the frame edges; 0 disables it. |
| `strength` | float | 100 | 0..100 | Film Look | Interaction between the original image and the film look: 100% fully applied, 0% is an exact pass-through. |

## Presets

| Preset | Description | Parameter overrides |
| --- | --- | --- |
| `vision3_500t_2383` | Default dramatic tungsten negative (Kodak 5219 Vision3 500T) printed on Kodak 2383 with classic grain and mild vignette. | `{"footage":"Flat","negative_stock":"Kodak 5219 Vision3 500T","print_stock":"Kodak 2383","color_temperature":0,"tint":0,"exposure":0,"contrast":5,"saturation":100,"skin_tone":0,"vintage_modern":5,"grain":50,"vignette":15,"strength":100}` |
| `eterna_vivid_3510` | Lush vivid Fujifilm Eterna Vivid 160 negative on Fujifilm 3510 print with rich greens and fine grain. | `{"negative_stock":"Fujifilm 8543 Eterna Vivid 160","print_stock":"Fujifilm 3510","contrast":8,"saturation":108,"color_temperature":-4,"vintage_modern":10,"grain":35,"vignette":10}` |
| `double_x_bw` | Gritty monochrome Kodak 5222 Double-X Push 3 on Kodak 2395 with strong grain and contrast. | `{"negative_stock":"Kodak 5222 Double-X Push 3","print_stock":"Kodak 2395","contrast":18,"saturation":100,"color_temperature":0,"tint":0,"grain":75,"vignette":22,"vintage_modern":-10}` |
| `portrait_250d_reala` | Warm daylight portrait look with Kodak 5207 Vision3 250D negative, skin-tone lift and soft grain. | `{"negative_stock":"Kodak 5207 Vision3 250D","print_stock":"Kodak 2383","color_temperature":8,"tint":2,"exposure":4,"contrast":-4,"saturation":102,"skin_tone":14,"vintage_modern":6,"grain":38,"vignette":8}` |
| `vintage_faded_plusx` | Flatter vintage grade with Fujifilm F125, warmed lifted shadows and heavier vignette. | `{"negative_stock":"Fujifilm F125","print_stock":"Kodak 2395","color_temperature":10,"tint":-3,"exposure":3,"contrast":-12,"saturation":88,"skin_tone":-6,"vintage_modern":-52,"grain":62,"vignette":32}` |
| `log_clean_stock` | Clean LOG-footage conversion with Prolochrome P4400 and zero added grain. | `{"footage":"LOG","negative_stock":"Prolochrome P4400","print_stock":"Kodak 2383","contrast":0,"saturation":100,"grain":0,"vignette":0,"vintage_modern":8}` |
| `modern_blockbuster` | Bold modern teal-and-orange grade with Kodak 5218 Vision2 500T, boosted contrast and cool shadows. | `{"negative_stock":"Kodak 5218 Vision2 500T","print_stock":"Fujifilm 3521XD","color_temperature":-3,"contrast":12,"saturation":106,"vintage_modern":55,"grain":45,"vignette":20}` |
| `neutral_bypass` | Pass-through: Strength 0 leaves the source untouched. | `{"strength":0}` |

## Limitations, approximations and fuel

- **Approximations**: Magic Bullet Film's measured negative/print response curves, density plots, LUTs and defaults are proprietary and unpublished. The 22 negative and 4 print profiles here are clean-room synthetic tables matched by name only; results capture plausible stock-family character (warm/cool balance, contrast, grain) rather than measured film response. Footage handling uses compact curves instead of camera-specific log LUTs.
- **Grain** is procedural value noise animated per `frame` (not plate-scanned film grain) and scales with the negative stock's grain factor.
- **Fuel**: single-pass shader with only closed-form math and one 4-tap value-noise evaluation per channel (12 hash calls when grain > 0). No blur passes or extra inputs; well within the default 1024 fuel-per-pixel budget.
