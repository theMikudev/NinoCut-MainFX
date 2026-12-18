# Shatter

NinoCut MainFX effect com.themikudev.mainfx.shatter (After Effects 27.0.1 Simulation, clean-room 1:1 remake).

Shatter explodes a layer into 3D extruded pieces shaped by preset tiling patterns or a custom shatter map, pushes or pulls pieces with up to two spherical forces, controls which pieces shatter via a Shatter Threshold and optional gradient layer, tumbles them with viscosity/mass variance/gravity, textures front/side/back faces, lights them, and renders through a default, Camera Position or Corner Pins camera. Wireframe views (with optional blue force spheres) are included for setup. Whole scene, unshattered Layer remainder or Pieces only can be rendered.

## Behavior and clean-room formulas

1. **Piece lattice (Shape).** The layer is split into a lattice of oriented 3D boxes of base cell size s = max(width, height) / Repetitions, rotated by Direction and shifted by Origin (normalized). Patterns: Blocks (square grid), Bricks (running-bond 2:1 bricks), Diamonds (grid rotated an extra 45 degrees), Shards (grid with deterministic center jitter +/-0.09 cells and half-size variation 0.72..1.0 for irregular cracked tiles), Custom Map (axis-aligned grid of square cells). Extrusion Depth gives each box thickness along z (half-thickness = depth/2).
2. **Custom Map.** custom_map is sampled at each piece center (bilinear, clamp): alpha <= 0.5 means no piece. RGB is thresholded at 50% into eight color classes (black, red, green, blue, yellow, magenta, cyan, white). Front/back hits are clipped to texels with alpha > 0.5 and the same class, so visible piece footprints follow the map region shapes at grid resolution. With White Tiles Fixed, pure-white (class 111) pieces never explode. Clean-room approximation of connected-component splitting.
3. **Force spheres.** Force 1 and Force 2 each define a sphere at (position, depth) with Radius; only its circular slice on the layer plane has radius sqrt(max(Radius^2 - Depth^2, 0)). Radius 0 (or |Depth| >= Radius) disables the force. A piece touches a force when its center distance to the force is <= slice radius + piece radius (hypot of half extents, approximating the documented vertex-touch rule). Positive Strength pushes pieces away from the center, negative pulls them toward it; signed Depth gives a forward/backward z launch velocity (Depth / Radius) * Strength.
4. **Shatter Threshold and gradient.** A contacted piece shatters only when Shatter Threshold > 0 and (1 - g) <= Threshold (1% = near-white, 50% = white through 50% gray, 100% = every piece inside the sphere). g is the Rec.709 luminance (0.2126 R + 0.7152 G + 0.0722 B) of gradient_layer (premultiplied pixels) at the piece center (white shatters first, black last); with Invert Gradient g becomes 1 - g. Without a gradient_layer input the sample is black (g = 0): use Threshold 100% (or Invert Gradient) to shatter all contacted pieces.
5. **Launch, drag and gravity.** Pieces launch at t = 0 with velocity Strength * (s / 100) * (1 + (h3 - 0.5) * 0.8 * Randomness) * massInv, where s = max(width, height) / Repetitions is the base cell size in pixels (Strength is px/s at a 100-px cell reference, so motion scales with piece size and stays visible at small layer sizes). Direction is from the force center perturbed by up to +/- Randomness in x and y (0 = directly away). massInv = 1 / sqrt(mix(1, clamp(pieceArea / s^2, 0.25, 4), Mass Variance)) so larger pieces fly and spin less. Viscosity k gives closed-form damped travel displacement = v * (1 - exp(-k*age))/k (linear when k = 0). Gravity adds 0.5 * g * (s / 100) * age^2 along Gravity Direction and Inclination (inclination 90 = forward toward the camera). Clean-room timing convention: age = time + 0.12 s, so frame 0 already shows the initial shatter.
6. **Tumble.** Rotation Speed gives angular speed = Rotation Speed * 4 rad/s * massInv on the axes selected by Tumble Axis (Free, None, X, Y, Z, XY, XZ, YZ), damped by the same closed-form factor. Z-only rotation is disabled unless Force 2 is active, per the documented Z-axis/Force 2 note. The rotation is a Rodrigues rotation (cos/sin of the damped angle) around the hash-chosen axis (fixed axis for X/Y/Z/XY/XZ/YZ), converted to a 3x3 matrix.
7. **Rendering.** Each pixel ray (camera through pixel, or inverse Corner Pins homography first) is tested against a back-mapped 2x2 candidate neighborhood of pieces (4 candidates around the estimated source cell) with a ray/box slab intersection; the nearest eligible hit wins. Render = Whole scene (unshattered remainder + pieces), Layer (unshattered remainder only, holes where pieces shattered), Pieces (shattered pieces only). 3D extrusion, side faces, overlap and z-depth come directly from the box intersection.
8. **Textures and alpha (Front/Side/Back Mode).** Color uses the face Color (opaque). Layer samples front_layer / side_layer / back_layer (bilinear, clamp) and takes straight RGB/alpha; unconnected or fully transparent samples fall back to the shatter layer (source). Tinted Layer multiplies the layer RGB by Color. The three + Opacity modes multiply alpha by Opacity (1 fills, 0 transparent). Back faces map the layer backward (mirrored 180 degrees around the piece center), sides sample the piece footprint edge strip. Output is premultiplied RGBA8; untouched background is transparent.
9. **Lighting.** Ambient Light is uncolored and lights every face; Diffuse Reflection * N.L and Specular Reflection * (N.H)^Highlight Sharpness are multiplied by Light Intensity and Light Color (Blinn-Phong). Light Type: Distant Source uses a constant direction from the layer origin to Light Position/Depth; Point Source normalizes Light Position/Depth minus the world hit point; First Comp Light approximates the distant light from Light Position. Negative Light Depth places the light behind the layer.
10. **Camera.** Default uses camera at (0, 0, 1000) with zoom 1. Camera Position uses X/Y/Z Position, Z Position (distance; smaller = closer), X/Y/Z Rotation combined in Transform Order (XYZ..ZYX angle permutation through fixed X-then-Y-then-Z basis rotations) and Focal Length (zoom = 100 / focal_length, smaller zooms in). Corner Pins builds a 3x3 homography mapping the layer rectangle to the four normalized corner pins and inverts it per pixel; Auto Focal Length uses it as-is, otherwise the perspective terms are scaled by 100 / Focal Length (Corner Pins). Clean-room approximations of AE camera internals.
11. **Wireframe views.** Wireframe Front View draws flat pattern cell outlines (white on dark navy, opaque) without camera/perspective; Wireframe uses the perspective ray tracer and draws piece box edges only; the + Forces variants additionally draw blue force sphere slices (front view: slice circles; perspective: projected sphere disk + ring).

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| view | enum | "Rendered" | Rendered, Wireframe Front View, Wireframe, Wireframe Front View + Forces, Wireframe + Forces | Scene display: textured render, flat front wireframe, perspective wireframe, optionally with blue force spheres. |
| render | enum | "Whole scene" | Whole scene, Layer, Pieces | What to render: whole scene, the unshattered layer remainder, or the shattered pieces only. |
| pattern | enum | "Blocks" | Blocks, Bricks, Diamonds, Shards, Custom Map | Preset seamless shatter map or Custom Map (custom_map input). |
| repetitions | float | 4 | 1..20 (tiles across layer) | Scales the preset shatter map: higher values break the layer into more, smaller pieces. |
| direction | float | 0 | -180..180 (degrees) | Rotates the preset shatter pattern relative to the layer. |
| origin | vec2 | [0.5,0.5] | normalized vec2 (0..1 = layer) | Normalized position of the preset shatter map on the layer. |
| extrusion_depth | float | 8 | 0..400 (pixels) | Thickness added to exploded pieces; visible as 3D side faces when pieces rotate or the camera moves. |
| white_tiles_fixed | bool | false | bool | Custom Map only: pure white map areas stay intact and never explode. |
| force1_position | vec2 | [0.5,0.5] | normalized vec2 (0..1 = layer) | Normalized blast center of Force 1 in layer space. |
| force1_depth | float | 0 | -4000..4000 (pixels) | Force 1 center in z; the sphere slice radius on the layer is sqrt(radius^2 - depth^2). Positive blows pieces forward. |
| force1_radius | float | 100 | 0..4000 (pixels) | Blast sphere radius of Force 1; 0 disables the force. |
| force1_strength | float | 250 | -4000..4000 (px/s) | Speed pieces are pushed away from (positive) or pulled toward (negative) the Force 1 center. |
| force2_position | vec2 | [0.25,0.25] | normalized vec2 (0..1 = layer) | Normalized blast center of Force 2. |
| force2_depth | float | 0 | -4000..4000 (pixels) | Force 2 center in z. |
| force2_radius | float | 0 | 0..4000 (pixels) | Blast sphere radius of Force 2; 0 disables the force. |
| force2_strength | float | 250 | -4000..4000 (px/s) | Push (positive) or pull (negative) speed of Force 2. |
| shatter_threshold | float | 100 | 0..100 (percent) | Pieces inside a force sphere shatter when gradient luminance g satisfies (1 - g) <= threshold; 0% never shatters, 100% shatters all inside pieces. |
| invert_gradient | bool | false | bool | Inverts the gradient_layer luminance so black areas shatter first. |
| rotation_speed | float | 1.5 | 0..20 (x) | Angular speed of tumbling pieces around the axes selected by Tumble Axis. |
| tumble_axis | enum | "Free" | Free, None, X, Y, Z, XY, XZ, YZ | Rotation axes; Z-only rotation activates once Force 2 can hit the layer (as documented). |
| randomness | float | 20 | 0..100 (percent) | Variation of initial velocity direction/speed and spin; 0 flies directly away from the force center. |
| viscosity | float | 0.5 | 0..20 (1/s) | Deceleration drag acting on piece translation and spin after break-up. |
| mass_variance | float | 30 | 0..100 (percent) | How strongly piece area changes inertia: larger pieces fly and spin less. |
| gravity | float | 200 | 0..8000 (px/s^2) | Gravity acceleration applied to shattered pieces after launch. |
| gravity_direction | float | 90 | -180..180 (degrees) | Direction of gravity in layer x,y space (90 = down). |
| gravity_inclination | float | 0 | -90..90 (degrees) | Gravity tilt in z: 90 pulls pieces forward toward the camera, -90 backward. |
| front_mode | enum | "Layer" | Color, Layer, Tinted Layer, Color + Opacity, Layer + Opacity, Tinted Layer + Opacity | Appearance of piece front faces. |
| front_color | color | "#ffffff" | color | Color used by Color/Tinted Front modes. |
| front_opacity | float | 1 | 0..1 (fraction) | Alpha used by the + Opacity Front modes. |
| side_mode | enum | "Color" | Color, Layer, Tinted Layer, Color + Opacity, Layer + Opacity, Tinted Layer + Opacity | Appearance of extruded piece side faces. |
| side_color | color | "#9a948a" | color | Color used by Color/Tinted Side modes. |
| side_opacity | float | 1 | 0..1 (fraction) | Alpha used by the + Opacity Side modes. |
| back_mode | enum | "Layer" | Color, Layer, Tinted Layer, Color + Opacity, Layer + Opacity, Tinted Layer + Opacity | Appearance of piece back faces (layer mapped backward/mirrored). |
| back_color | color | "#666666" | color | Color used by Color/Tinted Back modes. |
| back_opacity | float | 1 | 0..1 (fraction) | Alpha used by the + Opacity Back modes. |
| light_type | enum | "Distant Source" | Distant Source, Point Source, First Comp Light | Distant directional light, point light at Light Position/Depth, or first comp light approximation (distant from Light Position). |
| light_intensity | float | 1 | 0..20 (x) | Brightness of the light. |
| light_color | color | "#ffffff" | color | Tint of the light. |
| light_position | vec2 | [0.35,0.3] | normalized vec2 (0..1 = layer) | Normalized light position in layer space. |
| light_depth | float | 800 | -8000..8000 (pixels) | Light position in z; negative values move the light behind the layer. |
| ambient_light | float | 0.25 | 0..2 (x) | Even illumination; 1 with all other lighting at 0 makes pieces fully lit. |
| diffuse_reflection | float | 0.75 | 0..4 (x) | Angle-dependent shading strength. |
| specular_reflection | float | 0.5 | 0..4 (x) | Shininess highlight strength. |
| highlight_sharpness | float | 30 | 1..300 (x) | Specular exponent: higher values produce smaller, tighter highlights. |
| camera_system | enum | "Default" | Default, Camera Position, Corner Pins | Default comp-camera view, the Camera Position controls, or the Corner Pins homography. |
| x_rotation | float | 0 | -180..180 (degrees) | Camera rotation around X (Camera Position system). |
| y_rotation | float | 0 | -180..180 (degrees) | Camera rotation around Y (Camera Position system). |
| z_rotation | float | 0 | -180..180 (degrees) | Camera rotation around Z (Camera Position system). |
| x_position | float | 0 | -8000..8000 (pixels) | Camera lateral position in layer x. |
| y_position | float | 0 | -8000..8000 (pixels) | Camera lateral position in layer y. |
| z_position | float | 1000 | 10..20000 (pixels) | Camera distance along z; smaller numbers move the camera closer to the pieces. |
| focal_length | float | 100 | 1..1000 (mm-equivalent) | Lens zoom factor; smaller values zoom in (zoom = 100 / focal_length). |
| transform_order | enum | "XYZ" | XYZ, XZY, YXZ, YZX, ZXY, ZYX | Order in which the X/Y/Z camera rotation angles are applied. |
| upper_left_corner | vec2 | [0,0] | normalized vec2 (0..1 = layer) | Normalized upper-left corner pin (0,0 = layer upper-left). |
| upper_right_corner | vec2 | [1,0] | normalized vec2 (0..1 = layer) | Normalized upper-right corner pin. |
| lower_left_corner | vec2 | [0,1] | normalized vec2 (0..1 = layer) | Normalized lower-left corner pin. |
| lower_right_corner | vec2 | [1,1] | normalized vec2 (0..1 = layer) | Normalized lower-right corner pin. |
| auto_focal_length | bool | true | bool | Uses the pin-derived perspective as-is; when off, perspective terms are scaled by 100 / Focal Length (Corner Pins). |
| focal_length_corner_pins | float | 100 | 1..1000 (mm-equivalent) | Manual focal length used with Corner Pins when Auto Focal Length is off. |

