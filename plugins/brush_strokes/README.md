# Brush Strokes

NinoCut MainFX effect com.themikudev.mainfx.brush_strokes (After Effects 27.0.1 Stylize, clean-room 1:1 remake).

Brush Strokes repaints the image with rough, painted strokes laid down along **Stroke Angle** (default -45 degrees). Strokes are scattered by a small random amount around the chosen direction; setting **Stroke Length** to 0 while raising **Stroke Density** yields a pointillist dot style. The effect operates on premultiplied RGBA, so it alters alpha as well as color and strokes over masked areas pull color/alpha across mask edges.

## Behavior and clean-room formulas

1. **Stroke lattice.** Pixel coordinates are rotated around the layer center by Stroke Angle into (u, v). The lattice spacing is spacing = max(Brush Size * mix(1.15, 0.28, Stroke Density / 100), 0.5) pixels, so higher density produces more, overlapping strokes.
2. **Stroke gather.** Each output pixel inspects the 3x3 lattice cells around it. Every cell deterministically hashes four values (hash3) that jitter its center by up to 0.4 * spacing * Randomness, rotate its direction by up to +/-0.8 * Randomness radians, choose a stroke length Stroke Length * mix(1.0, 0.35 + 0.65*h4, Randomness), and scale the brush radius by 1 +/- 0.25 * Randomness. Each stroke is an ellipse with semi-minor axis = brush radius and semi-major axis = radius + length/2.
3. **Coverage.** The nearest stroke in normalized elliptical distance d wins; coverage = 1 - smoothstep(0.72, 1.0, d) for d < 1 (fully covered inside 72% of the brush radius, soft falloff to 0 at 100%). Pixels outside every candidate stroke have coverage 0.
4. **Color sampling.** The winning stroke samples the source with one bilinear tap at its **anchor**: the stroke center shifted forward along its (jittered) direction by half the stroke length. With Stroke Length 0 the anchor is the center (pointillist dabs); with longer strokes the image is effectively shifted along Stroke Angle, and sampling clamps at layer borders (preventing clipping requires padding/Grow Bounds upstream).
5. **Paint Surface.**
   - **Paint On Original Image**: strokes are composited over the unmodified layer using premultiplied over: out = stroke * cov + original * (1 - stroke_a * cov); where no stroke covers the pixel the original shows through.
   - **Paint On Transparent**: strokes alone on transparency, out = stroke * cov; between strokes alpha is 0.
   - **Paint On White / Paint On Black**: strokes composited over an opaque white or black background (out = stroke * cov + bg * (1 - stroke_a * cov), alpha 1).
6. **Blend With Original**: final premultiplied RGBA is mix(effect, original, Blend With Original / 100); 0% shows the full effect, 100% returns the original unchanged.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| stroke_angle | float | -45 | -180..180 (degrees) | Direction in which strokes are laid down; the image is effectively shifted along this direction. |
| brush_size | float | 8 | 1..100 (pixels) | Diameter of the round brush head in pixels. |
| stroke_length | float | 12 | 0..100 (pixels) | Maximum stroke length in pixels; 0 produces round dabs and, at high density, a pointillist look. |
| stroke_density | float | 50 | 0..100 (percent) | Higher density shrinks the stroke lattice spacing so strokes overlap more. |
| stroke_randomness | float | 20 | 0..100 (percent) | Nonuniformity of stroke placement, direction, length and radius. |
| paint_surface | enum | "Paint On Original Image" | Paint On Original Image, Paint On Transparent, Paint On White, Paint On Black | Where brush strokes are applied: over the original, alone on transparency, or over white/black. |
| blend_with_original | float | 0 | 0..100 (percent) | Blends the finished effect back toward the original image (100% = original, 0% = full effect). |

## Presets
| Preset | Description |
| --- | --- |
| oil_paint | Broad diagonal strokes densely covering the image. |
| pointillism | Zero stroke length with high density for a pointillist dot mosaic. |
| dry_brush | Sparse long strokes leaving original gaps between them. |
| transparent_strokes | Only strokes on transparency, transparent between them. |
| white_canvas | Strokes painted over an opaque white canvas. |
| black_canvas | Chunky strokes painted over an opaque black canvas. |
| half_blend | Pointillist strokes mixed 50% with the original image. |

## Alpha, color and limits
- Works in premultiplied RGBA8; alpha follows the sampled shift and brush coverage, so masked regions are painted across their edges and Paint On Transparent leaves gaps transparent.
- Clean-room approximation: official Adobe documentation does not publish the internal stroke algorithm, numeric defaults, or ranges. The defaults, ranges, lattice/ellipse model and formulas above are deterministic clean-room choices; stroke colors are piecewise-constant per stroke, which matches the painterly/dab look of the effect.
- Fuel budget: one bilinear source tap per pixel plus a fixed 9-cell hash loop (no unbounded loops); safe under the 200M fuel cap at 64x64 and beyond.
- Inputs: only the implicit source; no extra image/map/matte inputs.
