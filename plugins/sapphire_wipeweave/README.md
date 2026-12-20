# WipeWeave

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_wipeweave` (clean-room remake of Boris FX Sapphire 2027 **WipeWeave**, `S_WipeWeave`, category Wipe Transitions). Output is `rgba8`, same dimensions. Source is the foreground/first clip; required input **`to`** is the background/second clip (`--effect-input to=shot2.png`).

Animate `progress` from 0 to 1 to wipe from the source to `to` through a texture of perpendicular woven strands.

## Wipe math and woven strand pattern

- **Progress**: `progress` runs **0..1** (Sapphire's documented *Wipe Percent* range). **Wipe Off to Bg** (default) wipes source -> `to`; **Wipe On from Bg** reverses it (`pe = 1 - progress`). **Auto Trans** uses `frame/(duration_frames-1)` instead of manual Progress. Exact early-outs: effective ratio `pe <= 0.000001` returns the raw source; `pe >= 0.999999` returns raw `to`.
- **Woven field**: with frame-width-normalized coordinates, each octave `k` (0-based, up to `octaves` 1..10) samples two anisotropic value noises:
  - horizontal strands (long in x, thin in y): `H_k = noise2((x/w)*freq/rel_length*2^k + shift.x + time*h_speed_x*2^k + 7.1k, (y/w)*freq*2^k + shift.y + 3.7k, seed*97.31+3.7 + 13.7k)`
  - vertical strands (thin in x, long in y): `V_k = noise2((x/w)*freq*2^k + shift.x + 5.3k, (y/w)*freq/rel_length*2^k + shift.y + time*v_speed_y*2^k + 9.1k, seed*97.31+44.0 + 11.3k)`
  - octave value `max(H_k, V_k)`, amplitude `0.5^k`; the normalised sum gives `v0` in [0,1]. **H Speed X** scrolls horizontal strands along their length, **V Speed Y** scrolls vertical strands along theirs.
- **Strands mode**: **Grow** (default) uses field `v = v0` (low-field pockets appear first and expand outwards). **Shrink** uses `v = 1 - v0` (high-field strand cores are wiped first and recede/shrink inwards).
- **Timing gradient** (only when Grad Add != 0): `g = Grad Add * (t - 0.5)`, `t` = 0..1 projection of (x,y) along `grad_angle` normalized over the frame corners. **Threshold** `th = mix(-|Grad Add|/2, 1 + |Grad Add|/2, pe)`; `q = v + g`; signed edge distance in frame-width units `s = (q - th) / max(frequency*1.5, 0.05)`: negative `s` is wiped (shows `to`), positive `s` is source side. `m_to = 1 - smoothstep(-h, h, s)` with `h = 0.5*Edge Softness`; at Edge Softness 0 it is the hard test `s <= 0`.
- **Border / Glow**: border band `|s - Border Shift| <= Border Width/2` (optionally softened by Border Softness), overlay opacity = band × Border Opacity. Border Glow adds `exp(-3*(d/width_c)^2)` falloff outside the border half-width with per-channel widths `Glow Width × Width Red/Green/Blue`, multiplied by `Glow Color` and an optional noise modulation `clamp(1 + Noise Amp*(noise3(...)-0.5), 0, 2)`. Border and glow render only while 0 < pe < 1.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| progress | float | 0 | 0..1 | Wipe ratio 0..1 (source -> to). Ignored with Auto Trans. |
| transition_dir | enum | Wipe Off to Bg | Wipe Off to Bg, Wipe On from Bg | Transition direction. |
| auto_trans | bool | false | bool | Use frame/(duration_frames-1) as progress. |
| strands | enum | Grow | Shrink, Grow | Strands grow outwards or shrink inwards. |
| edge_softness | float | 0 | 0..1 | Soft edge width around strand boundaries (frame-width fraction). |
| frequency | float | 20 | 0.01..64 | Weave pattern frequency (strands per frame width). |
| rel_length | float | 10 | 0.1..50 | Relative strand length (longer/thinner at higher values). |
| octaves | int | 2 | 1..10 | Number of summed noise octaves. |
| seed | float | 0.123 | 0..1000 | Seed for the weave noise. |
| shift | vec2 | [0, 0] | any | Translation of the weave pattern (pattern cells). |
| h_speed_x | float | 0 | -20..20 | Horizontal crawl speed of horizontal strands along x. |
| v_speed_y | float | 0 | -20..20 | Vertical crawl speed of vertical strands along y. |
| grad_add | float | 0 | -10..10 | Signed timing gradient strength across the frame. |
| grad_angle | float | 0 | -360..360 deg | Direction of the timing gradient (0 = left-to-right, 90 = top-to-bottom). |
| border_width | float | 0 | 0..1 | Colored border band width (frame-width fraction; 0 disables). |
| border_color | color | #bf0000 | color | Border color. |
| border_opacity | float | 1 | 0..1 | Border overlay opacity. |
| border_softness | float | 0 | 0..1 | Softness of the border edges. |
| border_shift | float | 0 | -1..1 | Shifts the border ahead/behind the edge (positive = ahead of front). |
| border_glow | float | 0 | 0..4 | Glow brightness along the border. |
| glow_width | float | 0.1 | 0..1 | Glow falloff width (frame-width fraction). |
| width_red / width_green / width_blue | float | 1 / 1.2 / 1.4 | 0..4 | Per-channel glow width scales. |
| glow_color | color | #ffffff | color | Glow color. |
| noise_amp | float | 1 | 0..4 | Noise modulation amount on the glow (0 skips noise sampling). |
| noise_freq | float | 16 | 0.1..20 | Spatial frequency of glow noise. |
| noise_speed | float | 2 | -20..20 | Time evolution speed of glow noise. |
| opacity | enum | Normal | All Opaque, Normal, As Premult | Alpha/opacity model. |
| show_wipe / show_glow_width | bool | true / false | bool | UI widget toggles, parity only. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Second/background clip revealed by the weave wipe (`--effect-input to=<image>`). |

## Presets

| Preset | Description |
| --- | --- |
| start | 0%: source only. |
| quarter | 25% classic Grow weave, soft edges. |
| half | 50% classic Grow weave (frequency 20, rel length 10, 2 octaves). |
| three_quarter | 75% soft edges. |
| grow_soft | 50% fine 3-octave weave with shorter strands. |
| shrink_weave | 50% Shrink direction (strand cores receding). |
| crawl_horizontal | 25% with horizontal strands crawling along x. |
| crawl_vertical | 25% with vertical strands crawling along y. |
| grad_sweep | 50% with a diagonal timing gradient. |
| border_glow | 50% with soft red border and white noisy glow. |
| reverse_glow | Wipe On from Bg at 30% progress (effective 70%) with glowing border. |
| full | 100%: to only. |

## Clean-room approximations and fuel

- Sapphire's exact weave texture is undocumented; this build models "perpendicular woven strands" as the per-octave maximum of horizontal and vertical anisotropic value-noise families (2 noise2 samples per octave, up to `octaves` <= 10), with ridge-like strand blobs rather than a literal over/under cloth weave. Rel Length divides the frequency along the strand direction; H Speed X / V Speed Y add time-proportional offsets inside each octave.
- Border, Glow, glow noise, gradient and opacity compositing follow the shared clean-room wipe pipeline (same conventions as WipeBlobs/WipeStripes). Border width/softness/glow width are in frame-width fractions.
- Fuel: single pass, no image blur taps. During 0 < pe < 1: `octaves` × 2 noise2 samples for the field, plus 1 noise3 sample only when Border Glow > 0 and Noise Amp > 0. Border/glow/glow-noise are skipped entirely at exact 0/1 progress (early-outs) and when Border Width / Border Glow are 0. Grad is closed-form with no noise.
- Show Wipe / Show Glow Width toggles are stored for parity only.
