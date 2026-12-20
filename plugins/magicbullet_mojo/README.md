# Magic Bullet Mojo II

NinoCut MainFX clean-room effect `com.themikudev.mainfx.magicbullet_mojo` (catalog slug `magicbullet_mojo`, type effect).

## Clean-room note

Magic Bullet Mojo II is a Maxon (Red Giant) color-grading plug-in. Its public documentation lists the controls and their qualitative behavior (My Footage Is, Presets, Mojo, Mojo Tint, Punch It, Bleach It, Fade It, Blue Squeeze, Skin Squeeze, Vignette It, Exposure, Cool/Warm, Green/Magenta, Skin Yellow/Pink, Show Skin Overlay, Strength) but not the formulas, LUTs, preset values, defaults or ranges. This plugin is a clean-room remake of those documented control families with every formula, constant, default, range, preset and skin-hue rule chosen independently for NinoCut. No vendor LUTs, presets, code or camera data are included.

## Behavior and formulas

**Pipeline** (straight/unpremultiplied RGB, premultiplied again at the end): unpremultiply -> Footage decode -> Exposure/Cool-Warm/Green-Magenta -> Mojo -> Punch -> Bleach -> Fade -> Blue Squeeze -> Skin Squeeze -> Skin Yellow/Pink -> Vignette -> Strength blend -> optional Show Skin Overlay -> clamp and premultiply by untouched alpha.

**Presets**: `preset` None uses the manual parameters. Any other option overwrites the effective Mojo/Tint/Punch/Bleach/Fade/Blue Squeeze/Skin Squeeze/Vignette/Exposure/Cool-Warm/Green-Magenta/Skin Yellow-Pink values with the preset table: Teal Orange (60/35/30/10/0/25/30/15/0/5/0/10), Blockbuster (80/15/55/20/0/40/40/30/5/10/-3/15), Bleach Bypass (45/0/45/75/5/10/15/20/0/0/0/0), Cool Chrome (40/60/25/15/0/55/20/10/0/-20/4/5), Vintage Fade (25/-25/-15/20/55/15/20/35/3/12/5/-10) in the order listed above. `footage`, `show_skin_overlay` and `strength` are always read from their own parameters.

**Footage decode** (`pf = param_enum("footage")`; 0 Flat, 1 Video, 2 LOG, 3 LOG Pro): `sc(v,k) = mix(v, v*v*(3-2v), k)` on clamped v. Flat = identity. Video = `sc(v, 0.42)` then saturation x1.06. LOG = `sc(((v-0.05)/0.90)^1.18, 0.60)` then saturation x1.14. LOG Pro = `sc(((v-0.08)/0.86)^1.35, 0.68)` then saturation x1.18. Saturation recovery is `mix(luma, c, fs)`.

**Corrections**: exposure gain `2^(exposure/50)` (clamped -2..+2 stops, intermediate RGB clamped 0..1.5). Cool/Warm `t = cool_warm/100`: `R *= 1+0.20t`, `G *= 1+0.02t`, `B *= 1-0.20t` (positive warmer). Green/Magenta `m = green_magenta/100`: `R *= 1+0.06m`, `G *= 1-0.15m`, `B *= 1+0.06m` (positive magenta).

**Skin mask** `sk(r,g,b)`: HSV-style hue `h in [0,1)`; weight = `smoothstep(0.015,0.04,h) * (1-smoothstep(0.115,0.15,h)) * smoothstep(0.04,0.12,max-min) * smoothstep(0.08,0.22,L) * (1-smoothstep(0.88,1.0,L))`. It selects warm orange-peach hues with moderate chroma and luma.

**Mojo** (`m = mojo/100`, `t = mojo_tint/100`, `L0` = luma before): contrast `sc(c, 0.62*m*(1-0.30*sk))`; highlight warmth `hw = smoothstep(0.42,1,L0)*m*(1-0.45*sk)*0.75`, `R = R*(1+0.22hw)+0.035hw`, `G *= 1+0.04hw`, `B *= 1-0.18hw`; shadow tint `sw = (1-smoothstep(0,0.52,L0))*m*(1-0.55*sk)*0.85`. Shadow offsets for `t >= 0`: `dR = -0.05-0.02t`, `dG = 0.01+0.05t`, `dB = 0.09-0.06t` (cool blue rotating toward emerald as t rises); for `t < 0`: `dR = -0.05+0.14(-t)`, `dG = 0.01`, `dB = 0.09-0.15(-t)` (warm crimson/orange).