## Inputs
| Name | Role | Required | Description |
| --- | --- | --- | --- |
| custom_map | map | no | Custom shatter map (Pattern = Custom Map): alpha > 0.5 defines pieces; RGB thresholded at 50% splits pieces into eight color classes; pure white with White Tiles Fixed stays intact. |
| gradient_layer | map | no | Gradient timing layer: luminance under each piece center decides shatter order (white first, black last); otherwise samples as black. |
| front_layer | image | no | Optional Front Layer texture (None/unconnected or transparent texels fall back to the shatter layer). |
| side_layer | image | no | Optional Side Layer texture (None/unconnected or transparent texels fall back to the shatter layer). |
| back_layer | image | no | Optional Back Layer texture mapped backward (None/unconnected or transparent texels fall back to the shatter layer). |

## Presets
| Preset | Description |
| --- | --- |
| explosion | Blocks blown outward from the center with thick tumbling pieces. |
| center_blast | Irregular shards blasted from the middle with stronger spin and randomness. |
| brick_fall | Brick wall burst from the lower left with gravity pulling pieces down. |
| two_forces | Diamond tiles pushed by Force 1 and sucked back by negative Force 2. |
| glass_shatter | Dense shards, heavy extrusion, tight glossy highlights. |
| timed_reveal | Threshold 50% with Invert Gradient: only bright-gradient pieces shatter (without a gradient input all pieces do). |
| wireframe_preview | Wireframe Front View with blue force sphere markers. |

