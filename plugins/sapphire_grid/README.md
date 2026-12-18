# Grid

Clean-room NinoCut MainFX v3 remake of the **Boris FX Sapphire 2027 - Grid** effect (category Gradients, Grid & Shape, plug-in identifier S_Grid), rebuilt from the public vendor documentation only (controls, defaults, ranges, input descriptions and summary). No vendor code was used; the formulas below are an original clean-room implementation. The effect draws a perspective-projected line grid on a flat 3D plane and composites it over the background clip.

- Plugin id: `com.themikudev.mainfx.sapphire_grid`
- Effect name: `Grid`
- Output: `rgba8`, dimensions `same` (premultiplied RGBA, clamped 0..1)
- Inputs: implicit `source` (Background clip, premultiplied RGBA) and optional `mask` (role `matte`, `--effect-input mask=<png>`), enabled with `use_mask`.
- License: MIT. Not affiliated with or endorsed by Boris FX.

## Documented behavior (Sapphire 2027 Grid)

- Function: creates a line grid and composites it over a background clip. Latitude, Swing and Roll rotate the grid on different axes, while Shift and Z Dist translate and zoom it.
- Documented inputs: Background (the current layer), Mask (defaults to None; interpolates between the effect result and the Source clip, white = result, black = Source).
- Documented controls and defaults: Boxes [24 16], Grid Size 1, Grid Size X 1, Grid Size Y 0.75, Shift [0 0], Line Width 1.16, H Line Rel Width 1, V Line Rel Width 1, Major Line Spacing 4, Major Line Width 2.5, Brightness 1, Color rgb [1 1 1], Grid Opacity 1, Latitude 0 (-89..89), Swing 0, Roll 0, Z Dist 1, Tele Lens Width 1 (0.2..3), Bg Brightness 1, Combine Over / Exclusion / Grid Only, Opacity All Opaque / Normal / As Premult, Mask Use Luma / Alpha, Blur Mask 0.05, Invert Mask off.

## Clean-room behavior and formulas

### 1. Coordinates and grid object

Let \(W,H\) be the frame size, \(c_x=(W-1)/2\), \(c_y=(H-1)/2\), \(h=H/2\), \(a=W/H\). Centered screen-normalized coordinates are \(s_x=(x-c_x)/h\), \(s_y=(y-c_y)/h\) (y points down; the frame height spans -1..1 and the width spans -a..a).

The grid lives on the local plane \((u,v,0)\) at world \(z=0\); the camera sits at \((0,0,-d)\) with \(d=\)Z Dist and looks along +z, with focal length \(f=\)Tele Lens Width. Cell size before projection is

- \(c_w = 2a \cdot \text{Grid Size} \cdot \text{Grid Size X} / \text{Boxes X}\)
- \(c_h = 2 \cdot \text{Grid Size} \cdot \text{Grid Size Y} / \text{Boxes Y}\)

In output pixels at identity rotation this equals \(W/\text{Boxes X}\cdot\text{Grid Size}\cdot\text{Grid Size X}\) by \(H/\text{Boxes Y}\cdot\text{Grid Size}\cdot\text{Grid Size Y}\). The grid is finite: it spans \(|c_u| \le \text{Boxes X}/2\), \(|c_v| \le \text{Boxes Y}/2\) cells around the plane origin; outside, only the background shows. Grid Size, Grid Size X or Grid Size Y equal to 0 hides the grid.

Lines lie on integer cell boundaries. For even Boxes the lattice has a line through the plane origin (line index 0); for odd Boxes a cell center sits at the origin (offset 0.5). Cell coordinates are \(c_u = (u - \text{shift}_x\, 2a)/c_w\), \(c_v = (v - \text{shift}_y\, 2)/c_h\), so Shift is a translation in the grid plane measured in frame fractions (x: 1 = frame width, y: 1 = frame height, positive y = down). The finite bounds are tested on \(c_u, c_v\), so the whole shifted grid plane moves together.