**Punch** (`p = punch/100`): additive shadow contrast `delta = -0.16*p*(1-smoothstep(0,0.55,L))*(1-0.55*sk)` added to R, G, B (positive pushes shadows toward black, negative lifts them).

**Bleach** (`b = bleach/100`): saturation factor `1-0.78b` for `b >= 0` or `1+0.70(-b)` for `b < 0` around luma; positive bleach additionally mixes each channel toward its smoothstep contrast curve by `0.20b`.

**Fade** (`f = fade/100`): `c = c*(1-0.20f) + 0.12f` on all channels.

**Blue Squeeze** (`bs = blue_squeeze/100`): blue weight `bw = (1-smoothstep(0.06,0.12,|h-0.62|)) * smoothstep(0.06,0.16,max-min)`. For `ba = max(B-L,0)` and `q = 0.58*bs*bw`, mixes RGB toward `(L-0.154ba, L-0.055ba, L+ba)` (zero-luma azure chroma direction).

**Skin Squeeze** (`ss = skin_squeeze/100`): with `rm = max(R-L,0)` and `q = 0.62*ss*sk`, mixes toward `(L+0.50rm, L-0.05rm, L-0.95rm)` then scales chroma by `1-0.12*ss*sk` (flattens blotchy skin chroma).

**Skin Yellow/Pink** (`sy = skin_yellow_pink/100`, `p = max(sy,0)*sk`, `n = max(-sy,0)*sk`): `R += 0.050p + 0.020n`, `G += -0.025p + 0.045n`, `B += 0.040p - 0.055n`.

**Vignette** (`vg = vignette/100`): normalized `u,v in [-1,1]` from pixel centers, `d = sqrt(u^2+v^2)`, `w = smoothstep(0.55,1.30,d)`, RGB multiplied by `1-0.48*vg*w`.

**Strength** (`s = strength/100`): `out = mix(source, graded, s)` in straight RGB, clamped 0..1 and premultiplied by source alpha. **Show Skin Overlay**: when enabled, pixels with `sk > 0.35` on an 8-pixel grid (`mod(floor(x),8) < 1` or `mod(floor(y),8) < 1`) are blended 85% toward RGB (0.15, 1.00, 0.35) after Strength. **Early-outs**: Strength 0 or source alpha 0 returns the source unchanged.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| `preset` | enum | None | None / Teal Orange / Blockbuster / Bleach Bypass / Cool Chrome / Vintage Fade | Mojo | Integrated Mojo preset that populates Mojo, Tint, Punch, Bleach, Fade, Blue Squeeze, Skin Squeeze, Vignette, Exposure, Cool/Warm, Green/Magenta and Skin Yellow/Pink. None = use the parameter values below; any other preset overrides them. |
| `footage` | enum | Flat | Flat / Video / LOG / LOG Pro | Mojo | Input interpretation before the grade. Flat = no adjustment (default). Video = mild contrast S-curve plus slight saturation recovery. LOG / LOG Pro = clean-room expand-and-S-curve approximations for flat log footage (no camera LUTs are bundled). |
| `mojo` | float | 35 | 0..100 | Mojo | Strength of the signature Mojo grade: film-like contrast, warm highlights and cool shadows, with skin tones partially protected from the color cast. |
| `mojo_tint` | float | 0 | -100..100 | Mojo | Hue of the shadow coloring: positive values shift shadows toward cooler emerald/teal/blue, negative values toward warmer crimson/orange. 0 = neutral cool-blue shadows. |
| `punch` | float | 0 | -100..100 | Mojo | Shadow contrast: positive values push shadows toward black, negative values brighten shadows. Skin tones are partially protected. |
| `bleach` | float | 0 | -100..100 | Mojo | Saturation control: positive values bleach (desaturate and add slight contrast), negative values add saturation. |
| `fade` | float | 0 | 0..100 | Mojo | Lifts black tones toward a faded matte black (up to RGB 0.12) and compresses highlights slightly. |
| `blue_squeeze` | float | 0 | 0..100 | Mojo | Compresses blue-hued pixels toward a single clean azure chroma direction for more uniform blues; pairs with Mojo Tint. |
| `skin_squeeze` | float | 0 | 0..100 | Mojo | Compresses skin-hued pixels toward one warm skin chroma direction, reducing blotchiness and unifying uneven complexions. |
| `vignette` | float | 0 | 0..100 | Mojo | Adds a subtle radial lens vignette that darkens the frame edges. |
| `exposure` | float | 0 | -100..100 | Corrections | Overall exposure correction: RGB gain = 2^(exposure/50), i.e. plus/minus 2 stops at the ends. |
| `cool_warm` | float | 0 | -100..100 | Corrections | Overall color temperature: positive values make the image more orange/warm, negative values make it bluer/cooler. |
| `green_magenta` | float | 0 | -100..100 | Corrections | Overall tint: positive values shift the image toward magenta, negative values toward green. |
| `skin_yellow_pink` | float | 0 | -100..100 | Corrections | Targeted skin-hue correction: positive values make skin pinker, negative values make skin yellower, without changing the global tint. |
| `show_skin_overlay` | bool | false | on / off | Diagnostics | Draws a grid overlay over pixels whose hue falls in the recognized skin range. Unlike the vendor's preview-only overlay, NinoCut renders it visibly when enabled; turn it off for final output. |
| `strength` | float | 100 | 0..100 | Mojo | Overall strength of the Mojo grade: 0% is an exact pass-through, 100% applies the full grade. |