## Alpha, limits and clean-room notes
- Premultiplied RGBA8 output; alpha comes from layer-based textures (Color modes are opaque) and 0 over empty background in Rendered views.
- Clean-room defaults: Adobe documentation lists the controls and options but not numeric defaults, internal patterns or shaders. Defaults, ranges and the formulas above are deterministic clean-room choices. Preset patterns are seamless tiling maps (Blocks, Bricks, Diamonds, Shards); custom map connected components are approximated by per-cell pieces clipped to map class/alpha.
- Caps: 4 candidate pieces per pixel (2x2 around the radial back-mapped cell), at most 3 bilinear RGBA texture samples for the winning piece, gradient RGBA sample only when Threshold < 100% and a piece is inside a force sphere, custom-map RGBA samples only for Pattern = Custom Map, ray/box math closed-form. No unbounded loops; hot-path floats use wasm locals and cold/preload values use a small scratch buffer (memory-bounded, deterministic, overwritten per pixel). All presets and the default render pass within the 200M fuel budget at 64x64; larger frames scale fuel with pixel count.
- Clean-room timing: age = time + 0.12 s so frame 0 already shows displacement; animate Radius, Threshold or Strength from 0 to delay shattering.
- Without custom_map the Custom Map pattern has no pieces; without gradient_layer the gradient samples as black. All extra inputs are optional.