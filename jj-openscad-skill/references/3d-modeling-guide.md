# OpenSCAD 3D Modeling Guide

Complete reference for 3D primitives, transformations, CSG operations, and 3D modeling techniques.

## Table of Contents

- [3D Primitives](#3d-primitives)
- [Transformations](#transformations)
- [CSG / Boolean Operations](#csg--boolean-operations)
- [Modifier Characters](#modifier-characters)
- [Special Variables for Resolution](#special-variables-for-resolution)
- [Viewport Special Variables](#viewport-special-variables)
- [Animation](#animation)
- [Rendering](#rendering)
- [Importing 3D Geometry](#importing-3d-geometry)
- [Surface (Heightmap)](#surface-heightmap)
- [Advanced 3D Techniques](#advanced-3d-techniques)

---

## 3D Primitives

### sphere

```openscad
sphere(r = 10);                    // by radius
sphere(d = 20);                    // by diameter
sphere(r = 10, $fn = 100);        // high resolution
sphere(r = 10, $fa = 5, $fs = 0.5); // adaptive resolution
```

- Centered at origin by default
- `$fn` overrides `$fa`/`$fs` when set
- Default resolution uses `$fa = 12` and `$fs = 2`

### cube

```openscad
cube(10);                          // 10x10x10, corner at origin
cube(10, center = true);           // 10x10x10, centered
cube([10, 20, 30]);                // 10x20x30, corner at origin
cube([10, 20, 30], center = true); // 10x20x30, centered
```

- When `center = false` (default), the cube extends from `[0,0,0]` to `[w,d,h]`
- When `center = true`, the cube extends from `[-w/2,-d/2,-h/2]` to `[w/2,d/2,h/2]`

### cylinder

```openscad
cylinder(h = 20, r = 5);                    // straight cylinder
cylinder(h = 20, d = 10);                   // by diameter
cylinder(h = 20, r = 5, center = true);     // centered
cylinder(h = 20, r1 = 10, r2 = 5);          // truncated cone
cylinder(h = 20, r1 = 10, r2 = 5, center = true);
cylinder(h = 20, r = 5, $fn = 6);           // hexagonal prism
cylinder(h = 20, r = 5, $fn = 3);           // triangular prism
cylinder(h = 20, r = 5, $fn = 4);           // square prism
```

- `r1`/`d1` = bottom radius/diameter
- `r2`/`d2` = top radius/diameter
- If only `r`/`d` is given, both top and bottom are the same
- `$fn = 3` gives a triangular prism, `$fn = 4` gives a square prism, etc.

### polyhedron

```openscad
// Simple tetrahedron
points = [
    [0, 0, 0],      // 0
    [10, 0, 0],     // 1
    [5, 10, 0],     // 2
    [5, 5, 10]      // 3
];

faces = [
    [0, 1, 2],      // bottom
    [0, 1, 3],      // front
    [1, 2, 3],      // right
    [2, 0, 3]       // left
];

polyhedron(points = points, faces = faces, convexity = 2);
```

**Face winding rule:** Faces must be defined with vertices in **counter-clockwise** order when viewed from outside the polyhedron. If the polyhedron appears inside-out, reverse the vertex order.

**Convexity parameter:** `convexity` tells the renderer the maximum number of faces a ray can pass through. For simple shapes, use 2. For complex shapes, increase as needed. This is only a hint for the preview renderer.

**Triangle mesh format (alternative):**
```openscad
// Using triangles = instead of faces =
polyhedron(
    points = [[0,0,0], [10,0,0], [5,10,0], [5,5,10]],
    triangles = [[0,1,2], [0,1,3], [1,2,3], [2,0,3]]
);
```

**Points and faces with holes:**
```openscad
// A polyhedron with a hole through it
// Use faces = with a list of face polygons
// Each face can be a polygon with holes (list of lists)
```

---

## Transformations

### translate

```openscad
translate([10, 0, 0]) cube(5);
translate([0, 0, 10]) cylinder(r = 3, h = 5);
```

### rotate

```openscad
// Euler angles (degrees): [x, y, z]
rotate([0, 0, 45]) cube([10, 5, 1]);

// Axis-angle: rotate a degrees around vector v
rotate(a = 45, v = [0, 0, 1]) cube([10, 5, 1]);

// Single axis shorthand
rotate([45, 0, 0]) cube(5);  // rotate 45° around X
rotate([0, 45, 0]) cube(5);  // rotate 45° around Y
rotate([0, 0, 45]) cube(5);  // rotate 45° around Z
```

**Rotation order:** Euler angles are applied in order: X, then Y, then Z (extrinsic). This means `rotate([45, 0, 90])` first rotates 45° around X, then 0° around Y, then 90° around Z.

### scale

```openscad
scale([2, 1, 0.5]) sphere(10);  // stretch X, shrink Z
scale([2, 2, 2]) cube(5);       // uniform scale by 2
```

### mirror

```openscad
// Mirror across the YZ plane (X axis)
mirror([1, 0, 0]) cube([10, 5, 1]);

// Mirror across the XZ plane (Y axis)
mirror([0, 1, 0]) cube([10, 5, 1]);

// Mirror across the XY plane (Z axis)
mirror([0, 0, 1]) cube([10, 5, 1]);

// Mirror across a diagonal plane
mirror([1, 1, 0]) cube(5);
```

The vector `[a, b, c]` defines the normal of the mirror plane.

### resize

```openscad
// Resize to exact dimensions
resize([20, 30, 10]) sphere(10);

// Auto-size one dimension based on others
resize([20, 0, 0], auto = [true, true, false]) sphere(10);
// auto = [x_auto, y_auto, z_auto]
// true means that dimension is computed from the others
```

### color

```openscad
// Named color
color("red") cube(10);
color("blue", alpha = 0.5) sphere(5);

// Hex color
color("#ff0000") cube(10);           // red
color("#ff000080") cube(10);         // red, 50% alpha
color("#f00") cube(10);              // shorthand red
color("#f008") cube(10);             // shorthand red, 50% alpha

// RGBA vector [0-1]
color([1, 0, 0, 0.5]) cube(10);     // red, 50% alpha
color([0, 1, 0]) sphere(5);         // green, fully opaque
```

**Common color names:** red, green, blue, yellow, cyan, magenta, white, black, orange, purple, pink, gray, brown, gold, silver, navy, teal, coral, salmon, khaki, lime, olive, maroon, aqua, turquoise, violet, indigo, plum, orchid, sienna, chocolate, tomato, peru, wheat, tan, snow, ivory, azure, mint, lavender, beige, crimson, ivory, gainsboro, darkgray, lightgray, dimgray, slategray, darkslategray, lightslategray

### multmatrix

Apply an arbitrary 4×4 affine transformation matrix.

```openscad
// Identity matrix
m = [
    [1, 0, 0, 0],
    [0, 1, 0, 0],
    [0, 0, 1, 0],
    [0, 0, 0, 1]
];
multmatrix(m) cube(10);

// Translation via matrix
m = [
    [1, 0, 0, 10],   // translate X by 10
    [0, 1, 0, 0],
    [0, 0, 1, 0],
    [0, 0, 0, 1]
];

// Rotation around Z by 45 degrees
angle = 45;
m = [
    [cos(angle), -sin(angle), 0, 0],
    [sin(angle),  cos(angle), 0, 0],
    [0,           0,          1, 0],
    [0,           0,          0, 1]
];

// Shear
m = [
    [1, 0.5, 0, 0],
    [0, 1,   0, 0],
    [0, 0,   1, 0],
    [0, 0,   0, 1]
];
```

**Matrix format:**
```
[[xx, xy, xz, tx],
 [yx, yy, yz, ty],
 [zx, zy, zz, tz],
 [0,  0,  0,  1 ]]
```
Where `tx, ty, tz` are translation, and the upper-left 3×3 is rotation/scale/shear.

### offset (2D only)

```openscad
// Round offset (Minkowski with circle)
offset(r = 2) square(10, center = true);

// Delta offset (Minkowski with square)
offset(delta = 2) square(10, center = true);

// Chamfered offset
offset(delta = 2, chamfer = true) square(10, center = true);

// Negative offset (inward)
offset(r = -1) circle(10);
```

### hull

Computes the convex hull of all children.

```openscad
hull() {
    cube(10, center = true);
    translate([20, 0, 0]) sphere(5);
}
// Creates a single convex shape encompassing both objects
```

**Common use:** Create rounded shapes by hulling spheres:
```openscad
hull() {
    translate([0, 0, 0]) sphere(r = 2);
    translate([10, 0, 0]) sphere(r = 2);
    translate([10, 10, 0]) sphere(r = 2);
    translate([0, 10, 0]) sphere(r = 2);
}
// Creates a rounded rectangle
```

### minkowski

Computes the Minkowski sum of all children.

```openscad
// Round the edges of a cube
minkowski() {
    cube([10, 10, 10], center = true);
    sphere(r = 2);
}

// Create a rounded rectangle
minkowski() {
    cube([10, 10, 1], center = true);
    cylinder(r = 2, h = 1);
}
```

**Note:** Minkowski is computationally expensive. Use sparingly, especially with high `$fn`.

---

## CSG / Boolean Operations

### union

```openscad
union() {
    cube(10, center = true);
    sphere(7);
}
// Combines all children into one solid
// This is the default if no operation is specified
```

### difference

```openscad
difference() {
    cube(10, center = true);           // body
    cylinder(r = 3, h = 12, center = true); // hole
}
// Subtracts all children after the first from the first
```

**Multiple subtractions:**
```openscad
difference() {
    cube([20, 20, 10], center = true);
    // Hole 1
    translate([-5, 0, 0]) cylinder(r = 2, h = 12, center = true);
    // Hole 2
    translate([5, 0, 0]) cylinder(r = 2, h = 12, center = true);
}
```

### intersection

```openscad
intersection() {
    cube(10, center = true);
    sphere(7);
}
// Keeps only the volume common to all children
```

### Nested CSG

```openscad
difference() {
    union() {
        cube([20, 10, 5], center = true);
        translate([0, 0, 5]) cylinder(r = 5, h = 5);
    }
    // Subtract a hole through everything
    cylinder(r = 2, h = 15, center = true);
}
```

---

## Modifier Characters

Modifier characters are prefixes placed before an object statement. They are debugging aids and do not change the final output when removed.

### `*` — Disable Modifier

```openscad
*cube(10);        // This object is not rendered
sphere(5);        // This object IS rendered
```

### `!` — Root Modifier

```openscad
!cube(10);        // Only this object (and its subtree) is rendered
sphere(5);        // Not rendered
cylinder(r = 3);  // Not rendered
```

Useful for isolating a single part during development.

### `#` — Debug Modifier

```openscad
#cube(10);        // Rendered with red transparent highlight
sphere(5);        // Rendered normally
```

Useful for seeing where an object is positioned.

### `%` — Background Modifier

```openscad
%cylinder(r = 10, h = 20);  // Rendered as transparent ghost
cube(5);                     // Rendered normally
```

Useful for seeing reference geometry without it interfering with boolean operations.

---

## Special Variables for Resolution

OpenSCAD approximates circles and curves with line segments. Three special variables control this:

### `$fn` — Number of Fragments

```openscad
sphere(r = 10, $fn = 100);   // 100 segments (very smooth)
cylinder(r = 5, $fn = 6);    // hexagonal prism
cylinder(r = 5, $fn = 4);    // square prism
```

When `$fn` is set, it overrides `$fa` and `$fs`.

### `$fa` — Minimum Angle

```openscad
$fa = 5;   // Each segment spans at most 5 degrees
```

Default: 12 degrees. Lower values = smoother curves.

### `$fs` — Minimum Size

```openscad
$fs = 0.5;  // Each segment is at least 0.5mm long
```

Default: 2mm. Lower values = smoother curves for small circles.

### Resolution Strategy

```openscad
// For small circles, use $fs
$fa = 12;    // default
$fs = 0.5;   // fine segments for small features

// For large circles, use $fa
$fa = 2;     // very smooth arcs
$fs = 2;     // default

// For exact control, use $fn
$fn = 360;   // 1 degree per segment
```

**Best practice:** Set `$fn` per-object rather than globally, to avoid making everything high-resolution:
```openscad
module precision_cylinder(r, h) {
    cylinder(r = r, h = h, $fn = max(30, ceil(2 * PI * r / 0.5)));
}
```

---

## Viewport Special Variables

These variables are read-only and reflect the current viewport state.

| Variable | Type | Description |
|----------|------|-------------|
| `$vpr` | `[x, y, z]` | Viewport rotation angles (degrees) |
| `$vpt` | `[x, y, z]` | Viewport translation (pan) |
| `$vpd` | number | Viewport camera distance |
| `$vpf` | number | Viewport field of view (degrees) |

```openscad
// Create geometry that always faces the camera
rotate($vpr) text("Label");
```

---

## Animation

The `$t` variable cycles from 0 to 1 during animation.

```openscad
// Simple rotation animation
rotate([0, 0, $t * 360]) cube([10, 5, 1]);

// Oscillating motion
translate([0, 0, 10 * sin($t * 360)]) sphere(5);

// Step through positions
translate([0, 0, $t * 50]) cube(5);
```

**Animation settings:**
- Set FPS and Steps in View → Animate
- `$t` goes from 0 to 1 over the animation cycle
- Use `sin($t * 360)` for smooth oscillation (trig functions use degrees)

---

## Rendering

### `$preview`

```openscad
if ($preview) {
    // Fast preview geometry (F5)
    cube(10);
} else {
    // Full render geometry (F6)
    // More detailed, slower
    cube(10, $fn = 100);
}
```

### `render(convexity)`

```openscad
render(convexity = 4) {
    // Forces the geometry to be rendered
    // Useful for complex CSG that confuses the preview
    difference() {
        cube(20, center = true);
        for (i = [0:10])
            rotate([0, 0, i * 36]) cylinder(r = 2, h = 25, center = true);
    }
}
```

`convexity` hints at the maximum number of faces a ray can pass through. For most shapes, 2-10 is sufficient.

---

## Importing 3D Geometry

```openscad
// STL
import("model.stl", convexity = 10);

// OFF
import("model.off", convexity = 10);

// AMF
import("model.amf", convexity = 10);

// 3MF
import("model.3mf", convexity = 10);
```

**Convexity parameter:** Same as for `polyhedron` — a hint for the preview renderer. Set to the maximum number of faces a ray can pass through the imported model.

**Centering imported models:**
Imported models are not centered by default. Use `translate` to center:
```openscad
// If you know the model bounds
translate([-50, -50, 0]) import("model.stl", convexity = 10);
```

---

## Surface (Heightmap)

```openscad
// From .dat file (text matrix of heights)
surface(file = "heightmap.dat", center = true, convexity = 10);

// From PNG image (grayscale = height)
surface(file = "heightmap.png", center = true, invert = false);
```

**.dat format:**
```
10 20 30 40
15 25 35 45
20 30 40 50
```
Each row is a line of space-separated numbers. Each number is the Z height at that grid point.

**PNG format:**
- Pixel brightness = height (0 = black = 0, 255 = white = max)
- `invert = true` flips the height mapping

---

## Advanced 3D Techniques

### Rounded Edges with Hull

```openscad
module rounded_cube(size, r) {
    hull() {
        translate([r, r, r]) sphere(r);
        translate([size[0]-r, r, r]) sphere(r);
        translate([r, size[1]-r, r]) sphere(r);
        translate([size[0]-r, size[1]-r, r]) sphere(r);
        translate([r, r, size[2]-r]) sphere(r);
        translate([size[0]-r, r, size[2]-r]) sphere(r);
        translate([r, size[1]-r, size[2]-r]) sphere(r);
        translate([size[0]-r, size[1]-r, size[2]-r]) sphere(r);
    }
}

rounded_cube([20, 30, 10], 2);
```

### Chamfered Edges

```openscad
module chamfered_cube(size, chamfer) {
    hull() {
        translate([chamfer, chamfer, chamfer])
            cube([size[0]-2*chamfer, size[1]-2*chamfer, size[2]-2*chamfer]);
    }
}
```

### Parametric Gear (Simplified)

```openscad
module gear_2d(r, teeth, tooth_depth) {
    for (i = [0:teeth-1]) {
        rotate([0, 0, i * 360/teeth])
            translate([r, 0])
                square([tooth_depth, tooth_depth/2], center = true);
    }
    circle(r = r);
}
```

### Threaded Rod

```openscad
module threaded_rod(r, pitch, length, segments = 32) {
    turns = length / pitch;
    linear_extrude(height = length, twist = turns * 360, slices = segments * turns)
        translate([r, 0, 0])
            circle(r = pitch/4);
    cylinder(r = r - pitch/4, h = length, $fn = segments);
}
```

### Parametric Box with Lid

```openscad
module parametric_box(w, d, h, wall = 2, tolerance = 0.2) {
    // Box body
    difference() {
        cube([w, d, h]);
        translate([wall, wall, wall])
            cube([w - 2*wall, d - 2*wall, h]);
    }
}

module parametric_lid(w, d, wall = 2, tolerance = 0.2) {
    // Lid
    difference() {
        cube([w, d, wall]);
        translate([wall + tolerance, wall + tolerance, 0])
            cube([w - 2*(wall + tolerance), d - 2*(wall + tolerance), wall]);
    }
    // Lip
    translate([wall, wall, wall])
        cube([w - 2*wall, d - 2*wall, wall/2]);
}
```

### Text on Curved Surface

```openscad
module text_on_cylinder(text_str, r, h, font_size = 5) {
    circumference = 2 * PI * r;
    angle = len(text_str) * font_size / circumference * 360;
    
    for (i = [0:len(text_str)-1]) {
        char_angle = i * font_size / circumference * 360;
        rotate([0, 0, char_angle])
            translate([r, 0, h])
                rotate([90, 0, 90])
                    linear_extrude(0.1)
                        text(text_str[i], size = font_size, font = "Liberation Sans");
    }
}
```

### Parametric Spring

```openscad
module spring(r, pitch, height, wire_r, turns) {
    steps = turns * 360;
    for (t = [0:steps]) {
        angle = t;
        z = t / 360 * pitch;
        translate([r * cos(angle), r * sin(angle), z])
            sphere(r = wire_r);
    }
}
```

### Fillet (Edge Rounding)

```openscad
module fillet(r, length) {
    difference() {
        cube([r, r, length]);
        translate([r, r, -1])
            cylinder(r = r, h = length + 2, $fn = 32);
    }
}