## Presets

| Preset | Description | Parameter overrides |
| --- | --- | --- |
| `teal_orange` | Modern teal-and-orange blockbuster balance with warm highlights and cool shadows. | `{"preset":"Teal Orange","footage":"Flat","strength":100}` |
| `blockbuster` | Bold high-contrast action look with strong punch, deep vignette and restrained saturation. | `{"preset":"Blockbuster","footage":"Flat","strength":100}` |
| `bleach_bypass` | Desaturated bleach-bypass grade with punchy shadows and lifted matte blacks. | `{"preset":"Bleach Bypass","footage":"Flat","strength":100}` |
| `cool_chrome` | Cool chrome finish with emerald-blue shadows and lowered temperature. | `{"preset":"Cool Chrome","footage":"Flat","strength":100}` |
| `vintage_fade` | Soft faded vintage look with lifted blacks, warm shadows and vignette. | `{"preset":"Vintage Fade","footage":"Flat","strength":100}` |
| `log_footage_teal` | Teal Orange preset with LOG Pro input interpretation for flat log footage. | `{"preset":"Teal Orange","footage":"LOG Pro","strength":100}` |
| `custom_manual` | No preset: exposes the manual parameter defaults with a gentle mojo of 35. | `{"preset":"None","mojo":35,"footage":"Flat","strength":100}` |
| `neutral_bypass` | Pass-through: strength 0 leaves the source untouched. | `{"strength":0}` |

## Limitations, approximations and fuel

- **Approximations**: Mojo II's vendor LUTs, camera-log transforms and integrated presets are unpublished; `footage` uses compact clean-room curves rather than camera-specific LUTs, and skin recognition is a simple hue/chroma/luma window (it can also select similarly colored surfaces such as wood or orange fabric).
- **Show Skin Overlay**: the vendor documentation says the overlay appears in previews and not final renders; in NinoCut it is rendered visibly whenever enabled, so switch it off for delivery.
- **Fuel**: single-pass shader with closed-form math and no neighbor samples or blur passes. Per-pixel cost is roughly proportional to the number of active stages; default MANUAL preset uses about 80-120 arithmetic operations per pixel and stays far below the default per-pixel fuel allowance (1024). Non-animated controls require no extra fuel.
