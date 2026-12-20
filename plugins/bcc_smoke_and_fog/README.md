# BCC+ Smoke and Fog

NinoCut MainFX clean-room effect `com.themikudev.mainfx.bcc_smoke_and_fog` (BCC Film Style/Lights clean-room remake, catalog slug `bcc_smoke_and_fog`, type effect).

## Clean-room note and fuel

BCC+ Smoke and Fog (Continuum 2027, BCC Film Style category) adds self-evolving fog and smoke to a scene, with separate fog/smoke colors, opacity, speed, scale, contrast, pattern complexity and smoke sprite choices. The public control list documents Smoke Sprite, Smoke Speed/Opacity/Contrast/Color/Coherence/Scale/Density; Fog Opacity/Scale/Contrast/Color/Level/Speed/Use Source Alpha/Blend; Random Seed and Mix with Original. Sprite images and noise implementations are vendor assets/undocumented internals, so this plugin uses pure procedural fBm fields instead of sprite images.

Public vendor documentation (Boris FX Continuum 2027 effect list and documentation pages, as recorded in `third_continuum.md`) was consulted only for documented controls and intended behavior. No vendor code, presets, stock data, sprite art, formulas, or parameter defaults were used; every formula, constant, palette/profile entry, default and preset below is a clean-room choice. See the fuel/cost note at the end.

## Behavior and formulas

