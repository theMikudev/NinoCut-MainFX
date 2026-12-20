# StretchFrameEdges

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_stretchframeedges`. Clean-room remake of Boris FX Sapphire 2027 "StretchFrameEdges" (`S_StretchFrameEdges`, Warps & Shake / Distort) from public documentation; no vendor source was copied. Output is premultiplied `rgba8`, same dimensions.

## Documented behavior

Stretches the edges of a 4:3 image while preserving the center, to hide black pillars in a 16:9 comp. The effect squeezes the middle part of the source (since viewing a 4:3 image in a 16:9 comp normally stretches it out), leaves the outer edges unsqueezed so the image reaches the frame edges, and the left/right edge portions appear stretched horizontally. Works with any aspect ratio.

- **Center Squeeze** (0..2, default 1.33): squeeze factor of the center; 4/3 fits 4:3 into 16:9.
- **Center Width** (0..0.99, default 0.4): fraction of the frame occupied by the uniformly squeezed center (the middle half if 0.5).
- **Border Width** (0..1, default 0): leaves black borders at the edges so edges stretch less.
- **Shift X** (-1..1, default 0): shifts the image left/right to keep the interesting part in the center; reveals edges unless Wrap is Tile/Reflect.
- **Smooth** (0..1, default 0.5): 0 = linear edge stretch with a visible slope seam; 1 = seam hidden by matching the center slope at the boundary.
- **Wrap** No/Tile/Reflect (default No).

## Clean-room math (approximations documented)

Horizontal-only inverse mapping (vertical coordinate passes through unchanged). Let `hx = (width-1)/(2*width)` (frame half-extent in frame-width units), `c = hx*Center Width`, `edge = clamp(hx*(1-Border Width), c+1e-6, hx)`, `cs = min(c*Center Squeeze, 0.9999*hx)`, and effective center slope `s_eff = cs/c`.

- Center zone `|t| <= c`: source offset `u = t*s_eff` (uniform squeeze; at Center Squeeze 1.33 the center is compressed forward by 0.75).
- Edge zone `c < |t| <= edge`: remaining source half-width `hx-cs` maps onto `edge-c` with linear slope `m = (hx-cs)/(edge-c)`. With `v = (|t|-c)/(edge-c)`, the shaping curve is `g(v) = v + A*v*(1-v)*(1-2v)`, where `A = Smooth * clamp(s_eff/m - 1, -0.95, 0.95)`. At Smooth 0 this is the linear stretch; at Smooth 1 the derivative matches the center slope at the seam (`g'(0)=1+A`), hiding the kink while making the very edge more distorted. `A` is clamped so the mapping stays monotonic.
- Border zone `|t| > edge`: source offset continues linearly beyond `hx` with slope `m`, so Wrap No yields transparent black borders while Tile/Reflect fill them with repeated/mirrored source.
- Shift X subtracts `Shift X*width` from the source x coordinate (positive shifts the image right). Z Dist is not a parameter of this effect.
- Sampling: **single nearest source sample per pixel** (filter 0); Wrap No checks bounds and outputs transparent black outside; Tile/Reflect use native repeat/mirror (wrap indices 1/2).
- Neutral early-out: Center Squeeze such that `s_eff = 1`, Border Width 0 and Shift X 0 is an exact identity copy.
- Not implemented: none beyond host UI/Mocha suite (effect has no Mocha controls).

## Parameters

| Name | Type | Default | Range | Description |
| --- | --- | --- | --- | --- |
| center_squeeze | float | 1.33 | 0..2 | Amount to squeeze the center portion horizontally. |
| center_width | float | 0.4 | 0..0.99 | Fraction of frame width for the uniformly squeezed center. |
| border_width | float | 0 | 0..1 | Fraction of frame width left as border at each side. |
| shift_x | float | 0 | -1..1 | Shifts the image left/right in frame widths. |
| smooth | float | 0.5 | 0..1 | Seam smoothing between center and edge zones (0 = linear edges). |
| wrap | enum | "No" | No, Tile, Reflect | Access outside the source image. |

## Presets

| Preset | Description | Parameters |
| --- | --- | --- |
| widescreen_fit | Documented defaults for 4:3 to 16:9. | {} |
| soft_16x9 | Hidden-seam blend, slightly wider center. | smooth=0.75, center_width=0.45 |
| border_frame | 8% black borders, mostly linear edge stretch. | border_width=0.08, smooth=0.3 |
| shift_right | 15% right shift with reflected exposed edges. | shift_x=0.15, wrap="Reflect" |
| tight_center | Narrower center, stronger squeeze, full smoothing. | center_width=0.3, center_squeeze=1.5, smooth=1 |
| tile_fill | Tiled fill with leftward shift and 5% borders. | wrap="Tile", shift_x=-0.1, border_width=0.05 |

## Fuel limits

- Single shader, **one nearest source sample per pixel**, no loops, no passes; constant tiny cost per pixel (a handful of arithmetic ops plus bounds check) and no matte input.
- Out-of-range source coordinates with Wrap No are rejected before sampling, so extreme Shift X or Border Width costs nothing extra.