### 2. 3D rotation and projection

Angles are converted from degrees. With \(R_y(\theta)=[[\cos\theta,0,\sin\theta],[0,1,0],[-\sin\theta,0,\cos\theta]]\) and \(R_x(\phi)=[[1,0,0],[0,\cos\phi,-\sin\phi],[0,\sin\phi,\cos\phi]]\) the grid plane is rotated by

\(R = R_y(\text{Roll}) \cdot R_x(-\text{Latitude}) \cdot R_y(\text{Swing})\).

Swing rotates the grid about its vertical axis in its initial frame, Latitude tilts it up/down (positive moves the top edge away from the camera), and Roll tilts it side to side in screen space. When Latitude is 0 the X rotation is the identity and \(R_y(\text{Roll})R_y(\text{Swing}) = R_y(\text{Roll}+\text{Swing})\), so Swing and Roll have the same effect - the one documented cross-parameter rule. Forward projection of a rotated world point \(P\) is \(s_x = f P_x/(d+P_z)\), \(s_y = f P_y/(d+P_z)\): larger Z Dist shrinks the grid, smaller enlarges it; larger Tele Lens Width zooms in and flattens perspective, smaller widens the view and strengthens perspective.

Each pixel is inverted in closed form. With the plane normal \(n = R\,(0,0,1)^T = (c_r s_s + s_r c_b c_s,\; s_b c_s,\; -s_r s_s + c_r c_b c_s)\) (sin/cos of Roll, Latitude, Swing abbreviated), ray \(D=(s_x/f, s_y/f, 1)\), denominator \(\Delta = n_z + n_x s_x/f + n_y s_y/f\), the intersection parameter is \(t = d\,n_z/\Delta\). Pixels with \(t \le 0\), \(|\Delta| \approx 0\) or an edge-on plane (\(n_z \approx 0\)) receive no grid. The world point is \(P=(t s_x/f,\; t s_y/f,\; t-d)\), and local plane coordinates follow from the rows of \(R^T\): \(u = R^T_{1\cdot} P\), \(v = R^T_{2\cdot} P\).

### 3. Anti-aliased lines, major lines and coverage

The screen-space gradients \(\nabla c_u, \nabla c_v\) (cells per pixel) are derived analytically from the inverse projection (no finite differences):

\(\partial P/\partial s_x = (t/f)\,[(1,0,0) - (n_x/\Delta)(X,Y,1)]\), \(\partial P/\partial s_y = (t/f)\,[(0,1,0) - (n_y/\Delta)(X,Y,1)]\), with \(X=s_x/f\), \(Y=s_y/f\), then divided by \(c_w h\), \(c_h h\). Let \(g_u=|\nabla c_u|\), \(g_v=|\nabla c_v|\).

A vertical line at cell coordinate \(k+\text{off}_x\) is at pixel distance \(d_u = |c_u-(k+\text{off}_x)|/g_u\); a horizontal line likewise with \(d_v\). The line half-thickness in output pixels is \(hw = 0.5\cdot\text{Line Width}\cdot\text{rel}\cdot(\text{major}?\text{Major Line Width}:1)\), where rel is V Line Rel Width for vertical lines and H Line Rel Width for horizontal lines. With half-width \(hw\) and distance \(d\) in pixels, the exact 1D box-filtered coverage of the line strip is

\(\text{cov}(d,hw) = \mathrm{clamp}(\min(d+0.5, hw) - \max(d-0.5, -hw),\; 0,\; 1)\).

Coverage is evaluated for the two nearest lines in each direction (floor and floor+1 of the shifted cell coordinate, each with its own major/normal thickness), maxed, and the vertical and horizontal results are maxed. Major lines: line index \(k\) is major when Major Line Spacing \(S>0\) and \(k \bmod S = 0\) (the centered line 0 and multiples of S on both sides); \(S=0\) disables major lines. Line thickness is constant in output pixels (not scaled by perspective). Grid coverage is multiplied by Grid Opacity to give the grid layer alpha \(g_a = \mathrm{clamp}(\text{cov}\cdot\text{Grid Opacity}, 0, 1)\).

