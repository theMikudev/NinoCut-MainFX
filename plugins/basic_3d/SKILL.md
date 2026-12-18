---
name: mainfx-basic-3d
description: mainfx-basic-3d usage notes for the NinoCut MainFX suite.
---

# Basic 3D

Use `com.themikudev.mainfx.basic_3d` for legacy After Effects Basic 3D style layer rotation in 3D space. `swivel` rotates around the vertical axis (positive brings the right side toward the viewer; past 90 deg shows the mirrored back side), `tilt` rotates around the horizontal axis (positive tilts the top edge backward), and `distance_to_image` 10..1000 sets camera distance as percent of the layer diagonal (100 = one diagonal; larger flattens perspective). Output is same-size, one bilinear source sample per pixel, transparent where the homography is singular or outside the source. `specular_highlight` 0..100% adds a point-light glint above/left/behind the layer (revealed by backward tilt, exponent 12, gain 1.5); no diffuse lighting or shadows. `preview_wireframe` is an AE compatibility no-op because NinoCut always renders Best quality. Presets: ${presets.map(p => p.name).join(', ')}.
