# EdgeFlash

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_edgeflash` (clean-room remake of Boris FX Sapphire 2027 EdgeFlash, Composite category). Primary source: public Sapphire documentation (`https://borisfx.com/documentation/sapphire/ae/edgeflash/`).

EdgeFlash applies a glow from the Front clip to the Back clip and another from the Back clip to the Front, then composites Front over Back, so a composite appears as if both layers were exposed together on film. This port implements the documented inputs, controls and Output modes with direct bounded per-pixel/channel math. Sapphire internals are undocumented, so kernel shape, LightWrap math and opacity/matte details are clean-room approximations (see below).

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| source (implicit) | Foreground | yes | Current layer / Front clip, RGBA8 premultiplied. |
| `background` | background | no | Back clip. Sampled 1:1 at source pixel coordinates with bilinear filtering and clamp wrap: `input_*(\"background\", x, y, 1.0, 0.0)`. When omitted it samples as transparent black, so Comp/Foreground output equals the flashed Front and Background output is transparent black. |
| `matte` | matte | no | Opacity matte for the Foreground. Made monochrome by `matte_use` (Alpha = matte alpha, Luma = Rec.709 luma of matte RGB), then optionally inverted by `invert_matte`. When omitted the Foreground alpha is used (and optionally inverted). Pass via `--effect-input matte=<file>`. |

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| `mode` | enum | Original | Original, LightWrap | Flash | Original adds raw blurred layer glows. LightWrap uses coverage-normalized blur colors, Screen blending and confines the Front wrap outside the Front matte. |
| `fg_flash_amp` | float | 0.8 | 0..4 (x) | Flash | Amount of flashing from Front onto Back. |
| `bg_flash_amp` | float | 0.8 | 0..4 (x) | Flash | Amount of flashing from Back onto Front. |
| `flash_width` | float | 0.088 | 0..4 (x short side) | Flash | Gaussian sigma = value * min(width, height) px. |
| `fg_lights` | float | 1 | -8..8 (x) | Front | Scales Front before flash. |
| `fg_darks` | float | 0 | -8..8 (level) | Front | Adds gray to darker regions of Front: `c + darks * max(1 - c, 0)`. |
| `fg_saturation` | float | 1 | 0..8 (x) | Front | Scales Front saturation around Rec.709 luma. |
| `bg_lights` | float | 1 | -8..8 (x) | Back | Scales Back before flash. |
| `bg_darks` | float | 0 | -8..8 (level) | Back | Adds gray to darker regions of Back. |
| `bg_saturation` | float | 1 | 0..8 (x) | Back | Scales Back saturation around Rec.709 luma. |
| `output` | enum | Comp | Foreground, Background, Comp | Output | Foreground: Front with flash from Back. Background: Back with flash from Front. Comp: both flashed, Front over Back. |
| `subpixel_widths` | bool | false | | Flash | On = fractional sigma; off = sigma rounded to whole pixels. |
| `comp_premult` | bool | true | | Output | On: Foreground RGB is premultiplied by the effective matte/alpha. Off: with a separate Matte, Foreground RGB is treated as straight. |
| `matte_use` | enum | Alpha | Luma, Alpha | Matte | Monochrome extraction from the optional Matte input. |
| `invert_matte` | bool | false | | Matte | Inverts the effective Front opacity matte. |
| `opacity` | enum | Normal | Normal, All Opaque, As Premult | Opacity | Opacity handling (see below). |

Documented Sapphire defaults are kept: Mode Original, Fg/Bg Flash Amp 0.8, Flash Width 0.088, Lights 1, Darks 0, Saturation 1, Output Comp, Subpixel Widths off, Comp Premult on, Matte Use Alpha, Invert Matte off, Opacity Normal. Where Sapphire lists "any" or "0 or greater", NinoCut applies practical caps (amps 0..4, width 0..4, lights/darks -8..8, saturation 0..8). The Sapphire table repeats "The amount of flashing from the Front onto the Back" for both Flash Amp rows; this port treats Bg Flash Amp as Back-onto-Front (consistent with the Output descriptions). `Show Flash Width` is an on-screen widget toggle on AE/Premiere with no pixel effect and is omitted.

## Clean-room algorithm

All work is in premultiplied float RGBA (0..1). Let `s = flash_width * min(width, height)`; if `subpixel_widths` is off, `s = round(s)`.

### 1. Layer decoding and tone