### 4. Color, background and Combine

The straight grid color is \(G = \text{Color} \cdot \text{Brightness}\) and its premultiplied color is \(G_p = G\,g_a\). The raw source is premultiplied \((R,G,B,A)\). Depending on Opacity:

- **Normal** (default): source is treated as straight alpha, \(C_{bg} = \mathrm{clamp}(\text{rgb}/A,0,1)\), background alpha \(a_b = A\), background straight color scaled by Bg Brightness \(B = C_{bg}\cdot\text{Bg Brightness}\), premultiplied background \(B_p = B\,A\). The output is premultiplied, i.e. correct compositing for NinoCut's premultiplied RGBA8 inputs.
- **All Opaque**: source alpha is ignored: \(a_b=1\), \(B=\mathrm{clamp}(\text{rgb},0,1)\cdot\text{Bg Brightness}\), \(B_p=B\), and the final alpha is forced to 1.
- **As Premult**: stored RGB is assumed already premultiplied: \(a_b=A\), \(B=\mathrm{clamp}(\text{rgb},0,1)\cdot\text{Bg Brightness}\), \(B_p=B\). For correctly premultiplied NinoCut inputs this agrees with Normal; it differs only when stored RGB exceeds alpha.

Combine modes:

- **Over**: \(\text{rgb} = G_p + B_p(1-g_a)\), \(\alpha = g_a + a_b(1-g_a)\).
- **Exclusion** (documented as a difference operator): straight difference \(E = \mathrm{mix}(B, |B-G|, g_a)\), multiplied by the composite alpha: \(\text{rgb} = E\cdot(g_a + a_b(1-g_a))\), \(\alpha = g_a + a_b(1-g_a)\). Where no line is present the background passes through unchanged; with a full-coverage line the result is \(|B-G|\).
- **Grid Only**: ignores the background: \(\text{rgb}=G_p\), \(\alpha=g_a\) (grid over black/transparent).

With All Opaque the final alpha is always 1 (Grid Only becomes the grid over opaque black). Bg Brightness 0 leaves only the grid over black for Over and Grid Only.

### 5. Mask (optional input)

The optional `mask` input is sampled with bilinear filtering and converted to a monochrome matte with Mask Use: **Luma** uses the Rec.709 luminance \(0.2126R+0.7152G+0.0722B\) of the stored RGB, **Alpha** uses A. It is blurred by a capped separable 5-tap Gaussian in passes `mask_h` and `mask_v` with taps at \(-2\sigma,-\sigma,0,\sigma,2\sigma\), weights 0.0544886845 / 0.2442013420 / 0.4026199469 / 0.2442013420 / 0.0544886845 and \(\sigma=\text{Blur Mask}\cdot\min(W,H)\cdot 0.5\) pixels (if \(\sigma\le0.0001\) only the centre sample is used). Invert Mask flips the matte to \(1-m\). Finally all four channels are blended \(\mathrm{mix}(\text{original source}, \text{combined result}, m)\): white mask areas show the effect result, black areas the original source clip.

Because NinoCut has no input-presence query and an unsupplied optional input reads as 0, mask blending is gated by the clean-room switch `use_mask` (default off). When `use_mask` is off the mask input is ignored and the effect applies everywhere, matching the documented "Mask defaults to None"; when it is on, pass `--effect-input mask=<png>`.

## Caps and approximations

