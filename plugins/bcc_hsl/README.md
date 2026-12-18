# BCC HSL

NinoCut MainFX effect `com.themikudev.mainfx.bcc_hsl` — a clean-room remake of **BCC HSL** from Boris FX Continuum 2027 (catalog id `fx-bcc-bcc-color-and-tone-bcc-hsl`, vendor Boris FX Continuum 2027, category BCC Color and Tone).

> Clean-room notice: implemented 1:1 from public documentation only (function, control list and control descriptions); no Boris FX source code, presets or assets were copied, and the effect is not endorsed by or affiliated with Boris FX. Boris FX does not publish the original formulas, defaults or ranges, so the working-space math and defaults below are NinoCut's own clean-room choices.

## Behavior

For every pixel the shader unpremultiplies the RGBA8 source to straight RGB, clamps it to 0..1, converts it to the selected Color Space, adjusts hue/saturation/lightness there, converts back to RGB, clamps, blends with the original and re-premultiplies by the unchanged alpha. The operation is per-pixel and closed-form (no loops, taps, buffers or passes).

### Working spaces

Let `max = max(r,g,b)`, `min = min(r,g,b)`, `delta = max - min` and `H` be the standard hue angle in degrees (0 = red, 120 = green, 240 = blue; 0 for neutral pixels). Each model stores a normalized saturation `S` and a lightness-like coordinate `L`:

| Color Space | L (brightness coordinate) | S (saturation, 0..1) | Inverse |
| --- | --- | --- | --- |
| HSL | `L = (max + min) / 2` | `delta / (1 - abs(2L - 1))` (0 when delta = 0) | `C = (1 - abs(2L' - 1)) * S'`, `m = L' - C/2`, `rgb = m + C * pure(H')` |
| Legacy | same as HSL | same as HSL | same as HSL |
| HSV | `L = max` | `delta / max` (0 when max = 0) | `C = L' * S'`, `m = L' - C`, `rgb = m + C * pure(H')` |
| HSI | `L = (r + g + b) / 3` | `1 - min / L` (0 when L = 0) | `rgb = L'(1 - S') + pure(H') * 3 L' S' / (1 + x)`, `x = pure_r + pure_g + pure_b - 1` |
| HSP | `L = sqrt(0.299 r^2 + 0.587 g^2 + 0.114 b^2)` (perceived brightness) | `delta / max` (HSV-style) | `u = (1 - S') + S' * pure(H')`; `rgb = u * L' / P(u)` with `P(u) = sqrt(0.299 u_r^2 + 0.587 u_g^2 + 0.114 u_b^2)` |
| HSLuma | `L = 0.2126 r + 0.7152 g + 0.0722 b` (Rec.709 luma) | `delta / max` (HSV-style) | `u = (1 - S') + S' * pure(H')`; `rgb = u * L' / Y(u)` with `Y(u) = 0.2126 u_r + 0.7152 u_g + 0.0722 u_b` |

`pure(H)` is the fully saturated hue color with channels `{1, x, 0}` (hue sector `H / 60`, `x = 1 - abs(mod(H/60, 2) - 1)`). The HSP and HSLuma inverses are closed-form because both P and Y are homogeneous of degree 1: the unit-hue color is scaled so its P or Y equals the adjusted coordinate. All six models are exact identities at the neutral defaults.

**Legacy:** the original pre-selector behavior is undocumented; NinoCut maps Legacy to the classic HSL double-cone path (identical to HSL) for host-preset compatibility.

### Adjustments

- **Hue / Hue Fine Control:** `H' = mod(H + hue + hue_fine, 360)`. Hue is a continuous float in degrees; Hue Fine Control is an integer in 1-degree increments. Neutral pixels have S = 0 and stay neutral.
- **Saturation:** `S' = clamp(S * saturation / 100, 0, 1)`. 100% is unchanged, 0% gives S = 0 (grayscale at the same L), 200% doubles saturation up to the full range of the model.
- **Lightness:** with `t = clamp(lightness / 100, -1, 1)`, `L' = clamp(L + t * (1 - L), 0, 1)` for t >= 0 (toward white) and `L' = clamp(L + t * L, 0, 1)` for t < 0 (toward black). This moves L, max (HSV), I (HSI), P (HSP) or Y (HSLuma) depending on the chosen Color Space. -100% yields black and +100% white (for HSP/HSLuma gray at P/Y = 1, i.e. white).
- **Mix with Original:** `out = mix(src_straight, clamp(filtered, 0, 1), mix / 100)`; 100% = fully filtered, 0% = original.

### Alpha

RGB is unpremultiplied (dividing by alpha, or 0 when alpha = 0), processed in straight color, clamped to 0..1 and re-premultiplied by the untouched alpha. Alpha is preserved bit-for-bit; fully transparent pixels remain transparent black.

## Parameters

``{paramsTable(params)}``

## Presets

| Preset | Description |
| --- | --- |
| `vivid` | HSL saturation boost to 140%. |
| `desaturate_50` | Halves HSL saturation. |
| `monochrome` | Removes all saturation (neutral gray at each pixel lightness). |
| `warm_cycle` | Rotates hue +25 degrees with a slight saturation lift (110%). |
| `cool_shift` | Rotates hue -35 degrees with a slight saturation lift (115%). |
| `hsv_boost` | HSV working space, saturation 125%, lightness +10%. |
| `hsi_lift` | HSI working space, hue +15 degrees, saturation 110%, lightness +8%, mix 85%. |
| `luma_darken` | HSLuma working space, saturation 110%, lightness -20%. |

## Clean-room choices, caps and approximations

- Documented controls implemented: Color Space (Legacy, HSI, HSL, HSV, HSP, HSLuma), Hue, Hue Fine Control, Saturation, Lightness, Mix with Original. The documented shared host features Mocha Mask/Track, Pixel Chooser, Compare Mode and BCC+ GPU Rendering are host-side UI features and are not part of this WASM effect (use NinoCut masks/compositing instead).
- Defaults/ranges chosen by NinoCut because Boris FX does not publish them: Color Space `HSL`; hue 0 deg (-180..180); hue_fine 0 deg (-180..180, int); saturation 100% (0..200%); lightness 0% (-100..100%); mix 100% (0..100%).
- Legacy = HSL path; HSP and HSLuma use HSV-style saturation with a homogeneous scaled brightness/luma to keep the transform closed-form and exactly invertible at defaults. These are clean-room approximations, not bit-exact Boris FX output.
- Source: 8-bit RGBA8 premultiplied only; color math runs in 0..1 straight RGB and clamps back into the RGB cube, so boosted saturation or lightness can clip channels. No HDR/float pipeline.
- Cost: single closed-form pixel pass, zero texture taps beyond the implicit source pixel, zero loops; trivially inside the 200M fuel budget at any resolution.

## License

MIT. Original NinoCut clean-room shader and documentation; no third-party code or assets bundled.
