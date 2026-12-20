# Magic Bullet Renoiser

NinoCut MainFX clean-room effect `com.themikudev.mainfx.magicbullet_renoiser` (catalog slug `magicbullet_renoiser`, type effect).

## Clean-room note

Magic Bullet Renoiser is a Maxon (Red Giant) plug-in that adds cinematic texture and grain to clean or denoised footage. Public documentation lists its controls (Sharpen, Sharpen Edges Only, Grain Amount, Grain Preset, Size, Texture, Log Grain, Monochrome Grain, Red/Green/Blue Amount, Red/Green/Blue Size, Highlight, Midtone, Shadow) and their qualitative behavior, but not grain plates, scan data, presets, defaults, ranges or formulas. This plugin is a clean-room procedural remake: all presets and math below are independent NinoCut definitions. It synthesizes grain rather than renoising from a learned noise model.

## Behavior and formulas

**Pipeline** (straight RGB, premultiplied again at the end): unpremultiply -> Sharpen (if > 0) -> Grain synthesis (if Grain Amount > 0 and channel amounts > 0) -> clamp/premultiply by untouched alpha.

**Grain Preset table** (applies when `grain_preset != Custom`, overriding Size/Texture/Log/Monochrome/channel/tonal fields; columns: size px, texture, log, mono, R/G/B amount, R/G/B size, highlight/midtone/shadow):
| Preset | Size | Tex | Log | Mono | R/G/B Amt | R/G/B Size | Hi/Mid/Sh |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 16mm Fine | 1.1 | 0.20 | off | off | 100/95/85 | 1.0/1.0/1.1 | 55/115/135 |
| 35mm Classic | 1.6 | 0.35 | off | off | 100/100/110 | 1.0/1.0/1.15 | 50/105/120 |
| 8mm Coarse | 3.2 | 0.55 | off | on | 140/140/140 | 1.3/1.0/1.15 | 45/100/130 |
| Clean Digital | 0.8 | 0.10 | off | off | 45/45/50 | 1.0/1.0/1.0 | 35/80/70 |
| Vintage Heavy | 2.4 | 0.70 | on | off | 150/130/160 | 1.1/1.0/1.25 | 85/120/150 |

**Sharpen** (`sh = sharpen/100`): unpremultiplied neighbors left/right/up/down at 1 px; `avg = 0.25*(L+R+U+D)`; gradients `gx = |L_luma(L)-L_luma(R)|`, `gy = |L_luma(U)-L_luma(D)|`; edge weight `ew = sharpen_edges_only ? smoothstep(0.02,0.09,max(gx,gy)) : 1`; `img = clamp(source + (source - avg) * 1.8 * sh * ew, 0, 1)`.

**Tonal weights** (from luma `L` of the sharpened image): `w_sh = 1 - smoothstep(0,0.5,L)`, `w_hl = smoothstep(0.5,1.0,L)`, `w_mid = max(0, 1 - w_sh - w_hl)`; `tw = clamp((shadow/100)w_sh + (midtone/100)w_mid + (highlight/100)w_hl, 0, 3)`.

**Texture** (`tx = texture/100`): local detail `dt = clamp((L - 0.25*(L_left+L_right+L_up+L_down)) * 5, -1, 1)` using unpremultiplied source neighbors; `tmod = clamp(mix(1, 0.35 + 2.2*|dt|, tx), 0.05, 2.5)`; `tbias = -dt * tx * 0.55`.

**Grain** (`amt = grain_amount/100`, `sl = frame` for per-frame animation, seed `sd = 3.17`): smooth 4-tap value noise `vn(px,py,sz,off)` built from `hash3(ix*0.731+off+1.37, iy*0.911+3.17+0.31off, sl*7.31+sl*3.17*0.07+0.13off)*2-1` with smoothstep interpolation. Signed sample `g = (vn - 0.5)*2 + tbias`. Base `base = 0.16*amt*tw*tmod*lf` with `lf = 0.85` when Log Grain is on, else 1.
- **Color mode**: `gr = base*(red_amount/100)*g(x+11,y+7, size*red_size, off 1)`, `gg` with green amount/size at (x+23,y+19, off 2), `gb` with blue amount/size at (x+37,y+31, off 3).
- **Monochrome mode**: one field at `size*red_size`, `(x+17,y+29, off 1)`, amplitude `0.16*amt*((ra+ga+ba)/300)*tw*tmod*lf` added equally to R, G, B.
- **Log Grain**: `out_c = decode(encode(img_c) + g_c)` with `encode(v) = log2(1+15v)/4`, `decode(e) = (2^(4e)-1)/15`; otherwise `out_c = img_c + g_c`. Clamp 0..1 and premultiply by alpha.

