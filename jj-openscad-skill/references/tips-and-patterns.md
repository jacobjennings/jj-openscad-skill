# OpenSCAD Tips and Patterns

Parametric design patterns, reusable library architecture, best practices, and common idioms for writing clean, maintainable OpenSCAD code.

## Table of Contents

- [Parametric Design Philosophy](#parametric-design-philosophy)
- [Reusable Module Libraries](#reusable-module-libraries)
- [Vector Math Utilities](#vector-math-utilities)
- [Stacking and Layout Patterns](#stacking-and-layout-patterns)
- [Debugging Techniques](#debugging-techniques)
- [Performance Optimization](#performance-optimization)
- [File Organization](#file-organization)
- [Common Idioms](#common-idioms)
- [Pitfalls and Gotchas](#pitfalls-and-gotchas)
- [Customizer Integration](#customizer-integration)
- [Export Workflows](#export-workflows)

---

## Parametric Design Philosophy

### Avoid Magic Numbers

```openscad
// BAD: hardcoded values
module bad_box() {
    cube([9, 9, 3]);
    translate([0, 0, 3]) cube([3, 3, 9]);
}

// GOOD: parametric
module good_box(width, depth, height, wall = 2) {
    difference() {
        cube([width, depth, height]);
        translate([wall, wall, wall])
            cube([width - 2*wall, depth - 2*wall, height]);
    }
}
```

### Use Variables for Derived Dimensions

```openscad
// Parameters
bolt_d = 5;
clearance = 0.5;
wall = 2;

// Derived
hole_d = bolt_d + clearance;
outer_d = hole_d + 2 * wall;

// Use derived values
difference() {
    cylinder(d = outer_d, h = 10);
    cylinder(d = hole_d, h = 12, center = true);
}
```

### Center Everything

```openscad
// Always use center = true for primitives when building assemblies
cube([10, 20, 5], center = true);
cylinder(r = 3, h = 10, center = true);
sphere(r = 5);  // sphere is always centered

// This makes translation and rotation predictable
translate([15, 0, 0]) cube([10, 20, 5], center = true);
```

---

## Reusable Module Libraries

### Library File Structure

```
my_project/
├── main.scad              # Main assembly
├── parts/
│   ├── bracket.scad       # Individual part
│   ├── housing.scad       # Individual part
│   └── fastener.scad      # Individual part
└── lib/
    ├── utils.scad         # Utility functions/modules
    ├── hardware.scad      # Hardware models
    └── math.scad          # Math helper functions
```

### Using `use` vs `include`

```openscad
// main.scad
use <lib/utils.scad>       // Only imports modules/functions
use <lib/hardware.scad>
include <parts/bracket.scad>  // Imports everything, runs top-level code

// utils.scad
module rounded_cube(size, r) { ... }
function sum(v) = ...;
// No top-level geometry or variable assignments that would conflict
```

### Parameterized Library Modules

```openscad
// lib/hardware.scad

module bolt(d, length, head_d, head_h) {
    // Shaft
    cylinder(d = d, h = length, $fn = 24);
    // Head
    translate([0, 0, length])
        cylinder(d = head_d, h = head_h, $fn = 24);
}

module m3_bolt(length) {
    bolt(d = 3, length = length, head_d = 5.5, head_h = 2);
}

module m5_bolt(length) {
    bolt(d = 5, length = length, head_d = 8.5, head_h = 3.5);
}

module nut(d, thickness) {
    cylinder(d = d, h = thickness, $fn = 6);
}

module m3_nut() { nut(d = 6.2, thickness = 2.4); }
module m5_nut() { nut(d = 8.8, thickness = 4.2); }
```

### Enclosure Generator Pattern

```openscad
module parametric_enclosure(
    inner_w, inner_d, inner_h,
    wall = 2,
    lid_height = 5,
    tolerance = 0.2,
    corner_r = 2
) {
    // Box body
    difference() {
        rounded_cube([inner_w + 2*wall, inner_d + 2*wall, inner_h + wall], corner_r);
        translate([wall, wall, wall])
            cube([inner_w, inner_d, inner_h + 1]);
    }
    
    // Lid (separate piece)
    translate([0, inner_d + 2*wall + 10, 0]) {
        difference() {
            rounded_cube([inner_w + 2*wall, inner_d + 2*wall, lid_height], corner_r);
            translate([wall + tolerance, wall + tolerance, wall])
                cube([inner_w - 2*tolerance, inner_d - 2*tolerance, lid_height]);
        }
    }
}
```

---

## Vector Math Utilities

### Cumulative Sum

```openscad
// Cumulative sum: [2, 4, 6] -> [2, 6, 12]
function vecsum(v, until = -1) = [
    for (
        a = 0, b = v[0];
        a < (until > 0 ? until : len(v));
        a = a + 1, b = b + (v[a] == undef ? 0 : v[a])
    ) b
];

// Total sum of vector
function vec_total(v, until = -1) = vecsum(v, until)[len(vecsum(v, until)) - 1];

// Last element
function last_vec(v) = v[len(v) - 1];

// Z offset for stacking
function z_offset_from_vec(v, i) = i == 0 ? 0 : vec_total(v, i);
```

### 3D Vector Operations

```openscad
function vadd(a, b) = [a[0]+b[0], a[1]+b[1], a[2]+b[2]];
function vsub(a, b) = [a[0]-b[0], a[1]-b[1], a[2]-b[2]];
function vmul(a, s) = [a[0]*s, a[1]*s, a[2]*s];
function vdot(a, b) = a[0]*b[0] + a[1]*b[1] + a[2]*b[2];
function vcross(a, b) = [
    a[1]*b[2] - a[2]*b[1],
    a[2]*b[0] - a[0]*b[2],
    a[0]*b[1] - a[1]*b[0]
];
function vlen(v) = sqrt(v[0]*v[0] + v[1]*v[1] + v[2]*v[2]);
function vnorm(v) = let(l = vlen(v)) l > 0 ? [v[0]/l, v[1]/l, v[2]/l] : [0,0,0];
function vlerp(a, b, t) = vadd(vmul(a, 1-t), vmul(b, t));
```

### Matrix Utilities

```openscad
// 4x4 identity matrix
identity = [
    [1, 0, 0, 0],
    [0, 1, 0, 0],
    [0, 0, 1, 0],
    [0, 0, 0, 1]
];

// Translation matrix
function translation_matrix(t) = [
    [1, 0, 0, t[0]],
    [0, 1, 0, t[1]],
    [0, 0, 1, t[2]],
    [0, 0, 0, 1]
];

// Z-rotation matrix
function rotation_z_matrix(angle) = [
    [cos(angle), -sin(angle), 0, 0],
    [sin(angle),  cos(angle), 0, 0],
    [0,           0,          1, 0],
    [0,           0,          0, 1]
];

// Scale matrix
function scale_matrix(s) = [
    [s[0], 0,    0,    0],
    [0,    s[1], 0,    0],
    [0,    0,    s[2], 0],
    [0,    0,    0,    1]
];
```

---

## Stacking and Layout Patterns

### Stacking Module

```openscad
// Stack children vertically based on their heights
module translate_z_stack(stack_v) {
    for (i = [0:$children-1])
        translate([0, 0, z_offset_from_vec(stack_v, i)])
            children(i);
}

// Usage
heights = [9, 3, 9];
translate_z_stack(heights) {
    cube([10, 10, 9], center = true);   // height 9
    cube([20, 20, 3], center = true);   // height 3
    cube([10, 10, 9], center = true);   // height 9
}
```

### Stacking with Extrusion

```openscad
// Stack 2D profiles with automatic extrusion
module translate_extrude_z_stack(stack_v) {
    for (i = [0:$children-1])
        translate([0, 0, z_offset_from_vec(stack_v, i)])
            linear_extrude(stack_v[i])
                children(i);
}

// Usage
heights = [9, 3, 9];
translate_extrude_z_stack(heights) {
    square([10, 10], center = true);
    square([20, 20], center = true);
    square([10, 10], center = true);
}
```

### Grid Layout

```openscad
module grid_layout(cols, spacing_x, spacing_y) {
    for (i = [0:$children-1]) {
        col = i % cols;
        row = floor(i / cols);
        translate([col * spacing_x, row * spacing_y, 0])
            children(i);
    }
}

// Circular layout
module circular_layout(r, n) {
    for (i = [0:n-1])
        rotate([0, 0, i * 360/n])
            translate([r, 0, 0])
                children(i % $children);
}
```

### Linear Array

```openscad
module linear_array(count, spacing) {
    for (i = [0:count-1])
        translate([i * spacing, 0, 0])
            children();
}

// Usage
linear_array(5, 15) cylinder(r = 3, h = 10);
```

---

## Debugging Techniques

### Use Modifier Characters

```openscad
// See where a hole will be cut
difference() {
    cube(20, center = true);
    #cylinder(r = 3, h = 25, center = true);  // red highlight
}

// See reference geometry
%cylinder(r = 10, h = 20);  // ghost
cube(5);                     // solid
```

### Use `echo` for Debugging

```openscad
echo("Width: ", width);
echo("Computed offset: ", [x, y, z]);
echo("List contents: ", my_list);
echo("Length: ", len(my_list));
echo("Version: ", version());
```

### Use `assert` for Validation

```openscad
module my_module(w, h, d) {
    assert(w > 0, str("Width must be positive, got: ", w));
    assert(h > 0, str("Height must be positive, got: ", h));
    assert(d > 0, str("Depth must be positive, got: ", d));
    cube([w, h, d]);
}
```

### Isolate Parts with `!`

```openscad
// Show only the bracket
!bracket();
housing();      // hidden
fasteners();    // hidden
```

### Use `$preview` for Fast Iteration

```openscad
if ($preview) {
    // Simplified geometry for fast preview
    cube(10);
} else {
    // Full detail for final render
    cube(10, $fn = 100);
}
```

---

## Performance Optimization

### Set `$fn` Per-Object

```openscad
// BAD: global high resolution
$fn = 100;
sphere(10);           // 100 segments (unnecessary)
cylinder(r = 1, h = 5); // 100 segments (wasteful for small feature)

// GOOD: per-object resolution
sphere(10, $fn = 50);
cylinder(r = 1, h = 5, $fn = 16);
```

### Use `render()` for Complex CSG

```openscad
// Force render to avoid preview artifacts
render(convexity = 10) {
    difference() {
        sphere(20, $fn = 100);
        for (i = [0:36])
            rotate([0, 0, i * 10])
                cylinder(r = 2, h = 25, center = true);
    }
}
```

### Avoid Unnecessary Minkowski

```openscad
// Minkowski is very expensive
// BAD: minkowski on complex shape
minkowski() {
    complex_shape();  // expensive
    sphere(1);
}

// GOOD: use hull() or offset() when possible
hull() {
    translate([0, 0, 0]) sphere(r = 2);
    translate([10, 0, 0]) sphere(r = 2);
}
```

### Minimize Polyhedron Complexity

```openscad
// Use appropriate convexity
polyhedron(points = [...], faces = [...], convexity = 2);
// convexity = 2 for simple shapes
// convexity = 10+ for complex shapes with many internal faces
```

---

## File Organization

### Project Structure

```
project/
├── main.scad              # Assembly view
├── config.scad            # Global parameters
├── parts/
│   ├── part_a.scad        # Individual part
│   ├── part_b.scad        # Individual part
│   └── part_c.scad        # Individual part
├── lib/
│   ├── utils.scad         # Utility functions
│   ├── hardware.scad      # Hardware models
│   └── math.scad          # Math helpers
└── output/                # Exported STL files
```

### Config File Pattern

```openscad
// config.scad
// Global parameters for the project

// Dimensions
box_width = 100;
box_depth = 60;
box_height = 40;
wall_thickness = 2;

// Tolerances
print_tolerance = 0.2;
fit_tolerance = 0.1;

// Hardware
bolt_d = 3;
nut_d = 6.2;

// Resolution
$fn = 32;  // default resolution
```

### Part File Pattern

```openscad
// parts/bracket.scad
use <../lib/utils.scad>
include <../config.scad>

module bracket(width, height, wall, hole_d) {
    difference() {
        cube([width, height, wall]);
        translate([width/2, height/2, -1])
            cylinder(d = hole_d, h = wall + 2);
    }
}

// Self-test when run directly
bracket(30, 20, wall_thickness, bolt_d);
```

---

## Common Idioms

### Centering Imported Models

```openscad
// Center a model that's at origin corner
module center_at_origin() {
    // Requires knowing the model bounds
    translate([-50, -50, 0]) children();
}

// Or use projection to find bounds
module auto_center() {
    // Approximate: translate by half of bounding box
    // (requires manual measurement)
}
```

### Creating Washers/Spacers

```openscad
module washer(outer_d, inner_d, thickness) {
    difference() {
        cylinder(d = outer_d, h = thickness);
        cylinder(d = inner_d, h = thickness + 1, center = true);
    }
}
```

### Creating Fillets

```openscad
// 2D fillet (quarter circle)
module fillet_2d(r) {
    difference() {
        square(r);
        translate([r, r]) circle(r);
    }
}

// 3D fillet (extruded quarter circle)
module fillet_3d(r, length) {
    linear_extrude(length) fillet_2d(r);
}
```

### Creating Chamfers

```openscad
// 2D chamfer
module chamfer_2d(size) {
    polygon([[0, 0], [size, 0], [0, size]]);
}

// 3D chamfer
module chamfer_3d(size, length) {
    linear_extrude(length) chamfer_2d(size);
}
```

### Parametric Mounting Holes

```openscad
module mounting_holes(positions, hole_d, depth) {
    for (pos = positions) {
        translate(pos)
            cylinder(d = hole_d, h = depth + 1, center = true);
    }
}

// Usage
mounting_holes(
    positions = [[5, 5], [25, 5], [5, 15], [25, 15]],
    hole_d = 3,
    depth = 5
);
```

### Creating Labels

```openscad
module label(text_str, size = 5, depth = 0.5) {
    linear_extrude(depth)
        text(text_str, size = size, font = "Liberation Sans:style=Bold",
             halign = "center", valign = "center");
}

// Emboss label on surface
module emboss_label(text_str, size = 5) {
    difference() {
        children();
        translate([0, 0, -0.1])
            label(text_str, size, 1);
    }
}
```

---

## Pitfalls and Gotchas

### Variable Immutability

```openscad
// WRONG: cannot reassign
x = 5;
x = 10;  // ERROR: variable already defined

// RIGHT: use different scope or name
x = 5;
module use_x() {
    local_x = 10;  // different scope
}
```

### For Loop is Not Imperative

```openscad
// WRONG: thinking of for as imperative
for (i = [0:10]) {
    if (i == 5) break;  // ERROR: no break
}

// RIGHT: use list comprehension with filter
result = [for (i = [0:10]) if (i < 5) i];
```

### String Concatenation

```openscad
// WRONG: + operator on strings
s = "Hello" + " World";  // may not work in all versions

// RIGHT: use str()
s = str("Hello", " ", "World");
```

### Trigonometric Functions Use Degrees

```openscad
// WRONG: assuming radians
x = cos(PI/4);  // This is cos(45°) ≈ 0.707, not cos(π/4 radians)

// RIGHT: use degrees directly
x = cos(45);    // 0.707
x = cos(PI/4 * 180/PI);  // Convert radians to degrees
```

### Negative Index

```openscad
v = [1, 2, 3, 4, 5];
v[-1];  // Returns 5 (last element)
v[-2];  // Returns 4 (second to last)
```

### List vs Scalar

```openscad
// len() on a number returns number of digits
len(123);     // 3
len(1000);    // 4

// len() on a string returns character count
len("abc");   // 3
```

### Empty List Operations

```openscad
v = [];
len(v);       // 0
v[0];         // undef
concat(v, [1]); // [1]
```

---

## Customizer Integration

### Customizer Variables

```openscad
// Variables at global scope appear in Customizer
// Use comments to add descriptions and constraints

/* [General] */
width = 20;     // [10:100]
height = 10;    // [5:50]
depth = 5;      // [1:20]

/* [Options] */
add_lid = true; // [true, false]
color_theme = "red"; // [red, green, blue]

/* [Advanced] */
wall = 2;       // [0.5:0.5:10]
hole_d = 3;     // [1:0.5:10]
```

### Customizer Dropdowns

```openscad
// Dropdown for part type
part_type = "bracket"; // [bracket, housing, cover]

// Dropdown for size
size = "medium"; // [small, medium, large]
```

### Customizer Sliders

```openscad
// Slider with range and step
angle = 45; // [0:5:180]
radius = 10; // [1:0.5:50]
```

### Customizer Groups

```openscad
/* [Dimensions] */
width = 20;
height = 10;

/* [Features] */
add_holes = true;
add_lip = false;

/* [Hidden] */
// Variables in [Hidden] group don't appear in Customizer
$fn = 32;
```

---

## Export Workflows

### STL Export

```openscad
// Design for 3D printing
// - No intersecting surfaces
// - Manifold (watertight) geometry
// - Appropriate wall thickness (≥ 0.8mm for FDM)
// - Consider print orientation

module printable_part() {
    // Ensure geometry is manifold
    difference() {
        cube([20, 20, 10]);
        translate([2, 2, 2])
            cube([16, 16, 9]);  // open top for printing
    }
}
```

### DXF Export (Laser Cutting)

```openscad
// 2D profile for laser cutting
// - All geometry in XY plane
// - No overlapping lines
// - Appropriate kerf compensation

module laser_cut_panel() {
    difference() {
        square([100, 50]);
        // Mounting holes
        translate([5, 5]) circle(d = 3);
        translate([95, 5]) circle(d = 3);
        translate([5, 45]) circle(d = 3);
        translate([95, 45]) circle(d = 3);
    }
}
```

### Multi-Part Export

```openscad
// Export each part separately
// Use the ! modifier to isolate parts

// Part 1: uncomment to export
!bracket();

// Part 2: uncomment to export
// !housing();

// Part 3: uncomment to export
// !cover();