# Caustics

NinoCut MainFX clean-room effect `com.themikudev.mainfx.sapphire_caustics` (catalog `fx-sapphire-caustics`, vendor Boris FX Sapphire 2027, category Procedural Textures, plug-in id S_Caustics). Built only from the public Boris FX documentation summary, documented inputs and the documented control table in research/parts/third_sapphire.md. No Sapphire source code was copied; internal formulas are clean-room definitions documented below.

## Behaviour

Simulates the bright light filaments formed when rays are refracted or reflected by a curved water-like surface. Ray Density sums warped wave layers, Frequency sets pattern size, Complexity adds higher-frequency structure, Ray Focus sharpens the filaments and Ray Blur softens them; Speed and Shift animate the pattern seamlessly. An optional Bumps height map bends the ray domain through its luminance gradient. The caustic scalar is ramped between Color0 (+Offset0) and Color1 * Brightness1, combined with the Background (optional background input or the source) via Caustic Only/Mult/Add/Screen/Difference/Overlay, and blended through the optional Mask; same-size premultiplied RGBA8 output.

### Algorithm (clean-room)

- **Coordinates**: frame-centred, normalised by the smaller frame dimension (1 = min(width, height)). Shift is added in these frame units, and Speed drifts the domain slowly over time.
- **Domain warp**: two deterministic 2D value-noise taps (`noise2`, moving with Speed) offset the sample domain by up to 0.9 / max(Frequency, 0.2) frame units, producing continuous bubbling motion.
- **Bumps input**: when `bumps` is supplied, four bilinear luminance taps at radius `1 + Blur Bump Image * 24` px build the height gradient; the gradient bends the ray domain by `(0.7 + 0.05 * Ray Focus)` per unit, coupling the caustic pattern to the bump image.
- **Ray layers**: `Ray Density` (integer 1..5) layers are summed with decaying amplitude (0.58^i); each layer rotates the domain by an angle driven by Complexity, scales frequency by `Frequency * (0.55 + 0.08 * Complexity)` times `(1.32 + 0.14 * Complexity)^i`, and evaluates `sin(phase) * cos(second-phase)` with noise phase modulation. The normalised sum `fv` forms an interference field.
- **Filaments**: two ridged zero-crossing terms `r1 = (1 - 1.15|fv|)^sharp` and `r2 = (1 - 2.6|fv|)^(1.6 sharp + 2)` are combined as `clamp(r1 + 0.55 r2, 0, 1)`. `sharp = (0.9 + 0.42 * Ray Focus) * clamp(1 - 4.5 * Ray Blur, 0.08, 1)`, so Ray Focus sharpens and Ray Blur softens the caustic network.
- **Colour ramp**: `mix(clamp(Color0 + Offset0), clamp(Color1 * Brightness1), caustic)` per channel (straight, clamped 0..1).
- **Combine / opacity / mask**: texture is combined with the Background (optional `background` input, else the source pixel) via Caustic Only / Mult / Add / Screen / Difference / Overlay (Overlay uses the background as base). Input Opacity All Opaque/Normal/As Premult controls unpremultiplication, Output Opacity forces opaque or copies source alpha. The optional mask (Luma of straight RGB or Alpha, capped 5-tap separable Gaussian Blur Mask, Invert Mask) blends the result with the straight Source clip; output is premultiplied RGBA8 at source dimensions.

### Fuel, limits and approximations