- **Clean-room choices** (vendor docs publish no internal formulas): the pinhole camera model, rotation matrix order \(R_y(\text{Roll})R_x(-\text{Latitude})R_y(\text{Swing})\) (chosen so Swing and Roll coincide at Latitude 0 as documented, with positive Latitude moving the top edge away), finite grid bounds, centered major-line indexing, frame-fraction Shift units, output-pixel Line Width, and the mask blur sigma convention. Parameter names, defaults and ranges follow the Sapphire documentation.
- **Caps:** Boxes X/Y are rounded and clamped 1..512; Grid Size capped at 20; Grid Size X/Y capped at 10; Line Width capped at 64 px; H/V Line Rel Width capped at 10; Major Line Spacing rounded and capped at 512; Major Line Width clamped 1..16; Brightness and Bg Brightness capped at 10; Blur Mask capped at 5; Tele Lens Width clamped 0.2..3; Latitude clamped -89..89; Z Dist at least 0.01; Swing/Roll sliders cover -3600..3600 degrees (trigonometry wraps beyond).
- **Not implemented:** Mocha mask/tracking controls, motion blur, preset browser buttons, Resize/Shift Mocha, pixel-aspect override, OCIO color management, and RGBA32F output. NinoCut's optional mask input stands in for the Mask input. The GPU/CPU/OCDS differences and vendor presets are not reproduced; the presets below are original clean-room presets.
- **Alpha / output:** RGBA8 premultiplied, clamped 0..1, same dimensions. Alpha follows the Combine and Opacity rules above; with a mask the original source alpha is interpolated.
- **Performance:** closed-form grid math with no per-pixel loops; 3 passes total (mask_h, mask_v, shader). Maximum 21 bilinear scalar taps per pixel for the Luma mask blur (11 in Alpha mode), well inside the 200M fuel budget; the pixel loop of the grid is branch-light and uses only scalar math.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| boxes_x | int | 24 | 1..512 | Horizontal number of grid cells (X component of Sapphire Boxes X & Y; documented default 24). Rounded and clamped to 1..512. |
| boxes_y | int | 16 | 1..512 | Vertical number of grid cells (Y component of Sapphire Boxes X & Y; documented default 16). Rounded and clamped to 1..512. |
| grid_size | float | 1 | 0..20 (x) | Scales the overall size of the grid object (documented default 1, range 0 or greater; capped at 20; 0 hides the grid). |
| grid_size_x | float | 1 | 0..10 (x) | Relative horizontal size of the grid object (documented default 1, range 0 or greater; capped at 10; 0 hides the grid). |
| grid_size_y | float | 0.75 | 0..10 (x) | Relative vertical size of the grid object (documented default 0.75, range 0 or greater; capped at 10; 0 hides the grid). |
| shift | vec2 | [0,0] | normalized vec2 (0..1 = layer) | Translates the grid in its plane before projection. Units are frame fractions: shift.x = 1 moves the grid right by one frame width, shift.y = 1 moves it down by one frame height. |
| line_width | float | 1.16 | 0..64 (px) | Base thickness of all grid lines in output pixels (documented default 1.16, range 0 or greater; 0 hides every line). |
| h_line_rel_width | float | 1 | 0..10 (x) | Relative thickness multiplier of horizontal lines (documented default 1). |
| v_line_rel_width | float | 1 | 0..10 (x) | Relative thickness multiplier of vertical lines (documented default 1). |
| major_line_spacing | int | 4 | 0..512 | Every Nth line (centered line index 0 and multiples +-N) is thicker; 0 disables major lines and all lines get equal width (documented default 4). |
| major_line_width | float | 2.5 | 1..16 (x) | Relative thickness multiplier for major lines (documented default 2.5, range 1 or greater; capped at 16). |
| brightness | float | 1 | 0..10 (x) | Scales the brightness of the grid color (documented default 1, range 0 or greater; capped at 10). |
| color | color | "#ffffff" | color | Color of the grid lines (documented default rgb [1 1 1]). |
| grid_opacity | float | 1 | 0..1 | Opacity of the grid layer; lower values let more background show through (documented default 1, range 0..1). |
| bg_brightness | float | 1 | 0..10 (x) | Scales background brightness before combining; 0 leaves only the grid over black (documented default 1, range 0 or greater; capped at 10). |
| combine | enum | "Over" | Over, Exclusion, Grid Only | Over composites the grid over the background; Exclusion combines grid and background with a difference operator; Grid Only draws the grid over black and ignores the background. |
| latitude | float | 0 | -89..89 (deg) | Tilts the grid up or down in degrees (documented default 0, range -89..89). Positive values tilt the top edge away from the camera. |
| swing | float | 0 | -3600..3600 (deg) | Rotates the grid about its vertical axis in its initial frame, in degrees (documented default 0, range any). With Latitude 0, Swing and Roll have the same effect. |
| roll | float | 0 | -3600..3600 (deg) | Tilts the grid side to side in degrees (documented default 0, range any). With Latitude 0, Swing and Roll have the same effect. |
| z_dist | float | 1 | 0.01..100 | Camera distance from the grid: greater than 1 moves it farther and makes it smaller, less than 1 moves it closer and enlarges it (documented default 1, range 0.01 or greater). |
| tele_lens_width | float | 1 | 0.2..3 (x) | Lens telescoping: higher zooms in with less perspective, lower gives a wider viewing angle with stronger perspective (documented default 1, range 0.2..3). |
| opacity | enum | "Normal" | Normal, All Opaque, As Premult | How source opacity is treated: Normal unpremultiplies, composites and re-premultiplies; All Opaque ignores source alpha and outputs alpha 1; As Premult treats source RGB as already premultiplied. |
| mask_use | enum | "Luma" | Luma, Alpha | How the optional mask input becomes a monochrome matte: Luma uses Rec.709 luminance of RGB, Alpha uses only the alpha channel (documented default Luma). |
| blur_mask | float | 0.05 | 0..5 | Softens the mask input before use; Gaussian sigma = blur_mask * min(width,height) * 0.5 pixels (5-tap separable approximation). Ignored unless use_mask is enabled (documented default 0.05). |
| invert_mask | bool | false | bool | Inverts the mask so the effect applies where the mask is black instead of white (documented default off). |
| use_mask | bool | false | bool | Clean-room switch enabling the optional mask input (white = effect result, black = source). Off by default because an unsupplied optional input reads as 0 in NinoCut. |

