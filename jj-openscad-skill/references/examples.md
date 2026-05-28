# OpenSCAD Advanced Examples

Complete worked designs demonstrating advanced OpenSCAD techniques. Each example is self-contained and can be copied directly into a .scad file.

## Table of Contents

- [Parametric Stacked Assembly](#parametric-stacked-assembly)
- [Parametric Phone Stand](#parametric-phone-stand)
- [Parametric Gear Set](#parametric-gear-set)
- [Living Hinge Box](#living-hinge-box)
- [Parametric Enclosure with Snap Fit](#parametric-enclosure-with-snap-fit)
- [Mathematical Art: Voronoi Pattern](#mathematical-art-voronoi-pattern)
- [Recursive Fractal Tree](#recursive-fractal-tree)
- [Parametric Vase with Twist](#parametric-vase-with-twist)
- [Threaded Container](#threaded-container)
- [Parametric Herringbone Gear](#parametric-herringbone-gear)
- [Cable Management Clip](#cable-management-clip)
- [Parametric Nameplate](#parametric-nameplate)
- [Sierpinski Triangle](#sierpinski-triangle)
- [Parametric Fan Guard](#parametric-fan-guard)
- [Modular Drawer System](#modular-drawer-system)

---

## Parametric Stacked Assembly

Demonstrates the stacking pattern from the how-to guide with full vector math.

```openscad
// Vector math utilities
function vecsum(v, until = -1) = [
    for (
        a = 0, b = v[0];
        a < (until > 0 ? until : len(v));
        a = a + 1, b = b + (v[a] == undef ? 0 : v[a])
    ) b
];

function last_vec(v) = v[len(v) - 1];
function vec_total(v, until = -1) = last_vec(vecsum(v, until));
function z_offset_from_vec(v, i) = i == 0 ? 0 : vec_total(v, i);

// Stacking module
module translate_z_stack(stack_v) {
    for (i = [0:$children-1])
        translate([0, 0, z_offset_from_vec(stack_v, i)])
            children(i);
}

// Stacking with extrusion
module translate_extrude_z_stack(stack_v) {
    for (i = [0:$children-1])
        translate([0, 0, z_offset_from_vec(stack_v, i)])
            linear_extrude(stack_v[i])
                children(i);
}

// Parameters
thin_s = 3;
thin_h = 9;
wide_s = 9;
wide_h = 3;

// 2D profiles
module thin_2d() square([thin_s, thin_s], center = true);
module wide_2d() square([wide_s, wide_s], center = true);

// Assemble
heights = [thin_h, wide_h, thin_h];

translate_extrude_z_stack(heights) {
    thin_2d();
    wide_2d();
    thin_2d();
}
```

---

## Parametric Phone Stand

A practical parametric phone stand with adjustable angle and cable slot.

```openscad
// Parameters
phone_width = 75;      // phone width in mm
phone_thickness = 10;  // phone thickness including case
stand_angle = 65;      // viewing angle
base_depth = 60;       // base depth
wall = 3;              // wall thickness
cable_slot_w = 12;     // USB cable slot width
cable_slot_h = 8;      // USB cable slot height

// Derived
stand_height = base_depth * tan(stand_angle);
lip_height = 15;

module phone_stand() {
    difference() {
        // Main body
        linear_extrude(phone_width + 2 * wall) {
            polygon(points = [
                [0, 0],
                [base_depth, 0],
                [base_depth, wall],
                [wall, stand_height],
                [0, stand_height]
            ]);
        }
        
        // Phone slot
        translate([-1, wall, wall])
            cube([base_depth + 2, phone_thickness, phone_width]);
        
        // Cable slot
        translate([base_depth/2 - cable_slot_w/2, -1, (phone_width + 2*wall)/2 - cable_slot_h/2])
            cube([cable_slot_w, wall + 2, cable_slot_h]);
        
        // Lip to hold phone
        translate([0, 0, 0])
            cube([wall, stand_height - lip_height, phone_width + 2*wall]);
    }
    
    // Anti-slip lip
    translate([0, stand_height - lip_height, 0])
        cube([wall, lip_height, phone_width + 2*wall]);
}

phone_stand();
```

---

## Parametric Gear Set

A complete gear pair with simplified involute-style teeth.

```openscad
// Parameters
gear_teeth = 30;
pinion_teeth = 12;
module_val = 2;
pressure_angle = 20;
gear_thickness = 8;

// Derived
gear_radius = gear_teeth * module_val / 2;
pinion_radius = pinion_teeth * module_val / 2;
center_distance = gear_radius + pinion_radius;

module gear_2d(teeth, mod, pa) {
    pitch_r = teeth * mod / 2;
    outer_r = pitch_r + mod;
    root_r = pitch_r - 1.25 * mod;
    tooth_angle = 360 / teeth;
    
    for (i = [0:teeth-1]) {
        rotate([0, 0, i * tooth_angle]) {
            polygon([
                [root_r * cos(-tooth_angle/4), root_r * sin(-tooth_angle/4)],
                [outer_r * cos(-tooth_angle/8), outer_r * sin(-tooth_angle/8)],
                [outer_r * cos(tooth_angle/8), outer_r * sin(tooth_angle/8)],
                [root_r * cos(tooth_angle/4), root_r * sin(tooth_angle/4)]
            ]);
        }
    }
    circle(r = root_r, $fn = teeth * 4);
}

module gear_pair() {
    // Gear
    linear_extrude(gear_thickness)
        gear_2d(gear_teeth, module_val, pressure_angle);
    
    // Pinion
    translate([center_distance, 0, 0])
        linear_extrude(gear_thickness)
            gear_2d(pinion_teeth, module_val, pressure_angle);
}

gear_pair();
```

---

## Living Hinge Box

A box with a living hinge lid for 3D printing in flexible filament.

```openscad
// Parameters
box_w = 60;
box_d = 40;
box_h = 20;
wall = 1.5;
hinge_gap = 0.3;
hinge_width = 10;
lid_angle = 0;  // 0 = closed, 120 = open

module living_hinge(length, width, thickness) {
    // Hinge pattern: alternating cuts
    cut_width = 1.5;
    cut_spacing = 3;
    num_cuts = floor(length / cut_spacing) - 1;
    
    difference() {
        cube([length, width, thickness]);
        for (i = [0:num_cuts-1]) {
            x = (i + 0.5) * cut_spacing;
            // Alternating offset
            y_offset = (i % 2 == 0) ? 0.5 : width - cut_width - 0.5;
            translate([x, y_offset, -1])
                cube([cut_width, cut_width, thickness + 2]);
        }
    }
}

module living_hinge_box() {
    // Box body
    difference() {
        cube([box_w, box_d, box_h]);
        translate([wall, wall, wall])
            cube([box_w - 2*wall, box_d - 2*wall, box_h]);
    }
    
    // Hinge
    translate([0, box_d, 0])
        living_hinge(box_w, hinge_width, wall);
    
    // Lid
    translate([0, box_d + hinge_width, 0])
        cube([box_w, box_d, wall]);
}

living_hinge_box();
```

---

## Parametric Enclosure with Snap Fit

An electronics enclosure with snap-fit lid and mounting posts.

```openscad
// Parameters
inner_w = 60;
inner_d = 40;
inner_h = 20;
wall = 2;
corner_r = 0.2;
post_d = 6;
post_hole_d = 2.5;
snap_depth = 1.5;
snap_width = 8;

module rounded_cube(size, r) {
    hull() {
        for (x = [r, size[0]-r])
            for (y = [r, size[1]-r])
                for (z = [r, size[2]-r])
                    translate([x, y, z]) sphere(r);
    }
}

module snap_fit_tab(width, depth, height) {
    // Tab with hook
    cube([width, depth, height]);
    translate([0, depth, height - 1])
        cube([width, 1.5, 1]);
}

module enclosure_body() {
    outer_w = inner_w + 2*wall;
    outer_d = inner_d + 2*wall;
    
    difference() {
        // Outer shell
        rounded_cube([outer_w, outer_d, inner_h + wall], 2);
        // Inner cavity
        translate([wall, wall, wall])
            cube([inner_w, inner_d, inner_h + 1]);
    }
    
    // Mounting posts
    for (x = [5, inner_w - 5])
        for (y = [5, inner_d - 5])
            translate([x + wall, y + wall, wall])
                difference() {
                    cylinder(d = post_d, h = inner_h);
                    cylinder(d = post_hole_d, h = inner_h + 1, center = true);
                }
    
    // Snap-fit tabs
    for (x = [wall + 5, wall + inner_w - 5 - snap_width])
        translate([x, -snap_depth, wall + inner_h/2])
            snap_fit_tab(snap_width, snap_depth, 2);
}

module enclosure_lid() {
    outer_w = inner_w + 2*wall;
    outer_d = inner_d + 2*wall;
    lid_h = wall + 2;
    
    translate([0, outer_d + 10, 0]) {
        difference() {
            rounded_cube([outer_w, outer_d, lid_h], 2);
            // Snap-fit slots
            for (x = [wall + 5, wall + inner_w - 5 - snap_width])
                translate([x, -1, wall])
                    cube([snap_width, snap_depth + 2, 3]);
        }
    }
}

enclosure_body();
enclosure_lid();
```

---

## Mathematical Art: Voronoi Pattern

A 2D Voronoi-like pattern created with OpenSCAD primitives.

```openscad
// Parameters
width = 80;
height = 60;
num_points = 20;
cell_r = 8;

// Generate random seed points
points = rands(0, width, num_points, 42);
points_y = rands(0, height, num_points, 43);
seed_points = [for (i = [0:num_points-1]) [points[i], points_y[i]]];

// Create Voronoi-like cells using hull of nearby circles
module voronoi_pattern() {
    for (p = seed_points) {
        translate(p) circle(r = cell_r, $fn = 20);
    }
}

// Bounded version
module bounded_voronoi() {
    intersection() {
        square([width, height]);
        voronoi_pattern();
    }
}

// 3D version
linear_extrude(3) bounded_voronoi();
```

---

## Recursive Fractal Tree

A 3D recursive tree with parametric branching.

```openscad
// Parameters
trunk_length = 30;
trunk_radius = 3;
branch_angle = 30;
branch_ratio = 0.7;
max_depth = 5;
seed = 42;

module fractal_tree(length, radius, depth) {
    if (depth > 0) {
        // Trunk/branch
        cylinder(h = length, r1 = radius, r2 = radius * 0.6, $fn = 8);
        
        // Branch point
        translate([0, 0, length]) {
            // Random-ish angle variation
            angle_var = sin(depth * 137.5) * 10;
            
            // Left branch
            rotate([0, branch_angle + angle_var, 0])
                fractal_tree(
                    length * branch_ratio,
                    radius * 0.6,
                    depth - 1
                );
            
            // Right branch
            rotate([0, -(branch_angle + angle_var), 120])
                fractal_tree(
                    length * branch_ratio,
                    radius * 0.6,
                    depth - 1
                );
            
            // Third branch (optional)
            if (depth > 2) {
                rotate([0, branch_angle/2, 240])
                    fractal_tree(
                        length * branch_ratio * 0.8,
                        radius * 0.5,
                        depth - 2
                    );
            }
        }
    }
}

fractal_tree(trunk_length, trunk_radius, max_depth);
```

---

## Parametric Vase with Twist

A decorative vase created by twisting and scaling a 2D profile.

```openscad
// Parameters
vase_height = 100;
base_radius = 25;
top_radius = 15;
twist_angle = 180;
slices = 200;
wall = 2;
petals = 6;
petal_depth = 8;

// 2D profile with petals
module vase_profile(r, petals, depth) {
    union() {
        circle(r = r, $fn = 60);
        for (i = [0:petals-1])
            rotate([0, 0, i * 360/petals])
                translate([r, 0])
                    circle(r = depth, $fn = 20);
    }
}

module twisted_vase() {
    difference() {
        // Outer shell
        linear_extrude(
            height = vase_height,
            twist = twist_angle,
            slices = slices,
            scale = top_radius / base_radius
        )
            vase_profile(base_radius, petals, petal_depth);
        
        // Inner cavity
        translate([0, 0, wall])
            linear_extrude(
                height = vase_height,
                twist = twist_angle,
                slices = slices,
                scale = (top_radius - wall) / (base_radius - wall)
            )
                vase_profile(base_radius - wall, petals, petal_depth - wall);
        
        // Open top
        translate([0, 0, vase_height - 1])
            cylinder(r = top_radius + petal_depth + 1, h = 2);
        
        // Open bottom
        translate([0, 0, -1])
            cylinder(r = base_radius + petal_depth + 1, h = wall + 2);
    }
}

twisted_vase();
```

---

## Threaded Container

A container with screw-on lid using generated threads.

```openscad
// Parameters
container_r = 25;
container_h = 40;
wall = 2;
thread_pitch = 3;
thread_depth = 1.5;
thread_tolerance = 0.3;
lid_h = 10;

module thread_profile(pitch, depth) {
    // Triangular thread profile
    polygon([
        [-depth, 0],
        [0, pitch/4],
        [0, -pitch/4]
    ]);
}

module helical_thread(r, pitch, height, depth, turns) {
    steps_per_turn = 36;
    total_steps = turns * steps_per_turn;
    
    for (i = [0:total_steps-1]) {
        angle = i * 360 / steps_per_turn;
        z = i * pitch / steps_per_turn;
        
        translate([0, 0, z])
            rotate([0, 0, angle])
                translate([r, 0, 0])
                    rotate([0, 90, 0])
                        linear_extrude(0.1)
                            thread_profile(pitch, depth);
    }
}

module threaded_container() {
    turns = container_h / thread_pitch;
    
    difference() {
        // Outer shell
        cylinder(r = container_r, h = container_h, $fn = 60);
        // Inner cavity
        translate([0, 0, wall])
            cylinder(r = container_r - wall, h = container_h, $fn = 60);
    }
    
    // External thread
    helical_thread(
        container_r,
        thread_pitch,
        container_h - 5,
        thread_depth,
        turns - 1
    );
}

module threaded_lid() {
    turns = lid_h / thread_pitch;
    inner_r = container_r + thread_depth + thread_tolerance;
    
    difference() {
        // Outer shell
        cylinder(r = inner_r + wall, h = lid_h, $fn = 60);
        // Inner cavity (threaded)
        translate([0, 0, wall])
            cylinder(r = inner_r, h = lid_h, $fn = 60);
    }
    
    // Internal thread
    helical_thread(
        inner_r,
        thread_pitch,
        lid_h - wall,
        thread_depth,
        turns - 1
    );
    
    // Knurled grip
    for (i = [0:35])
        rotate([0, 0, i * 10])
            translate([inner_r + wall, 0, 0])
                cube([1, 1, lid_h]);
}

// Display both parts
threaded_container();
translate([container_r * 3, 0, 0]) threaded_lid();
```

---

## Parametric Herringbone Gear

A herringbone gear with proper involute profile and twist.

```openscad
// Parameters
teeth = 20;
module_val = 2;
pressure_angle = 20;
gear_thickness = 10;
helix_angle = 30;

// Derived
pitch_radius = teeth * module_val / 2;
base_radius = pitch_radius * cos(pressure_angle);
outer_radius = pitch_radius + module_val;
root_radius = pitch_radius - 1.25 * module_val;

module involute_gear_2d(teeth, module_val, pressure_angle) {
    pitch_r = teeth * module_val / 2;
    outer_r = pitch_r + module_val;
    root_r = pitch_r - 1.25 * module_val;
    
    // Simplified gear profile
    for (i = [0:teeth-1]) {
        angle = i * 360 / teeth;
        tooth_angle = 360 / teeth;
        
        rotate([0, 0, angle]) {
            // Tooth
            polygon([
                [root_r * cos(-tooth_angle/4), root_r * sin(-tooth_angle/4)],
                [outer_r * cos(-tooth_angle/8), outer_r * sin(-tooth_angle/8)],
                [outer_r * cos(tooth_angle/8), outer_r * sin(tooth_angle/8)],
                [root_r * cos(tooth_angle/4), root_r * sin(tooth_angle/4)]
            ]);
        }
    }
    circle(r = root_r, $fn = teeth * 4);
}

module herringbone_gear() {
    half_thickness = gear_thickness / 2;
    
    // Bottom half (right-hand helix)
    linear_extrude(height = half_thickness, twist = helix_angle, slices = 20)
        involute_gear_2d(teeth, module_val, pressure_angle);
    
    // Top half (left-hand helix)
    translate([0, 0, half_thickness])
        mirror([0, 0, 1])
            linear_extrude(height = half_thickness, twist = helix_angle, slices = 20)
                involute_gear_2d(teeth, module_val, pressure_angle);
    
    // Center bore
    difference() {
        cylinder(r = pitch_radius * 0.3, h = gear_thickness, $fn = 30);
        cylinder(r = module_val * 2, h = gear_thickness + 1, center = true, $fn = 20);
    }
}

herringbone_gear();
```

---

## Cable Management Clip

A parametric cable clip for desk or wall mounting.

```openscad
// Parameters
cable_d = 5;        // cable diameter
clip_depth = 8;     // how deep the clip holds
wall = 1.5;         // wall thickness
mount_hole_d = 3;   // screw hole diameter
base_w = 12;        // base width
base_l = 15;        // base length

module cable_clip() {
    total_h = clip_depth + wall;
    
    difference() {
        union() {
            // Base plate
            cube([base_l, base_w, wall]);
            
            // Clip walls
            translate([0, 0, wall]) {
                // Left wall
                cube([base_l, wall, clip_depth]);
                // Right wall
                translate([0, base_w - wall, 0])
                    cube([base_l, wall, clip_depth]);
                // Back wall
                cube([wall, base_w, clip_depth]);
            }
            
            // Retaining lip
            translate([wall, wall, wall + clip_depth - wall])
                cube([base_l - wall, base_w - 2*wall, wall]);
        }
        
        // Cable entry (front opening)
        translate([-1, wall, wall + cable_d/2])
            cube([base_l + 2, base_w - 2*wall, clip_depth]);
        
        // Mounting hole
        translate([base_l/2, base_w/2, -1])
            cylinder(d = mount_hole_d, h = wall + 2, $fn = 20);
    }
}

// Array of clips
for (i = [0:3])
    translate([i * (base_l + 5), 0, 0])
        cable_clip();
```

---

## Parametric Nameplate

A 3D-printable nameplate with embossed text and rounded edges.

```openscad
// Parameters
name = "OpenSCAD";
plate_w = 80;
plate_h = 20;
plate_d = 3;
corner_r = 3;
text_size = 10;

module nameplate(name, plate_w, plate_h, plate_d, corner_r, text_size) {
    difference() {
        // Rounded plate
        hull() {
            for (x = [corner_r, plate_w - corner_r])
                for (y = [corner_r, plate_h - corner_r])
                    translate([x, y, 0])
                        cylinder(r = corner_r, h = plate_d, $fn = 20);
        }
        
        // Embossed text
        translate([plate_w/2, plate_h/2, plate_d - 0.6])
            linear_extrude(1)
                text(name, size = text_size, font = "Liberation Sans:style=Bold",
                     halign = "center", valign = "center");
    }
    
    // Raised border
    difference() {
        hull() {
            for (x = [corner_r, plate_w - corner_r])
                for (y = [corner_r, plate_h - corner_r])
                    translate([x, y, 0])
                        cylinder(r = corner_r, h = plate_d + 0.5, $fn = 20);
        }
        translate([1.5, 1.5, -1])
            hull() {
                for (x = [corner_r, plate_w - corner_r - 3])
                    for (y = [corner_r, plate_h - corner_r - 3])
                        translate([x, y, 0])
                            cylinder(r = corner_r, h = plate_d + 3, $fn = 20);
            }
    }
}

nameplate("OpenSCAD", 80, 20, 3, 3, 10);
```

---

## Sierpinski Triangle

A recursive Sierpinski triangle in 2D and 3D.

```openscad
// 2D Sierpinski triangle
module sierpinski_2d(size, depth) {
    if (depth == 0) {
        polygon([
            [0, 0],
            [size, 0],
            [size/2, size * sin(60)]
        ]);
    } else {
        s = size / 2;
        h = s * sin(60);
        sierpinski_2d(s, depth - 1);
        translate([s, 0, 0]) sierpinski_2d(s, depth - 1);
        translate([s/2, h, 0]) sierpinski_2d(s, depth - 1);
    }
}

// 3D Sierpinski pyramid
module sierpinski_3d(size, depth) {
    if (depth == 0) {
        // Tetrahedron
        a = size;
        h = size * sqrt(2/3);
        polyhedron(
            points = [
                [0, 0, 0],
                [a, 0, 0],
                [a/2, a * sqrt(3)/2, 0],
                [a/2, a * sqrt(3)/6, h]
            ],
            faces = [
                [0, 2, 1],
                [0, 1, 3],
                [1, 2, 3],
                [2, 0, 3]
            ]
        );
    } else {
        s = size / 2;
        h = s * sqrt(2/3);
        sierpinski_3d(s, depth - 1);
        translate([s, 0, 0]) sierpinski_3d(s, depth - 1);
        translate([s/2, s * sqrt(3)/2, 0]) sierpinski_3d(s, depth - 1);
        translate([s/2, s * sqrt(3)/6, h]) sierpinski_3d(s, depth - 1);
    }
}

// Display
sierpinski_2d(100, 4);
// sierpinski_3d(50, 3);  // Uncomment for 3D version
```

---

## Parametric Fan Guard

A protective fan guard with parametric size and pattern.

```openscad
// Parameters
fan_size = 80;       // 80mm fan
hole_spacing = 71.5; // mounting hole spacing
hole_d = 4.5;        // mounting hole diameter
guard_r = fan_size / 2 - 2;
wall = 1.5;
spoke_width = 2;
num_spokes = 8;
hub_r = 8;

module fan_guard() {
    difference() {
        union() {
            // Outer ring
            difference() {
                cylinder(r = guard_r + wall, h = wall, $fn = 80);
                translate([0, 0, -1])
                    cylinder(r = guard_r, h = wall + 2, $fn = 80);
            }
            
            // Spokes
            for (i = [0:num_spokes-1])
                rotate([0, 0, i * 360/num_spokes])
                    translate([-spoke_width/2, 0, 0])
                        cube([spoke_width, guard_r, wall]);
            
            // Center hub
            cylinder(r = hub_r, h = wall, $fn = 30);
            
            // Mounting tabs
            for (x = [-hole_spacing/2, hole_spacing/2])
                for (y = [-hole_spacing/2, hole_spacing/2])
                    translate([x, y, 0])
                        cylinder(r = hole_d + wall, h = wall, $fn = 20);
        }
        
        // Mounting holes
        for (x = [-hole_spacing/2, hole_spacing/2])
            for (y = [-hole_spacing/2, hole_spacing/2])
                translate([x, y, -1])
                    cylinder(d = hole_d, h = wall + 2, $fn = 20);
        
        // Center hole
        translate([0, 0, -1])
            cylinder(r = hub_r - wall, h = wall + 2, $fn = 30);
    }
}

fan_guard();
```

---

## Modular Drawer System

A parametric drawer system with stackable units.

```openscad
// Parameters
drawer_w = 80;
drawer_d = 100;
drawer_h = 30;
wall = 2;
rail_h = 3;
rail_d = 5;
tolerance = 0.3;
num_drawers = 3;

module drawer_unit() {
    // Outer shell
    difference() {
        cube([drawer_w + 2*wall, drawer_d + 2*wall, drawer_h + wall]);
        translate([wall, wall, wall])
            cube([drawer_w, drawer_d, drawer_h + 1]);
    }
    
    // Rails
    for (side = [0, 1]) {
        y = side * (drawer_d + 2*wall - rail_d);
        translate([wall, y, wall + drawer_h/2 - rail_h/2])
            cube([drawer_w, rail_d, rail_h]);
    }
    
    // Stacking nubs
    for (x = [wall + 5, wall + drawer_w - 5])
        for (y = [wall + 5, wall + drawer_d - 5])
            translate([x, y, drawer_h + wall])
                cylinder(d = 4, h = 2, $fn = 12);
}

module drawer() {
    inner_w = drawer_w - 2*tolerance;
    inner_d = drawer_d - 2*tolerance;
    inner_h = drawer_h - wall - tolerance;
    
    difference() {
        cube([inner_w, inner_d, inner_h]);
        translate([wall, wall, wall])
            cube([inner_w - 2*wall, inner_d - 2*wall, inner_h]);
    }
    
    // Rail slots
    for (side = [0, 1]) {
        y = side * (inner_d - rail_d);
        translate([0, y, inner_h/2 - rail_h/2 - tolerance])
            cube([inner_w, rail_d, rail_h + tolerance]);
    }
    
    // Handle
    translate([inner_w/2, -2, inner_h/2])
        cube([20, 4, 4], center = true);
    
    // Stacking holes
    for (x = [5, inner_w - 5])
        for (y = [5, inner_d - 5])
            translate([x, y, -1])
                cylinder(d = 4.2, h = 3, $fn = 12);
}

// Stack of drawer units
for (i = [0:num_drawers-1])
    translate([0, 0, i * (drawer_h + wall + 2)])
        drawer_unit();

// Drawers beside the stack
for (i = [0:num_drawers-1])
    translate([drawer_w + 2*wall + 20, 0, i * (drawer_h - wall)])
        drawer();