1. **Coordinates**: `t = time`, `smin = min(width, height)`, `cu = (x+0.5)/smin`, `cv = (y+0.5)/smin` (aspect-correct frame-relative units). `seed = random_seed` (0..9999).
2. **Fog field**: `freq = 0.7 + 1.9*(1 - fog_scale/100)`; drifting coords `fu = cu*freq*1.15 + 31.7 + ft*0.14`, `fv = cv*freq*0.80 - 12.4 - ft*0.07` where `ft = time * fog_speed`. A 2-octave warp `fw = fbm2(fu*0.5+3.1, fv*0.5+7.4+ft*0.03, seed+71, 2)` displaces the main field `fn = fbm2(fu+(fw-0.5)*1.15, fv+(fw-0.5)*0.42+ft*0.05, seed+97, fog_level)`.
3. **Density shaping**: `shape(n, c) = smoothstep(0.5 - 0.42/(0.35+2.65*c), 0.5 + 0.42/(0.35+2.65*c), n)` with `c = contrast/100`. Low contrast gives a wide soft ramp; high contrast approaches a hard threshold around the noise midpoint 0.5. Fog density `fd = fog_opacity/100 * shape(fn, fog_contrast/100) * mask * (use_source_alpha ? source_alpha : 1)`.
4. **Fog blend** with layer color `F = fog_color * fd`: Normal `B = mix(S, fog_color, fd)`; Add `B = S + F`; Screen `B = 1 - (1-S)*(1-F)`. `S` is straight unpremultiplied source RGB.
5. **Smoke sprite styles** (clean-room procedural replacements for vendor sprites): `Billows` freq `3.8-2.4*sc`, warp 0.55, x/y scale 1/1, octave bias 0, flow 0.34; `Wispy` freq `4.6-2.6*sc`, warp 0.85, x/y scale 1.35/0.72, octave bias -1, flow 0.50; `Dense` freq `3.0-1.8*sc`, warp 0.40, x/y scale 1/1, octave bias +1, flow 0.22; `Turbulent` freq `3.6-2.0*sc`, warp 1.05, x/y scale 1.10/0.85, octave bias 0, flow 0.42. Here `sc = smoke_scale/100`.
6. **Smoke field**: `st = time * smoke_speed`, `su = cu*freq*sx + st*0.16 + 10`, `sv = cv*freq*sy - st*flow - 3`. Warp `sw = fbm2(su*0.55+10+st*0.05, sv*0.55-3, seed+11, 2)`; coherence `coh = smoke_coherence/100`; warp amount `wa = style_warp * (0.30 + 0.70*coh)`; `sn = fbm2(su+(sw-0.5)*wa*3, sv+(sw-0.5)*wa*2 - coh*st*0.06, seed+53, clamp(round(smoke_density)+style_octave_bias, 1, 8))`. Smoke density `sd = smoke_opacity/100 * shape(sn, smoke_contrast/100) * mask`.
7. **Smoke composite**: Normal alpha mix over the fog result, `O = mix(B, smoke_color, sd)`.
8. **Matte, Mix, Alpha**: optional matte `mask = bilinear alpha at (x,y)` (1 if omitted) multiplies both densities. `Output = mix(clamp(O,0,1), S, mix_with_original/100)`, then premultiplied by untouched source alpha and written as RGBA8. The smoke layer also uses the matte; the matte is not blurred.
9. **Early-outs**: both opacities 0, `mix_with_original = 100`, or transparent pixels return the source immediately.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| smoke_sprite | enum | "Billows" | Billows, Wispy, Dense, Turbulent | Smoke | Procedural smoke style replacing vendor sprites: Billows = rounded rising clouds, Wispy = stretched thin strands, Dense = large thick volumes with more octaves, Turbulent = strong domain-warped swirls. |
| smoke_speed | float | 0.6 | -4..4 (x) | Smoke | Smoke animation speed (negative values run the motion backward). Drives time-based drift, turbulence evolution and domain-warp advection. |
| smoke_opacity | float | 40 | 0..100 (%) | Smoke | Opacity of the smoke layer over the fog-composited image. 0 disables smoke. |
| smoke_contrast | float | 55 | 0..100 (%) | Smoke | Contrast of the procedural smoke density. 0 gives a soft, even veil; 100 gives sharp wispy edges around the noise mid-level. |
| smoke_color | color | "#c9c9c9" | color | Smoke | Color of the smoke layer, composited with Normal blending. |
| smoke_coherence | float | 60 | 0..100 (%) | Smoke | How smoothly the smoke evolves: higher values strengthen slow domain-warp coherence and vertical evolution, lower values give quicker, more independent billow drift. |
| smoke_scale | float | 45 | 0..100 (%) | Smoke | Maximum size of the smoke pattern: larger values enlarge billows and lower the noise frequency. |
| smoke_density | int | 4 | 1..8 | Smoke | Pattern complexity: number of fBm octaves for the smoke noise (clamped 1..8 and biased by the chosen Smoke Sprite). |
| fog_opacity | float | 45 | 0..100 (%) | Fog | Overall opacity of the fog layer. 0 disables fog. |
| fog_scale | float | 60 | 0..100 (%) | Fog | Maximum size of the fog pattern: larger values produce broad, low-frequency fog banks. |
| fog_contrast | float | 50 | 0..100 (%) | Fog | Contrast within the fog pattern: 0 is an even haze, 100 gives defined banks with hard falloff. |
| fog_color | color | "#b7c4cf" | color | Fog | Color of the fog layer. |
| fog_level | int | 3 | 1..8 | Fog | Pattern complexity: number of fBm octaves for the fog noise (1..8). |
| fog_speed | float | 0.25 | -4..4 (x) | Fog | Animation speed of the fog drift (negative values run backward). |
| use_source_alpha | bool | false | bool | Fog | When on, the fog density is multiplied by source alpha so fog fades out in semi-transparent and transparent source pixels. Source alpha is always preserved in the output. |
| fog_blend | enum | "Normal" | Normal, Add, Screen | Fog | How the fog layer combines with the source: Normal = mix toward fog color by fog density; Add = add fog_color * density; Screen = screen fog_color * density over the source. |
| random_seed | int | 17 | 0..9999 | Fog | Random seed for both procedural noise fields. Changing it selects a different fog/smoke pattern; identical seed, frame, time and params always produce identical output. |
| mix_with_original | float | 0 | 0..100 (%) | Composite | Blends the fogged and smoked result back toward the original source: 0 = full effect, 100 = original untouched. |
| gpu_rendering | enum | "Default" | Default, 16 Bit Float, 32 Bit Float, Disabled | Compatibility | Documented BCC+ compatibility control. NinoCut WASM renders one deterministic f32 RGBA8 path for every option. |

## Presets

