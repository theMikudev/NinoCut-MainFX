# BCC+ Diffusion

NinoCut MainFX effect `com.themikudev.mainfx.bcc_diffusion` — a clean-room, single-file remake of the documented Boris FX Continuum 2027 effect **BCC+ Diffusion** (BCC Optical Diffusion), implemented only from public research notes and published control descriptions. No Boris FX source code, binaries, LUTs, presets, texture library or assets were used.

## Behavior

BCC+ Diffusion creates atmosphere by reducing contrast and producing a glow around highlights or shadows. The official documentation lists a large texture library and the views Output, Matte and Texture. This clean-room build keeps the views and the documented look while replacing the texture library with a procedural grain field and exposing only compact, bounded controls.

### Clean-room implementation

A single `rgba8` shader pass:

1. Unpremultiplies the source RGB (alpha is preserved untouched).
2. **Procedural texture**: two octaves of `noise2` value noise, blended 0.65/0.35, with cell size `2·48^(texture_scale/100)` px (2..96 px). `Texture` view shows this layer as grayscale.
3. **Glow matte**: Rec.709 luma is compared with a smoothstep ramp centred on `position` with total width `range` (minimum 0.02). `target = Highlights` uses the ramp, `Shadows` uses `1 - ramp`, `Both` uses 1. `Matte` view shows the mask at the current pixel.
4. **5-tap cross diffusion**: five nearest clamped taps (centre weight 0.36, four axis taps 0.16 at spacing `blur/100 · 0.06 · min(width,height)`, capped at 128 px). Each tap is unpremultiplied, luma-masked and weighted by alpha; the accumulated emission is renormalised to a straight blurred layer.
5. **Composite**: the layer is tinted by `color`, modulated by `mix(1, 0.6 + 0.8·texture, texture_amount)`, scaled by `amount/100 · 1.2` and screen-blended over the source. Tones are then compressed around mid-gray 0.5 by `1 - 0.20·amount` (atmospheric contrast reduction), optionally trimmed by `contrast` and `saturation`, mixed back toward the source with `mix_with_original`, clamped and re-premultiplied.

### Parameters

| Name | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- |
| view | enum | Output | Output, Matte, Texture | Effect controls |
| amount | float | 45 | 0..100 (%) | Diffusion Group |
| blur | float | 35 | 0..100 (%) | Diffusion Group |
| target | enum | Highlights | Highlights, Shadows, Both | Diffusion Group |
| position | float | 55 | 0..100 (%) | Diffusion Group |
| range | float | 35 | 0..100 (%) | Diffusion Group |
| color | color | #ffffff | color | Diffusion Group |
| texture_scale | float | 40 | 0..100 (%) | Texture Group |
| texture_amount | float | 25 | 0..100 (%) | Texture Group |
| contrast | float | 0 | -100..100 | Color Correct Group |
| saturation | float | 0 | -100..100 | Color Correct Group |
| mix_with_original | float | 0 | 0..100 (%) | Diffusion Group |
| gpu_rendering | enum | Default | Default, 16 Bit Float, 32 Bit Float, Disabled | Effect controls |

### Presets

`neutral`, `soft_atmosphere`, `highlight_bloom`, `shadow_mist`, `full_diffusion`, `grainy_film`, `coarse_texture`, `warm_portrait`, `matte_view`, `texture_view`.

### Fuel / performance

- Neutral early-out: Output view with Amount 0 or Mix = 100 is a zero-tap passthrough; Matte and Texture views are zero-tap diagnostics.
- At most 5 nearest taps per channel per pixel, one pass, no intermediate buffers, no persistent state.
- Kernel spacing capped at 128 px.

### Clean-room approximations and limitations

- The official texture library is **not** reproduced; a deterministic two-octave procedural value-noise field stands in for it and is exposed through `texture_scale`, `texture_amount` and the `Texture` view.
- Only `View` (Output / Matte / Texture) is documented on the official page; Amount, Blur, Glow Around, Position, Range, Color, texture, contrast and saturation controls, their defaults and bounds are clean-room choices.
- Masking (Mocha/Pixel Chooser), Compare Mode and GPU float rendering are not implemented; `gpu_rendering` is parity-only.
- Output is source-sized RGBA8; alpha is preserved and RGB is processed unpremultiplied.

## Files

`marketplace.json`, `effect.ncut`, `README.md`, `SKILL.md`.