- **Front (source):** effective opacity `A_f`: with `opacity = Normal`: if the matte input is available it is the matte monochrome value (Alpha or Luma, inverted if requested); otherwise it is source alpha (inverted if `invert_matte`). `All Opaque`: `A_f = 1` and stored RGB is used as opaque straight color. `As Premult`: `A_f` comes from matte/source alpha as above and stored RGB is used directly as already-premultiplied color.
- **Front straight color (Normal only):** unpremultiply stored RGB by the source alpha; when a matte input is supplied, divide by `A_f` if `comp_premult` is on (matte-premultiplied RGB) or keep stored RGB straight if `comp_premult` is off. Zero alpha yields black.
- **Back (optional `background`):** `A_b` = background alpha (1 for All Opaque); straight color = stored RGB / `A_b` in Normal, stored RGB in All Opaque / As Premult. Missing background = zeros.
- **Tone per layer** (`lights`, `darks`, `sat`): `l = 0.2126r + 0.7152g + 0.0722b`; `c1 = (l + (c - l) * sat) * lights`; `c2 = c1 + darks * max(1 - c1, 0)`; clamped 0..1. Premultiplied layer value `P = clamp(c2) * A` (Normal / All Opaque) or `P = clamp(c2)` (As Premult).

### 2. Blurs (passes)

Five-tap separable Gaussian, weights `w(k) = exp(-0.5 k^2)` for `k = -2..2`, normalized by their sum; taps at `x + k*s` (horizontal) and `y + k*s` (vertical), bilinear, clamp wrap. Four passes: `ef_fgh` -> `ef_fgv` blur Front `(P_f, A_f)`; `ef_bgh` -> `ef_bgv` blur Back `(P_b, A_b)` (the Back passes early-out to zero when `background` is absent). Result: blurred Front glow `G_f` with blurred coverage `M_f`, blurred Back glow `G_b` with blurred coverage `M_b`.

### 3. Flash and output (shader)

- **Original:** `Front_flashed = clamp(P_f + G_b * bg_flash_amp * A_f)`; `Back_flashed = clamp(P_b + G_f * fg_flash_amp * A_b)`. Raw additive glows; the Back glow lands on the Front where the Front exists, and the Front glow spills onto the Back (scaled by Back alpha so transparent Back stays transparent).
- **LightWrap:** Screen blend `screen(a,b) = clamp(a + b - a*b)`. Wrap of Front onto Back = `(G_f / max(M_f, 0.05)) * (1 - A_f) * fg_flash_amp * A_b` (coverage-normalized, confined to outside the Front's opaque coverage). Wrap of Back onto Front = `(G_b / max(M_b, 0.05)) * (1 - (1 - M_f)^2) * A_f * bg_flash_amp` (full wrap where the Front is opaque, smooth onset around cutout edges).
- **Output:** Foreground = `(Front_flashed, A_f)`; Background = `(Back_flashed, A_b)`; Comp = `Front_flashed + Back_flashed * (1 - A_f)` with alpha `A_f + A_b * (1 - A_f)`. RGBA8 output is clamped 0..1, same dimensions.

## Clean-room approximations and limitations

- Internal blur kernel and LightWrap math are undocumented by Boris FX; the 5-tap Gaussian at sigma = Flash Width * short side, additive Original mode, coverage-normalized Screen LightWrap mode, and Back-onto-Front weighting by Front opacity are explicit NinoCut choices, not bit-exact reproductions.
- Flash Width is normalized to the short side (matching other MainFX ports), not a host-specific pixel convention.
- The matte is auto-detected: passing `--effect-input matte=...` replaces the Foreground alpha as the Front opacity matte; the optional `use_mask` switch used on mask-style plugins is not needed here.
- Mocha/tracking, host preset loading/saving and on-screen widgets are not included.

## Limits and fuel

- Output RGBA8 premultiplied, same dimensions. 4 passes + shader = 5 passes, 8 float channels of pass storage.
- Per pixel: Front horizontal pass 5 taps x (4 source + 4 optional matte channel loads), vertical pass 5 x 4 pass loads; Back passes skip all sampling without a Background; shader recomputes two pixels + 8 pass loads. Constant arithmetic, no loops in the shader, no frame dependence. Well inside the 1024 fuel/px budget on the 64x64 test size.

## Presets

| Preset | Description |
| --- | --- |
| `classic_flash` | Documented defaults (Original, 0.8/0.8, width 0.088, Comp). |
| `lightwrap_subtle` | LightWrap, 0.5/0.5 amps, width 0.06. |
| `soft_halo` | Original, fg 1.2 / bg 0.4, width 0.15. |
| `foreground_only_glow` | Output Foreground, bg amp 1.0, brighter/saturated Back. |
| `background_bleed` | Output Background, fg amp 1.4, brighter Front, width 0.12. |
| `wide_warm_wrap` | LightWrap, width 0.22, 0.9/0.9, saturated Front, brighter Back. |
| `opaque_subpixel_flash` | All Opaque, Subpixel Widths on, 1.0/0.6, width 0.1. |

## Build

`Build.exe --dir . --check --json` then `Build.exe --dir . --out <path>/plugin.wasm --no-package --json` (SDK 1.8.0).