**Early-out**: alpha 0, or `sharpen <= 0` together with (`grain_amount <= 0` or all channel amounts 0), returns the source unchanged. Presets in the manifest either select a `grain_preset` or use Custom with explicit values; `neutral_bypass` sets sharpen 0 and grain_amount 0.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| `sharpen` | float | 0 | 0..100 | Sharpening | Sharpens the image before noise application: adds (source - 4-neighbor average) * 1.8*sharpen/100 at 1 px radius. |
| `sharpen_edges_only` | bool | true | on / off | Sharpening | When on, sharpening is gated to edges: weight = smoothstep(0.02, 0.09, max(/dL/dx/, /dL/dy/)) from the left/right and up/down luma gradients. When off, sharpening applies uniformly. |
| `grain_amount` | float | 50 | 0..100 | Grain | Master amount of grain applied to the image: base amplitude 0.16 * grain_amount/100, scaled by tonal weights, Texture modulation, channel amounts and preset. |
| `grain_preset` | enum | Custom | Custom / 16mm Fine / 35mm Classic / 8mm Coarse / Clean Digital / Vintage Heavy | Grain | Grain look preset that populates Size, Texture, Log Grain, Monochrome Grain, channel amounts/sizes and Highlight/Midtone/Shadow. Custom uses the parameter values below directly; any other option overrides those grain fields. |
| `size` | float | 1.6 | 0.5..8 | Grain | Base grain cell size in pixels (clamped 0.5..8). Larger values make coarser grain clumps; multiplied by each channel's size multiplier. |
| `texture` | float | 30 | 0..100 | Grain | How much the original image influences grain placement: local source detail (luma minus 4-neighbor mean, scaled x5 and clamped -1..1) modulates grain amplitude (0.35 + 2.2*/detail/) and biases grain toward detail. |
| `log_grain` | bool | false | on / off | Grain | When on, grain is generated in a log-encoded domain: encode log2(1+15v)/4, add grain, decode (2^(4e)-1)/15. This compresses grain in highlights for a more filmic response (grain amplitude scaled 0.85). |
| `monochrome_grain` | bool | false | on / off | Grain | When on, one monochrome noise field (using red_size and the average of red/green/blue amounts) drives all three channels. When off, red/green/blue use independent fields, amounts and sizes. |
| `red_amount` | float | 100 | 0..200 | Channels | Grain amount for the red channel as a percentage of the base amplitude (100 = preset/neutral amount). In Monochrome Grain mode only the average of the three channel amounts is used. |
| `green_amount` | float | 100 | 0..200 | Channels | Grain amount for the green channel as a percentage of the base amplitude. |
| `blue_amount` | float | 100 | 0..200 | Channels | Grain amount for the blue channel as a percentage of the base amplitude. |
| `red_size` | float | 1 | 0.25..4 | Channels | Multiplier on Size for the red channel's grain lattice (also the mono field size in Monochrome Grain mode). |
| `green_size` | float | 1 | 0.25..4 | Channels | Multiplier on Size for the green channel's grain lattice. |
| `blue_size` | float | 1 | 0.25..4 | Channels | Multiplier on Size for the blue channel's grain lattice. |
| `highlight` | float | 100 | 0..200 | Tonal Range | How much grain appears in image highlights: weight = smoothstep(0.5,1.0,L), scaled by highlight/100. |
| `midtone` | float | 100 | 0..200 | Tonal Range | How much grain appears in image midtones: weight = 1 - shadow - highlight weight, scaled by midtone/100. |
| `shadow` | float | 100 | 0..200 | Tonal Range | How much grain appears in image shadows: weight = 1 - smoothstep(0.0,0.5,L), scaled by shadow/100. |

## Presets

| Preset | Description | Parameter overrides |
| --- | --- | --- |
| `16mm_fine` | Fine 16mm-style grain with light edge sharpening. | `{"grain_preset":"16mm Fine","grain_amount":55,"sharpen":10,"sharpen_edges_only":true}` |
| `35mm_classic` | Classic 35mm color grain with balanced tonal response and mild edge sharpening. | `{"grain_preset":"35mm Classic","grain_amount":60,"sharpen":15,"sharpen_edges_only":true}` |
| `8mm_coarse` | Coarse monochrome 8mm grain with strong texture influence, no sharpening. | `{"grain_preset":"8mm Coarse","grain_amount":70,"sharpen":0}` |
| `clean_digital` | Very fine restrained grain for clean digital or CGI sources with crisp edge sharpening. | `{"grain_preset":"Clean Digital","grain_amount":45,"sharpen":20,"sharpen_edges_only":true}` |
| `vintage_heavy` | Heavy vintage look with larger log-domain color grain, strong texture and shadow-weighted response. | `{"grain_preset":"Vintage Heavy","grain_amount":80,"sharpen":12,"sharpen_edges_only":true}` |
| `custom_mono_35mm` | Manual monochrome 35mm grain using explicit channel and tonal parameters, plus edge sharpening. | `{"grain_preset":"Custom","grain_amount":60,"size":1.8,"texture":30,"log_grain":false,"monochrome_grain":true,"red_amount":110,"green_amount":110,"blue_amount":110,"red_size":1,"green_size":1,"blue_size":1,"highlight":55,"midtone":105,"shadow":125,"sharpen":20,"sharpen_edges_only":true}` |
| `sharpened_grain` | Crisp sharpened plate with textured color grain and slightly larger blue grain. | `{"grain_preset":"Custom","grain_amount":55,"size":1.5,"texture":45,"log_grain":false,"monochrome_grain":false,"red_amount":100,"green_amount":100,"blue_amount":110,"red_size":1,"green_size":1,"blue_size":1.15,"highlight":50,"midtone":100,"shadow":115,"sharpen":55,"sharpen_edges_only":true}` |
| `neutral_bypass` | Pass-through: Sharpen 0 and Grain Amount 0 leave the source untouched. | `{"grain_preset":"Custom","sharpen":0,"grain_amount":0}` |

## Limitations, approximations and fuel

- **Procedural approximation**: Renoiser's vendor grain plates, noise profiles and preset data are unpublished. Grain here is compact 4-tap value noise per channel (at most 3 fields in color mode, 1 in monochrome), animated every frame with `frame` as the temporal seed; it is deterministic for a given frame number and pixel coordinate (no temporal blur/optical flow).
- **Texture** is a local 5-tap luma-detail heuristic (no feature-aware placement or rebuilding of edges).
- **Fuel**: single-pass shader with no named passes. With grain active, color mode evaluates 3 value-noise fields (4 hash calls each = 12 hashes) plus 4-neighbor taps for sharpen and/or texture; closed-form work stays far below the default 1024 fuel-per-pixel budget. Early-out skips all neighbor and hash work when sharpen and grain are zero.