| Preset | Description | Parameters |
| --- | --- | --- |
| wispy_morning | Thin coherent smoke strands over a soft screened morning haze. | `{"smoke_sprite":"Wispy","smoke_speed":0.4,"smoke_opacity":30,"smoke_contrast":45,"smoke_color":"#d8d2c8","smoke_coherence":75,"smoke_scale":40,"smoke_density":4,"fog_opacity":35,"fog_scale":65,"fog_contrast":45,"fog_color":"#c4d3dd","fog_level":3,"fog_speed":0.2,"fog_blend":"Screen"}` |
| dense_fog_bank | Thick low-opacity smoke buried under dense normal-blended fog. | `{"smoke_sprite":"Billows","smoke_opacity":15,"smoke_contrast":50,"fog_opacity":75,"fog_scale":75,"fog_contrast":65,"fog_color":"#aebcc7","fog_level":4,"fog_speed":0.15,"fog_blend":"Normal"}` |
| rolling_smoke | Prominent rising billows with a faint cool haze behind them. | `{"smoke_sprite":"Billows","smoke_speed":0.8,"smoke_opacity":65,"smoke_contrast":60,"smoke_color":"#b9b3ab","smoke_coherence":55,"smoke_scale":50,"smoke_density":5,"fog_opacity":20,"fog_scale":60,"fog_contrast":40,"fog_color":"#c0cbd4","fog_level":3,"fog_speed":0.3,"fog_blend":"Screen"}` |
| turbulent_storm | Fast, chaotic dark smoke with additive storm fog. | `{"smoke_sprite":"Turbulent","smoke_speed":1.4,"smoke_opacity":70,"smoke_contrast":75,"smoke_color":"#8f969e","smoke_coherence":25,"smoke_scale":35,"smoke_density":6,"fog_opacity":50,"fog_scale":50,"fog_contrast":70,"fog_color":"#9aa7b3","fog_level":5,"fog_speed":0.9,"fog_blend":"Add"}` |
| night_haze | Cool dark blue fog bank with a faint slate smoke veil. | `{"smoke_sprite":"Dense","smoke_opacity":10,"smoke_scale":55,"smoke_density":3,"fog_opacity":40,"fog_scale":70,"fog_contrast":35,"fog_color":"#4d6078","fog_level":3,"fog_speed":0.1,"fog_blend":"Screen","random_seed":44}` |
| full_mix | Layered smoke and screened fog blended 30% back with the original. | `{"smoke_sprite":"Dense","smoke_opacity":45,"smoke_contrast":55,"smoke_scale":45,"smoke_density":4,"fog_opacity":50,"fog_scale":55,"fog_contrast":55,"fog_level":4,"fog_blend":"Screen","mix_with_original":30}` |

## Inputs and output

Implicit `source` plus optional `matte` (`role: matte`, `required: false`, bilinear clamped alpha). When supplied, matte alpha multiplies both fog and smoke density; omitted means full-frame.

`rgba8`, `dimensions: same`, premultiplied RGBA. Source alpha is preserved unchanged and RGB is premultiplied by it; fully transparent pixels stay transparent.

## Caps, approximations, and fuel

- **No sprite assets**: vendor `Smoke Sprite` images are replaced by four fully procedural fBm styles (Billows, Wispy, Dense, Turbulent). No sprite art or vendor noise textures are used or bundled.
- **Procedural noise approximation**: the exact shape of vendor smoke/fog is undocumented; this remake uses domain-warped 2D fBm from SDK `fbm2` with deterministic seeds `random_seed+11/53/71/97` and time/frame-driven drift. The result is two-dimensional evolving noise, not volumetric simulation.
- **Blend list**: documented fog modes None/Normal/Add/Screen are reduced to Normal, Add and Screen; a standalone opaque None view is omitted. Smoke is always composited with Normal over the fog result, as the documented Smoke group has no separate blend control.
- **Use Source Alpha**: implemented as a density gate (fog fades with source alpha) while output alpha is always preserved. Fog does not make transparent pixels opaque.
- **Animation**: motion is driven by NinoCut `time` (seconds); `speed` can be negative. Static renders at time 0 show the seeded pattern without drift. The plugin holds no persistent state across frames.
- **Fuel**: single pass, no extra passes/buffers. Default evaluation uses 2 warp octaves + `smoke_density` (default 4) + 2 fog-warp octaves + `fog_level` (default 3) = 11 `noise2` octave evaluations; hard cap is 20 at smoke_density 8 and fog_level 8. Cost is constant per pixel for fixed params and bounded within the SDK 1.8.0 fuel budget (lower density/level if very large frames exhaust fuel).