- **Fuel**: 3 mask passes (`ca_mask_prep`, `ca_mask_h`, `ca_mask_v`) plus the final shader (4 pass/shader units, limit 8). Mask passes do no sampling unless `use_mask` is on and a mask input is available; with the mask they use 1 + 5 + 5 scalar taps per pixel. The shader performs 2 value-noise calls, `Ray Density` (1..5) layer iterations with two trig calls each, and 2 `pow` calls per pixel; with a `bumps` input it adds 12 bilinear RGB taps. No source resampling otherwise. At 1920x1080 the per-pixel cost stays well inside the 1.8.0 fuel budget (base 200M + 1024/pixel, cap 2B); very large 4K+ frames with Ray Density 5 can approach the cap, so lower Ray Density or render smaller regions if fuel is exhausted.
- **Approximations**: The official ray-traced caustic simulation is not published; this clean-room version substitutes an analytic warped wave-field network with bounded layers and 5-tap bump gradient taps. Internal constants (layer frequency/angle scaling, 0.58 amplitude decay, ridge coefficients, 0.9/0.42 focus scaling and 4.5 blur scaling) are clean-room definitions chosen from the documented control descriptions. Seed is capped at 10000 and Shift at +-100 for bounded, stable noise inputs. `Show Shift` is an on-screen widget toggle in AE/Premiere and is not exposed as a render parameter; all other documented effect-specific controls plus Input/Output Opacity and the shared Mask controls are present (`use_mask` is the NinoCut integration toggle for the optional Mask input).

## Controls

21 typed parameters, 5 presets, optional inputs `background` (background), `bumps` (map), `mask` (matte), output rgba8 at the same dimensions (premultiplied). Parameter values outside the listed bounds are clamped internally as documented. Enums and toggles are non-animatable; float/int/color/vec2 controls are animatable.

| Parameter | Label | Type | Default | Bounds / Options | Group | Description |
| --- | --- | --- | --- | --- | --- | --- |
| `ray_focus` | Ray Focus | float | 15 | 0..50 | Rays | Alters the ray convergence to bring the caustic pattern into or out of focus; higher values give thinner, brighter filaments. Default 15, range 0..50. |
| `ray_density` | Ray Density | int | 2 | 1..5 | Rays | Number of warped ray layers summed into the caustic pattern; higher values add finer crossing filaments. Integer default 2, range 1..5. |
| `ray_blur` | Ray Blur | float | 0.02 | 0..0.2 | Rays | Softens the caustic pattern by lowering effective filament sharpness. Default 0.02, range 0..0.2. |
| `frequency` | Frequency | float | 3 | 0.1..20 | Rays | Frequency of the caustic pattern; increase for more and smaller elements, decrease for fewer and larger ones. Default 3, range 0.1..20. |
| `complexity` | Complexity | float | 2.5 | 0..5 | Rays | Adds high-frequency components inside the caustic pattern through layer frequency scaling and phase modulation. Default 2.5, range 0..5. |
| `shift` | Shift | vec2 | [0, 0] | — | Transform | Translation of the caustic pattern in frame units (1 = smaller frame dimension; clean-room bounded +-100). Default [0, 0]. |
| `speed` | Speed | float | 1 | 0..10 | Animation | Animation speed of the caustic pattern; 0 freezes the motion. Default 1, range 0..10. |
| `seed` | Seed | float | 0.123 | 0..10000 | Animation | Deterministic seed for the warped ray pattern; identical values give identical results, different values give different caustics. Default 0.123; clean-room bounded 0..10000. |
| `blur_bump_image` | Blur Bump Image | float | 0 | 0..1 | Bumps | Softens the optional Bumps height map before its gradient is taken (widens the 5-tap gradient stencil); no effect without a bumps input. Default 0, range 0..1. |
| `brightness1` | Brightness1 | float | 0.5 | 0..8 | Colour | Scales the brightness of Color1 (the brighter ramp stop); increase for more contrast. Default 0.5, range 0..8. |
| `color1` | Color1 | color | [1, 1, 1] | — | Colour | Colour of the brighter parts of the caustic texture (ramp stop 1, scaled by Brightness1). Default rgb [1, 1, 1]. |
| `color0` | Color0 | color | [0, 0.05, 1] | — | Colour | Colour of the darker parts of the caustic texture (ramp stop 0, shifted by Offset0). Default rgb [0, 0.05, 1]. |
| `offset0` | Offset0 | float | 0 | -4..4 | Colour | Adds this value to Color0; decrease to a negative value for more contrast between dark and bright caustic regions. Default 0; clean-room bounded +-4. |
| `bg_brightness` | Bg Brightness | float | 1 | 0..8 | Composite | Scales the brightness of the Background before combining. Default 1, range 0..8. |
| `bg_combine` | Bg Combine | enum | Screen | Caustic Only / Mult / Add / Screen / Difference / Overlay | Composite | How the caustic texture is combined with the Background (optional background input, else the source): Caustic Only ignores the background; Mult/Add/Screen/Difference/Overlay blend straight channels with Overlay using the background as base. Default Screen. |
| `input_opacity` | Input Opacity | enum | Normal | All Opaque / Normal / As Premult | Alpha | How input opacity is interpreted: All Opaque treats stored RGB as opaque, Normal unpremultiplies by alpha, As Premult uses stored premultiplied RGB. Default Normal. |
| `output_opacity` | Output Opacity | enum | Copy From Input | All Opaque / Copy From Input | Alpha | Output alpha: All Opaque outputs alpha 1; Copy From Input copies the source layer alpha. Default Copy From Input. |
| `use_mask` | Use Mask Input (NinoCut) | bool | false | — | Mask | NinoCut integration toggle: blend the result with the source through the optional mask image input (white = caustic result, black = source). Active only when the mask input is supplied. Default off (Sapphire Mask: None). |
| `mask_use` | Mask Use | enum | Luma | Luma / Alpha | Mask | How the mask input becomes a monochrome matte: Luma uses Rec.709 luminance of straight RGB, Alpha uses mask alpha. Default Luma. |
| `blur_mask` | Blur Mask | float | 0.05 | 0..100 | Mask | Blurs the matte by this radius (capped 5-tap separable Gaussian) before blending; no effect unless the mask input is supplied. Default 0.05, range 0..100. |
| `invert_mask` | Invert Mask | bool | false | — | Mask | Inverts the matte so the effect applies where the mask is black instead of white. Default off. |

