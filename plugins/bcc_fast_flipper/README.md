# BCC Fast Flipper

NinoCut MainFX effect `com.themikudev.mainfx.bcc_fast_flipper` - clean-room v3 implementation of **BCC Fast Flipper** (Boris FX Continuum 2027, category *BCC Perspective*; `https://borisfx.com/documentation/continuum/bcc-fast-flipper/`). No vendor code was used.

Flips or mirrors an image. Pixel-for-pixel nearest-neighbour resampling loses no quality because every tap lands on an integer source pixel.

## Documented controls mapped
| Documented control | Parameter | Notes |
| --- | --- | --- |
| Flip | `flip` | Horizontally, Vertically, Both, Mirror Left to Right, Mirror Right to Left, Mirror Top to Bottom, Mirror Bottom to Top. |
| Mirror Blend | `mirror_blend` | 0..100% of the half-dimension; softens the seam on the mirrored side by blending the direct source into the reflection near the mirror line (0 = hard mirror). |
| Mirror Offset % | `mirror_offset` | -100..100% of the half-dimension; moves the mirror line in the mirror direction (positive: L->R right, R->L left, T->B down, B->T up; negative moves against it). |
| Mix with Original | `mix_with_original` | 0 = flipped/mirrored, 100 = original. |
| — (suite stand-in for Pixel Chooser) | `use_matte` + optional `matte` input | White matte = full effect, black = original. |

Boris FX documents the control names and modes but not numeric defaults, ranges or internal formulas. Defaults, ranges, presets and formulas below are clean-room choices.

## Parameters
| Name | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- |
| flip | enum | "Horizontally" | Horizontally, Vertically, Both, Mirror Left to Right, Mirror Right to Left, Mirror Top to Bottom, Mirror Bottom to Top | Effect Controls |
| mirror_blend | float | 0 | 0..100 percent | Mirror |
| mirror_offset | float | 0 | -100..100 percent | Mirror |
| mix_with_original | float | 0 | 0..100 percent | Effect Controls |
| use_matte | bool | false | true / false | Matte |

Optional input: `matte` (role matte, not required), sampled nearest at (x, y); mask = Rec.709 luma of straight matte RGB multiplied by matte alpha.

## Clean-room formulas
All coordinates are integer pixel indices, `W = width`, `H = height`.

1. **Full-frame flips**
   - Horizontally: `sx = W-1-x, sy = y`.
   - Vertically: `sx = x, sy = H-1-y`.
   - Both: `sx = W-1-x, sy = H-1-y`.
2. **Mirror modes.** Let `D` be `W-1` (left/right mirrors) or `H-1` (top/bottom mirrors), `p` the pixel coordinate along that axis (x or y), `o = mirror_offset/100`, and `b = mirror_blend/100`.
   - Mirror line: `c = clamp(D/2 + s*o*D/2, 0, D)`, where `s = +1` for Left to Right and Top to Bottom, `s = -1` for Right to Left and Bottom to Top.
   - Mirrored side: `p > c` for Left to Right / Top to Bottom; `p < c` for Right to Left / Bottom to Top. The kept side samples itself.
   - Blend zone in pixels: `z = b*D/2`. On the mirrored side, `t = z > 0 ? smoothstep(0, z, |p-c|) : 1`, and the sampled coordinate is `mix(p, 2c-p, t)`. At `t=1` this is a pure reflection; near the seam `t<1` mixes in the direct (unmirrored) source, which softens the visible edge without moving the mirror line.
   - The coordinate is rounded and clamped to `[0, D]`; the other axis is unchanged.
3. **Sampling.** One nearest-neighbour tap at `(round(sx), round(sy))` via `input_*(..., filter=0, wrap=0)`; premultiplied RGBA is moved as a unit.
4. **Mix / matte.** `out = mix(sample, source, mix_with_original/100)`; if use_matte is on, `out = mix(source, out, matte_luma * matte_alpha)`.
5. **Early-out.** When `mix_with_original >= 99.999%` and no matte is active, the shader returns the source untouched without sampling.

## Alpha, limits, performance and fuel
- Input/output are premultiplied RGBA8; alpha is moved with the sampled pixel, never modified (except through Mix/matte blending toward the source alpha).
- Single `shader` pass, no loops, exactly one nearest tap per non-early-out pixel (4 channel reads). Deterministic fuel use is far below the host budget (base 200M + 1024 per source pixel, capped at 2B; 960x540 gets ~731M); no buffers, passes, state or extra samplers. At 100% mix the sampling branch is skipped entirely.
- Mirror Blend is a clean-room seam-softening model (direct-to-reflection blend on the mirrored side); the vendor's exact kernel is undocumented. Offsets are clamped so the mirror line stays inside the frame, so extreme offsets simply shrink the mirrored region to nothing.
- Presets: `flip_horizontal`, `flip_vertical`, `flip_both`, `mirror_lr`, `mirror_lr_soft`, `mirror_rl_offset`, `mirror_tb_soft`, `mirror_bt_offset`, `half_mix`.
