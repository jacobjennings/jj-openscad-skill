# OpenSCAD Advanced Features

Deep dive into list comprehensions, modules, children system, function literals, recursion, special variables, and other advanced language features.

## Table of Contents

- [List Comprehensions](#list-comprehensions)
- [User-Defined Modules](#user-defined-modules)
- [Module Children System](#module-children-system)
- [Function Literals](#function-literals)
- [Recursion](#recursion)
- [Special Variables](#special-variables)
- [Other Language Features](#other-language-features)
- [Modifier Characters](#modifier-characters)
- [Type Test Functions](#type-test-functions)
- [Advanced Tricks](#advanced-tricks)

---

## List Comprehensions

List comprehensions in OpenSCAD follow the mathematical "set builder" notation, producing vectors from source ranges or lists.

### Basic Generation

```openscad
// Simple range
squares = [for (i = [0:10]) i * i];     // [0, 1, 4, 9, 16, ..., 100]

// With step
even = [for (i = [0:2:20]) i];          // [0, 2, 4, ..., 20]

// From list
xs = [1, 3, 7];
doubles = [for (x = xs) x * 2];         // [2, 6, 14]
```

### Conditional Filtering

```openscad
// if filter
evens = [for (i = [0:20]) if (i % 2 == 0) i];   // [0, 2, 4, ..., 20]

// if/else
signs = [for (i = [-5:5]) if (i < 0) -1 else if (i > 0) 1 else 0];
// [-1, -1, -1, -1, -1, 0, 1, 1, 1, 1, 1]
```

### Let Bindings

```openscad
[for (i = [0:10]) let (j = i * 2) j + 1];   // [1, 3, 5, ..., 21]

// Multiple let bindings
[for (i = [0:10])
    let (x = i * 2, y = x + 1)
    y];
```

### Flattening with `each`

```openscad
// Flatten a list of lists
matrix = [[1, 2], [3, 4], [5, 6]];
flat = [for (row = matrix) each row];   // [1, 2, 3, 4, 5, 6]

// Flatten with transform
scaled = [for (row = matrix) each [for (x = row) x * 2]];
// [2, 4, 6, 8, 10, 12]
```

### Nested Comprehensions

```openscad
// Product (all combinations)
grid = [for (x = [0:2]) for (y = [0:2]) [x, y]];
// [[0,0], [0,1], [0,2], [1,0], [1,1], [1,2], [2,0], [2,1], [2,2]]

// With filtering
diagonal = [for (x = [0:2]) for (y = [0:2]) if (x == y) [x, y]];
```

### Index Enumerations

```openscad
// Enumerate with index
chars = ["a", "b", "c"];
indexed = [for (i = [0:len(chars)-1]) [i, chars[i]]];
// [[0, "a"], [1, "b"], [2, "c"]]
```

### Filtering Non-undef

```openscad
// Remove undef values from a list
function filter_undef(list) = [for (x = list) if (!is_undef(x)) x];
filter_undef([1, undef, 3, undef, 5]);    // [1, 3, 5]
```

### Optional Comma in lists

OpenSCAD allows trailing commas in lists:
```openscad
list = [
    1,
    2,
    3,    // trailing comma OK
];
```

---

## User-Defined Modules

### Module Parameters

```openscad
module spacer(id, od, h) {
    cylinder(d = id, h = h + 2);              // body
}
spacer(id = 5, od = 10, h = 3);

// Named parameters (recommended)
module bracket(
    width = 20,
    depth = 10,
    wall = 2,
    hole_d = 3
) {
    difference() {
        cube([width, depth, wall]);
        translate([width/2, depth/2, -1])
            cylinder(d = hole_d, h = wall + 2);
    }
}
```

### Parameter Validation with assert

```openscad
module hole(r) {
    assert(is_num(r), "Radius must be a number");
    assert(r > 0, "Radius must be positive");
    cylinder(r = r, h = 100, center = true);
}
```

### Conditional Geometry

```openscad
module part_with_option(add_lip = true) {
    union() {
        cube([20, 20, 5]);
        if (add_lip) {
            translate([0, 0, 5])
                cube([20, 20, 2]);
        }
    }
}
```

---

## Module Children System

### Basic Children

```openscad
module add_base() {
    translate([0, 0, -2])
        linear_extrude(2)
            hull()
                projection()
                    children();
}

add_base() {
    cube([10, 10, 5], center = true);
}
```

### Children with Indexing

```openscad
module distribute(spacing = 10) {
    for (i = [0:$children-1])
        translate([i * spacing, 0, 0])
            children(i);
}

// Usage
distribute(15) {
    cube(5, center = true);        // index 0
    sphere(3);                      // index 1
    cylinder(r = 2, h = 4);       // index 2
}
```

### Children with Conditional Logic

```openscad
module smart_assembly() {
    if ($children > 0) {
        children();
    }
    if ($children > 1) {
        // Add connectors between children
        for (i = [0:$children-2]) {
            // Connector logic here
        }
    }
}
```

### Children with Layout

```openscad
module linear_array(n, spacing = 10) {
    for (i = [0:n-1])
        translate([i * spacing, 0, 0])
            children(i % $children);
}

// Reuse children cyclically
linear_array(6, 8) {
    cube(4, center = true);
    sphere(2);
    cylinder(r = 2, h = 4);
}
// Creates 6 objects: cube, sphere, cyl, cube, sphere, cyl
```

### Multiple Children in Tree

```openscad
// Children form a tree; each branch is available
module layout_grid(cols = 3) {
    for (i = [0:$children-1]) {
        col = i % cols;
        row = floor(i / cols);
        translate([col * 10, row * 10, 0])
            children(i);
    }
}
```

### Customizer Compatibility

```openscad
// Parameters defined at global scope show up in the Customizer GUI
// Customizer = the Thingiverse-like parameter panel
hole_d = 5;          // customizable
part_w = 20;         // customizable

module part() {
    difference() {
        cube([part_w, part_w, 5]);
        cylinder(d = hole_d, h = 6, center = true);
    }
}

// In the Customizer, users can drag sliders for hole_d and part_w
```

---

## Function Literals

Function literals (lambda functions) were added in OpenSCAD 2021.01.

### Basic Syntax

```openscad
// Function literal assigned to variable
double = function(x) 2 * x;
result = double(5);     // 10

// Multi-parameter
add = function(a, b) a + b;

// Higher-order
compose = function(f, g, x) f(g(x));

// Recursive function literal (requires version 2021.01+)
factorial = function(n) (n <= 1) ? 1 : n * factorial(n - 1);
```

### Passing Functions as Arguments

```openscad
function map(f, lst) = [for (x = lst) f(x)];
function filter(pred, lst) = [for (x = lst) if (pred(x)) x];
function reduce(f, lst, initial) = len(lst) == 0 ? initial : reduce(f, [for (i = [1:len(lst)-1]) lst[i]], f(initial, lst[0]));

// Usage
doubles = map(function(x) x * 2, [1, 2, 3, 4, 5]);    // [2, 4, 6, 8, 10]
evens = filter(function(x) x % 2 == 0, [1, 2, 3, 4, 5]); // [2, 4]
sum = reduce(function(a, b) a + b, [1, 2, 3, 4, 5], 0);   // 15
```

### Closures

```openscad
// Function factories (closure-like behavior)
function make_adder(n) = function(x) x + n;
add5 = make_adder(5);
add10 = make_adder(10);
echo(add5(3));    // 8
echo(add10(3));   // 13
```

### Function Literals in Modules

```openscad
module apply_curve(f, range) {
    for (t = range) {
        pos = f(t);
        translate(pos) sphere(1);
    }
}

// Parametric helix
apply_curve(function(t) [cos(t) * 10, sin(t) * 10, t], [0:10:360]);
```

---

## Recursion

OpenSCAD uses recursion for iteration in functional contexts.

### Tail Recursion (List Accumulation)

```openscad
// Sum a list
function sum(list, acc = 0, i = 0) =
    (i >= len(list)) ? acc : sum(list, acc + list[i], i + 1);

// Recursive range generation
function range(start, end, step = 1, acc = []) =
    (start > end) ? acc : range(start + step, end, step, concat(acc, [start]));
```

### Tree Recursion

```openscad
// Recursive tree
module recursive_tree(length, depth) {
    if (depth > 0) {
        cylinder(h = length, d = length/5);
        translate([0, 0, length]) {
            rotate([0, 0, 30]) recursive_tree(length * 0.7, depth - 1);
            rotate([0, 0, -30]) recursive_tree(length * 0.7, depth - 1);
        }
    }
}
```

### Fibonacci Sequence

```openscad
function fibonacci(n, a = 0, b = 1) =
    (n <= 0) ? [a] : concat([a], fibonacci(n - 1, b, a + b));

// Fibonacci spiral
module fib_spiral(n, scale = 1) {
    seq = fibonacci(n);
    for (i = [0:len(seq)-1]) {
        translate([0, 0, i * 0.5])
            scale(scale)
                rotate([90, 0, 0])
                    linear_extrude(0.2)
                        square(seq[i]);
    }
}
```

### Menger Sponge (Recursive Fractal)

```openscad
module menger_sponge(size, n) {
    if (n == 0) {
        cube(size, center = true);
    } else {
        ns = size / 3;
        for (x = [-1:1], y = [-1:1], z = [-1:1]) {
            if (abs(x) + abs(y) + abs(z) <= 1) {
                translate([x*ns, y*ns, z*ns])
                    menger_sponge(ns, n - 1);
            }
        }
    }
}
```

---

## Special Variables

### `$fa`, `$fs`, `$fn` — Resolution Control

```openscad
// Global setting
$fa = 5;       // minimum angle 5°
$fs = 0.5;     // segment size 0.5mm

// Per-object override (recommended)
sphere(r = 10, $fn = 100);
cylinder(r = 2, h = 10, $fn = 30);

// Adaptive resolution
precision =
    ($preview)
        ? ($fn = 32, $fa = 12, $fs = 2)    // fast preview
        : ($fn = 0, $fa = 2, $fs = 0.2);    // high quality render
```

### `$t` — Animation

```openscad
// Simple rotation
rotate([0, 0, $t * 360]) cube(10);

// Oscillation
translate([0, 0, sin($t * 360) * 10]) sphere(5);

// Multi-step animation
step = floor($t * 4);   // 4 steps: 0, 1, 2, 3
```

### `$preview` — Preview vs Render

```openscad
if ($preview) {
    // Fast preview geometry
    cube(10);
} else {
    // Detailed render geometry
    cube(10, $fn = 100);
}
```

### `$vpr`, `$vpt`, `$vpd`, `$vpf` — Viewport

```openscad
// Billboarding: text always faces camera
rotate($vpr) text("Front");

// Position relative to viewport center
translate($vpt) translate([0, 0, $vpd - 50]) text("Behind camera");
```

### `$children` — Children Count

See [Module Children System](#module-children-system).

---

## Other Language Features

### echo

```openscad
echo("Debug: x = ", x);
echo("List: ", [1, 2, 3]);
echo("Version: ", version());
```

### assert

```openscad
assert(width > 0, "width must be positive");
assert(is_num(radius), "radius must be a number");
assert(!is_undef(z_offset), "z_offset required");

// Multiple assertions
function validate_params(w, h, d) = [
    assert(w > 0, "width > 0"),
    assert(h > 0, "height > 0"),
    assert(d > 0, "depth > 0"),
    [w, h, d]
];
```

### render

```openscad
// Force geometry to be fully rendered (not previewed)
render(convexity = 4) {
    difference() {
        sphere(10);
        cube([20, 20, 20], center = true);
    }
}
```

### Parent Module

```openscad
module inner() {
    echo(parent_module(0));    // name of calling module
}

module outer() {
    inner();
}
outer();   // echoes "outer"
```

### Assign (Deprecated)

```openscad
// DEPRECATED: Use let() instead
assign(x = 5, y = 10) {
    // x and y scoped to this block
    cube([x, y, 1]);
}
```

---

## Modifier Characters

Modifier characters are single-character prefixes on object statements.

| Char | Name | Effect |
|------|------|--------|
| `*` | Disable | Object is not rendered |
| `!` | Root | Only this object and its subtree rendered |
| `#` | Debug | Highlight with red transparency |
| `%` | Background | Render as transparent ghost |

```openscad
*cube(10);        // disabled
!sphere(5);       // show only this
#cylinder(r=3);   // debug highlight
%cone(r=5);       // background ghost
```

**Important:** Modifiers apply to the entire statement, including children:
```openscad
!union() {
    cube(10);
    sphere(5);      // both rendered (only ! takes effect)
}
```

---

## Type Test Functions

| Function | Returns true when |
|----------|-----------------|
| `is_undef(x)` | `x` is `undef` |
| `is_bool(x)` | `x` is `true` or `false` |
| `is_num(x)` | `x` is a number |
| `is_string(x)` | `x` is a string |
| `is_list(x)` | `x` is a list |
| `is_function(x)` | `x` is a function literal |

```openscad
function safe_divide(a, b) =
    assert(is_num(a), "a must be a number")
    assert(is_num(b), "b must be a number")
    assert(b != 0, "b cannot be zero")
    a / b;
```

---

## Advanced Tricks

### Building Lists Dynamically

```openscad
// Build a list from recursive function
function repeat(value, n, acc = []) =
    n <= 0 ? acc : repeat(value, n - 1, concat(acc, [value]));

function range(start, end, acc = []) =
    start > end ? acc : range(start + 1, end, concat(acc, [start]));
```

### Vector Math Helpers

```openscad
function sum(list) = len(list) == 0 ? 0 : list[0] + sum([for (i = [1:len(list)-1]) list[i]]);
function dot(a, b) = sum([for (i = [0:min(len(a), len(b))-1]) a[i] * b[i]]);
function mag(v) = sqrt(sum([for (x = v) x*x]));
function normalize(v) = let (m = mag(v)) [for (x = v) x / m];
function sub(a, b) = [for (i = [0:min(len(a), len(b))-1]) a[i] - b[i]];
```

### State Machine Pattern

```openscad
// Emboss text on a surface using projection
module emboss_text(text_str, size=5) {
    difference() {
        children();        // original surface
        translate([0, 0, -0.5])
            linear_extrude(1)
                mirror([1, 0, 0])
                    text(text_str, size=size, halign="center");
    }
}

// Usage: emboss "Hello" onto a cube
emboss_text("Hello") cube([30, 10, 2]);
```

### Copy-on-Write Semantics

OpenSCAD variables are immutable (functionally). The equivalent of modifying a list is creating a new one:

```openscad
// "Replace" an element (create new list)
function set_at(list, i, value) =
    [for (j = [0:len(list)-1]) (j == i) ? value : list[j]];

// "Append" (create new list)
appended = concat(original, [new_value]);
```

### Lazy Evaluation Pattern

```openscad
// OpenSCAD evaluates lazily in conditionals
function safe_index(list, i) =
    (i >= 0 && i < len(list)) ? list[i] : undef;
```

### Currying / Partial Application

```openscad
// Function that returns another function
function scale_by(s) = function(x, y) [x * s, y * s];
double = scale_by(2);
echo(double(3, 4));  // [6, 8]
```

### Pipeline Pattern

```openscad
// Chain list operations
data = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
result =
    [for (x = data) if (x % 2 == 0) x];   // filter evens: [2,4,6,8,10]
result =
    [for (x = [for (x = data) if (x % 2 == 0) x]) x * x]; // then square: [4,16,36,64,100]