## Inputs and output

- **`background`** (role `background`, optional): Optional Background clip to combine with the caustic texture (--effect-input background=<png>). When omitted, the implicit source layer is the background. Ignored in Caustic Only mode.
- **`bumps`** (role `map`, optional): Optional Bumps height-map clip (--effect-input bumps=<png>). Its luminance gradient bends the caustic ray domain; Blur Bump Image widens the 5-tap gradient stencil. When omitted the pattern is purely procedural.
- **`mask`** (role `matte`, optional): Optional mask clip (--effect-input mask=<png>). Active only when use_mask is on: white areas use the caustic result, black areas keep the source. Mask Use selects Luma or Alpha; Blur Mask applies a capped 5-tap separable Gaussian; Invert Mask flips the matte.
- **Output**: formats ["rgba8"], dimensions "same", premultiplied RGBA8.

## Presets

- **`classic_pool`**: Documented Sapphire defaults: blue-to-white caustics at Frequency 3, Complexity 2.5, Ray Focus 15, Ray Density 2, Ray Blur 0.02, Brightness1 0.5, Color0 [0, 0.05, 1], Color1 [1, 1, 1], combined with Screen.
- **`tropical_lagoon`**: Larger turquoise lagoon caustics with a brighter cyan-white ramp and gentle motion.
- **`golden_sunset`**: Warm amber caustics overlaid with Overlay to tint the background like low sun through water.
- **`deep_blue_add`**: Fine deep-blue caustics added onto a dimmed background for underwater light shafts.
- **`slow_giant`**: Slow, broad caustic webs with a third ray layer and softer focus for large surfaces.

## Usage

```powershell
ninocut render start project.json --output out.mp4 --frames 0:120 `
  --effect-plugin com.themikudev.mainfx.sapphire_caustics --effect-preset classic_pool `
  --effect-params '{"ray_focus": 15}' --session-id <ID> --json
```

Supply optional inputs with repeatable `--effect-input name=path.png` flags.
Presets are applied first and `--effect-params` overrides are layered on top; see SKILL.md for recommended ranges.