## Presets

| Preset | Description |
| --- | --- |
| classic_perspective | Tilted white perspective grid with thick major lines, like the reference product thumbnail. |
| blueprint_fine | Flat cyan blueprint grid with 12x12 square cells and no major lines, over a dimmed background. |
| neon_floor | Retro perspective floor grid in bright magenta with heavy every-5th major lines over a darkened background. |
| golden_exclusion | Gold grid rotated on all three axes and difference-combined (Exclusion) with the source. |
| grid_only_roll | Grid Only output over black: white grid tilted by Latitude and Roll with thick lines. |
| tele_shift | Narrow-angle tele lens view with shifted, swung and rolled mint grid. |
| fine_premult | Dense 16x12 green hairline grid without major lines, As Premult opacity over a dimmed source. |
| masked_portal | Warm perspective grid revealed only inside the optional Luma mask input (requires --effect-input mask=<png>). |

The `masked_portal` preset enables `use_mask` and expects `--effect-input mask=<png>`; the other presets ignore the mask input. The default (no parameters) renders the documented values: Boxes 24x16, Grid Size 1/1/0.75, Line Width 1.16, Major Line Spacing 4, Major Line Width 2.5, white color, no rotation, Z Dist 1, Combine Over, Opacity Normal.

## Research sources

- https://borisfx.com/documentation/sapphire/ae/grid/
- https://borisfx.com/documentation/sapphire/ae/general-info/
- https://borisfx.com/documentation/sapphire/ae/summary-index/
- https://borisfx.com/products/sapphire/
