# BCC+ Center Spot

NinoCut MainFX effect `com.themikudev.mainfx.bcc_center_spot` — a clean-room, single-file remake of the documented Boris FX Continuum 2027 effect **BCC+ Center Spot** (BCC Optical Diffusion), implemented only from public research notes and published control descriptions. No Boris FX source code, binaries, LUTs, presets or assets were used.

## Behavior

BCC+ Center Spot diffuses and blurs distracting backgrounds while keeping a center spot in focus. The spot can be moved and resized, and the amount of blur is adjustable. The research notes list the controls View (Output / Spot), Blur X, Blur Y and Blur Gang; the remaining photometric controls are clean-room choices documented below.

### Clean-room implementation

A single `rgba8` shader pass:

1. Unpremultiplies the source RGB (alpha is preserved untouched).
2. Builds an elliptical spot matte from `position` (normalized 0..1), `size` (radius as a fraction of half the shorter frame side) and `aspect_ratio` (axis scales `2^(±0.8·a)`). A smoothstep of half-width `max(size·feather/100, 0.004) + 0` feather-normalized units gives `mask = 1` inside the spot and `0` in the background.
3. Blurs the premultiplied source with a **5-tap cross kernel** (centre weight 0.36, four axis taps 0.16 each) using nearest clamped sampling. Tap spacing is `blur/100 · 0.08 · min(width,height)`, capped at 128 px per axis. `blur_gang` makes Blur Y follow Blur X. The blurred taps are un-premultiplied by the blurred alpha so transparent regions stay clean.
4. Composites `mix(blurred, source, mask)`, applies Mix with Original, then re-premultiplies by the untouched source alpha.

`view = Spot` outputs the spot matte as premultiplied grayscale and ignores blur/mix.

### Parameters

| Name | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- |
| view | enum | Output | Output, Spot | Effect controls |
| position | vec2 | [0.5, 0.5] | -1..2 per axis | Spot Group |
| size | float | 30 | 0..100 (%) | Spot Group |
| aspect_ratio | float | 0 | -100..100 (negative wider, positive taller) | Spot Group |
| feather | float | 40 | 0..100 (%) | Spot Group |
| blur_x | float | 35 | 0..100 (%) | Blur Group |
| blur_y | float | 35 | 0..100 (%) | Blur Group |
| blur_gang | bool | true | bool | Blur Group |
| mix_with_original | float | 0 | 0..100 (%) | Spot Group |
| gpu_rendering | enum | Default | Default, 16 Bit Float, 32 Bit Float, Disabled | Effect controls |

### Presets

`neutral_focus`, `portrait_spot`, `soft_oval`, `wide_rack_focus`, `heavy_background`, `anamorphic_blur`, `spot_matte_view`, `half_mix`.

### Fuel / performance

- Neutral early-out: Output view with zero blur (or Mix = 100) is a zero-tap passthrough.
- At most 5 taps per channel (4 neighbours + centre, nearest sampling) per pixel; Spot view is a zero-tap matte.
- Radius is capped at 128 px per axis; no intermediate passes or persistent state.

### Clean-room approximations and limitations

- Single-pass 5-tap cross blur instead of a full separable Gaussian; large blur amounts look softer/blockier than a multi-pass blur by design (fuel budget).
- Position, Size, Aspect Ratio, Feather and the elliptical (non-superellipse) spot shape are clean-room controls; the official page documents only View, Blur X, Blur Y and Blur Gang.
- Masking (Mocha/Pixel Chooser), Compare Mode and GPU float rendering are not implemented; `gpu_rendering` is parity-only.
- Output is source-sized RGBA8; alpha is preserved and RGB is processed unpremultiplied.

## Files

`marketplace.json`, `effect.ncut`, `README.md`, `SKILL.md`.
