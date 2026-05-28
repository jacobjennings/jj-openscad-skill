# OpenSCAD 2D Subsystem

Complete reference for 2D primitives, extrusion, text, projection, and 2D-to-3D techniques.

## Table of Contents

- [2D Primitives](#2d-primitives)
- [Text](#text)
- [2D to 3D Extrusion](#2d-to-3d-extrusion)
- [3D to 2D Projection](#3d-to-2d-projection)
- [Importing 2D Geometry](#importing-2d-geometry)
- [2D Boolean Operations](#2d-boolean-operations)
- [2D Transformations](#2d-transformations)
- [Advanced 2D Techniques](#advanced-2d-techniques)

---

## 2D Primitives

### circle

```openscad
circle(r = 10);                    // by radius
circle(d = 20);                    // by diameter
circle(r = 10, $fn = 100);        // high resolution
circle(r = 10, $fn = 6);          // hexagon
circle(r = 10, $fn = 4);          // square (rotated 45°)
circle(r = 10, $fn = 3);          // triangle
```

- Centered at origin by default
- `$fn` controls the number of sides (polygon approximation)
- When `$fn = 4`, the result is a square rotated 45° (diamond)

### square

```openscad
square(10);                        // 10x10, corner at origin
square(10, center = true);         // 10x10, centered
square([20, 10]);                  // 20x10, corner at origin
square([20, 10], center = true);   // 20x10, centered
```

- When `center = false` (default), extends from `[0,0]` to `[w,h]`
- When `center = true`, extends from `[-w/2,-h/2]` to `[w/2,h/2]`

### polygon

```openscad
// Simple triangle
polygon(points = [[0,0], [10,0], [5,10]]);

// Square
polygon(points = [[0,0], [10,0], [10,10], [0,10]]);

// With paths (for multi-polygon or holes)
polygon(
    points = [[0,0], [10,0], [10,10], [0,10], [2,2], [8,2], [8,8], [2,8]],
    paths = [[0,1,2,3], [7,6,5,4]]  // outer CCW, inner CW for hole
);
```

**Path winding rule:**
- Outer paths: counter-clockwise (CCW)
- Inner paths (holes): clockwise (CW)
- If a polygon appears inside-out, reverse the path order

**Multiple holes:**
```openscad
polygon(
    points = [
        // Outer boundary
        [0,0], [20,0], [20,20], [0,20],
        // Hole 1
        [3,3], [7,3], [7,7], [3,7],
        // Hole 2
        [13,13], [17,13], [17,17], [13,17]
    ],
    paths = [
        [0,1,2,3],           // outer (CCW)
        [7,6,5,4],           // hole 1 (CW)
        [11,10,9,8]          // hole 2 (CW)
    ]
);
```

---

## Text

```openscad
text("Hello");
text("Hello", size = 10);
text("Hello", size = 10, font = "Liberation Sans");
text("Hello", size = 10, font = "Liberation Sans:style=Bold");
text("Hello", size = 10, halign = "center", valign = "center");
text("Hello", spacing = 1.5);
text("Hello", direction = "ltr");       // left-to-right
text("Hello", direction = "ttb");       // top-to-bottom
text("Hello", language = "en");
text("Hello", script = "latin");
```

### Text Parameters

| Parameter | Default | Values | Description |
|-----------|---------|--------|-------------|
| `text` | — | string | The text to render |
| `size` | 10 | number | Font size in mm |
| `font` | "" | string | Font name (system-dependent) |
| `halign` | "left" | "left", "center", "right" | Horizontal alignment |
| `valign` | "baseline" | "top", "center", "baseline", "bottom" | Vertical alignment |
| `spacing` | 1.0 | number | Character spacing multiplier |
| `direction` | "ltr" | "ltr", "rtl", "ttb", "btt" | Text direction |
| `language` | "en" | string | Language code |
| `script` | "latin" | string | Script type |

### Font Specification

```openscad
// System fonts (depends on OS and installed fonts)
text("Hello", font = "Arial");
text("Hello", font = "Times New Roman");
text("Hello", font = "Courier New");

// OpenSCAD built-in fonts (Liberation family)
text("Hello", font = "Liberation Sans");
text("Hello", font = "Liberation Sans:style=Bold");
text("Hello", font = "Liberation Sans:style=Italic");
text("Hello", font = "Liberation Sans:style=Bold Italic");
text("Hello", font = "Liberation Serif");
text("Hello", font = "Liberation Mono");
```

### Text Metrics

```openscad
// Get text bounding box (approximate)
t = "Hello World";
// Width ≈ len(t) * size * 0.6 (rough estimate, varies by font)
// Height ≈ size

// More accurate: use the text() module and measure with hull/projection
```

### Text on Path

```openscad
module text_on_path(text_str, r, font_size = 5) {
    circumference = 2 * PI * r;
    for (i = [0:len(text_str)-1]) {
        char_angle = i * font_size / circumference * 360;
        rotate([0, 0, char_angle])
            translate([r, 0])
                text(text_str[i], size = font_size, halign = "center", valign = "center");
    }
}
```

---

## 2D to 3D Extrusion

### linear_extrude

```openscad
// Basic extrusion
linear_extrude(height = 10) circle(r = 5);

// Centered
linear_extrude(height = 10, center = true) circle(r = 5);

// With twist
linear_extrude(height = 20, twist = 90) square([10, 5], center = true);

// With twist and slices (smoothness)
linear_extrude(height = 20, twist = 90, slices = 50) square([10, 5], center = true);

// With scale (taper)
linear_extrude(height = 10, scale = 0.5) circle(r = 5);

// Twist + scale
linear_extrude(height = 20, twist = 180, scale = 0.1, slices = 100) square(10, center = true);
```

### linear_extrude Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `height` | 100 | Extrusion height in mm |
| `center` | false | Center along Z axis |
| `convexity` | 10 | Max faces a ray can pass through |
| `twist` | 0 | Twist angle in degrees over the height |
| `slices` | — | Number of layers for twist (auto if not set) |
| `scale` | 1.0 | Scale factor at top (1.0 = no taper) |
| `$fn` | — | Segments for curved profiles |

### rotate_extrude

```openscad
// Full revolution
rotate_extrude() translate([10, 0, 0]) circle(r = 2);

// Partial revolution
rotate_extrude(angle = 270) translate([10, 0, 0]) circle(r = 2);

// With $fn for smoothness
rotate_extrude($fn = 100) translate([10, 0, 0]) circle(r = 2);

// Create a torus
rotate_extrude() translate([10, 0, 0]) circle(r = 3);

// Create a bowl
rotate_extrude(angle = 270) translate([10, 0, 0]) square([5, 10]);
```

### rotate_extrude Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `angle` | 360 | Revolution angle in degrees |
| `convexity` | 10 | Max faces a ray can pass through |
| `$fn` | — | Segments for the revolution |

**Important:** The 2D profile for `rotate_extrude` must be in the **positive X half-plane** (x ≥ 0). The profile is rotated around the Z axis.

**rotate_extrude with arc:**
```openscad
// Create a partial torus (arc)
rotate_extrude(angle = 180, $fn = 60)
    translate([20, 0, 0])
        circle(r = 5, $fn = 30);
```

---

## 3D to 2D Projection

### projection

```openscad
// Project 3D object onto XY plane (shadow)
projection() sphere(10);

// Cut at Z=0
projection(cut = true) sphere(10);

// Cut at a specific height
translate([0, 0, -5]) projection(cut = true) sphere(10);
```

### projection Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `cut` | false | If true, take a cross-section at Z=0 |
| `convexity` | 10 | Max faces a ray can pass through |

**Common use:** Create 2D silhouettes of 3D objects for DXF export or further 2D operations.

```openscad
// Get the cross-section of a complex shape
projection(cut = true)
    rotate([90, 0, 0])
        linear_extrude(height = 1)
            circle(r = 10);
```

---

## Importing 2D Geometry

### import (2D formats)

```openscad
// DXF file
import("drawing.dxf", convexity = 10);

// SVG file
import("logo.svg", convexity = 10);
```

**DXF layers:**
```openscad
// Import specific layer
import("drawing.dxf", layer = "layer_name");
```

**SVG scaling:**
SVG files may need scaling. The `dpi` parameter controls the conversion:
```openscad
import("logo.svg", dpi = 96);  // default
import("logo.svg", dpi = 72);  // for some SVG files
```

---

## 2D Boolean Operations

2D shapes support the same CSG operations as 3D:

```openscad
// Union
union() {
    circle(r = 10);
    square(15, center = true);
}

// Difference (cut holes)
difference() {
    circle(r = 10);
    circle(r = 5);
}

// Intersection
intersection() {
    circle(r = 10);
    square(15, center = true);
}
```

---

## 2D Transformations

All 3D transformations work on 2D shapes, but only the X and Y components apply:

```openscad
translate([5, 5]) circle(r = 3);
rotate([0, 0, 45]) square(10, center = true);
scale([2, 1]) circle(r = 5);
mirror([1, 0, 0]) polygon([[0,0], [10,0], [5,10]]);
```

### offset (2D only)

```openscad
// Round offset (expand/contract with rounded corners)
offset(r = 2) square(10, center = true);    // expand
offset(r = -2) circle(10);                  // contract

// Delta offset (expand/contract with sharp corners)
offset(delta = 2) square(10, center = true);
offset(delta = -2) circle(10);

// Chamfered offset
offset(delta = 2, chamfer = true) square(10, center = true);
```

**Difference between `r` and `delta`:**
- `r`: Round corners (Minkowski with circle)
- `delta`: Sharp corners (Minkowski with square)
- `delta` with `chamfer = true`: Chamfered corners

---

## Advanced 2D Techniques

### Parametric 2D Profiles

```openscad
// L-shaped profile
module l_profile(w1, h1, w2, h2) {
    polygon(points = [
        [0, 0], [w1, 0], [w1, h1], [w2, h1], [w2, h2], [0, h2]
    ]);
}

// T-shaped profile
module t_profile(w_flange, h_flange, w_web, h_web) {
    polygon(points = [
        [0, 0], [w_flange, 0], [w_flange, h_flange],
        [(w_flange + w_web)/2, h_flange],
        [(w_flange + w_web)/2, h_flange + h_web],
        [(w_flange - w_web)/2, h_flange + h_web],
        [(w_flange - w_web)/2, h_flange],
        [0, h_flange]
    ]);
}

// U-channel profile
module u_channel(w, h, wall) {
    difference() {
        square([w, h]);
        translate([wall, wall]) square([w - 2*wall, h]);
    }
}
```

### Rounded 2D Shapes

```openscad
// Rounded rectangle
module rounded_rect(w, h, r) {
    hull() {
        translate([r, r]) circle(r);
        translate([w-r, r]) circle(r);
        translate([r, h-r]) circle(r);
        translate([w-r, h-r]) circle(r);
    }
}

// Stadium (capsule) shape
module stadium(w, r) {
    hull() {
        translate([r, 0]) circle(r);
        translate([w-r, 0]) circle(r);
    }
}

// Regular polygon
module regular_polygon(r, n) {
    circle(r = r, $fn = n);
}

// Star shape
module star(outer_r, inner_r, points) {
    polygon([for (i = [0:points*2-1])
        (i % 2 == 0)
            ? [outer_r * cos(i * 180/points), outer_r * sin(i * 180/points)]
            : [inner_r * cos(i * 180/points), inner_r * sin(i * 180/points)]
    ]);
}
```

### 2D Parametric Shapes with Functions

```openscad
// Ellipse
module ellipse(a, b) {
    scale([a, b]) circle(r = 1, $fn = 100);
}

// Superellipse (squircle)
module superellipse(a, b, n, steps = 100) {
    polygon([for (i = [0:steps-1])
        let (t = i * 360 / steps)
        [a * sign(cos(t)) * pow(abs(cos(t)), 2/n),
         b * sign(sin(t)) * pow(abs(sin(t)), 2/n)]
    ]);
}

// Archimedean spiral (2D)
module spiral_2d(r_start, r_end, turns, steps = 200) {
    for (i = [0:steps-1]) {
        t1 = i / steps * turns * 360;
        t2 = (i + 1) / steps * turns * 360;
        r1 = r_start + (r_end - r_start) * i / steps;
        r2 = r_start + (r_end - r_start) * (i + 1) / steps;
        polygon([
            [0, 0],
            [r1 * cos(t1), r1 * sin(t1)],
            [r2 * cos(t2), r2 * sin(t2)]
        ]);
    }
}
```

### Gear Profile (2D)

```openscad
module gear_2d(r, teeth, tooth_depth, pressure_angle = 20) {
    tooth_angle = 360 / teeth;
    for (i = [0:teeth-1]) {
        a = i * tooth_angle;
        // Simplified gear tooth
        rotate([0, 0, a]) {
            translate([r, 0])
                square([tooth_depth, tooth_depth * 0.3], center = true);
        }
    }
    circle(r = r, $fn = teeth * 4);
}
```

### 2D Path Operations

```openscad
// Create a path of points
function circle_path(r, n = 32) = [for (i = [0:n-1]) [r * cos(i*360/n), r * sin(i*360/n)]];

// Create a rounded polygon from a path
module rounded_path(path, r) {
    for (i = [0:len(path)-1]) {
        hull() {
            translate(path[i]) circle(r);
            translate(path[(i+1) % len(path)]) circle(r);
        }
    }
}
```

### DXF Export Workflow

```openscad
// Create a 2D profile for laser cutting
module laser_cut_profile() {
    difference() {
        rounded_rect(50, 30, 3);
        // Mounting holes
        translate([5, 5]) circle(r = 1.5);
        translate([45, 5]) circle(r = 1.5);
        translate([5, 25]) circle(r = 1.5);
        translate([45, 25]) circle(r = 1.5);
    }
}

// Render as 2D for DXF export
laser_cut_profile();
```

### Parametric Bracket (2D to 3D)

```openscad
module bracket_2d(width, height, wall, hole_r) {
    difference() {
        // Outer shape
        polygon(points = [
            [0, 0], [width, 0], [width, height],
            [width - wall, height], [width - wall, wall],
            [wall, wall], [wall, height], [0, height]
        ]);
        // Mounting holes
        translate([width/2, height - wall/2]) circle(r = hole_r);
        translate([wall/2, height/2]) circle(r = hole_r);
    }
}

// Extrude to 3D
linear_extrude(height = 5) bracket_2d(30, 20, 3, 2);