# OpenSCAD Language Reference

Complete syntax and semantics of the OpenSCAD language.

## Table of Contents

- [Comments](#comments)
- [Values and Data Types](#values-and-data-types)
- [Variables](#variables)
- [Vectors / Lists](#vectors--lists)
- [Strings](#strings)
- [Ranges](#ranges)
- [Operators](#operators)
- [The Undefined Value](#the-undefined-value)
- [Control Flow](#control-flow)
- [Functions](#functions)
- [Modules](#modules)
- [Include / Use Statements](#include--use-statements)
- [Built-in Functions by Category](#built-in-functions-by-category)

---

## Comments

```openscad
// Single-line comment

/* Multi-line
   comment */

/* Single-line style on one line */
```

---

## Values and Data Types

| Type | Example | Notes |
|------|---------|-------|
| Number | `42`, `3.14159`, `-10`, `1e-6` | Double-precision floating point |
| Boolean | `true`, `false` | Lowercase only |
| String | `"Hello"` | Double-quoted, no single quotes |
| Range | `[0:10]`, `[0:2:10]` | Creates list; inclusive start, inclusive end |
| List / Vector | `[1, 2, 3]` | 1D; can be nested |
| Undefined | `undef` | Explicitly undefined |

OpenSCAD is dynamically typed. Type errors are usually silent — operations on incompatible types produce `undef`.

---

## Variables

```openscad
x = 5;                    // assignment
height = 10;
name = "bracket";

// Variables are immutable: no reassignment
// x = 7;                 // ERROR in same scope
```

**Variable scope:**
- Global scope: top-level in the file
- Module/function scope: local to that definition
- `let` scope: inside `let()` block

**Deferred assignment:**
```openscad
a = a + 1;                // ERROR: self-reference
```

**Conditional assignment (ternary):**
```openscad
x = (width > 10) ? 20 : 5;
```

**Default parameters:**
```openscad
module box(w, h, d = 10) { ... }
```

---

## Vectors / Lists

```openscad
v = [1, 2, 3];
matrix = [[1, 0, 0], [0, 1, 0], [0, 0, 1]];

// Indexing (0-based)
first = v[0];             // 1
last = v[len(v)-1];       // 3

// Negative index: from end (i.e., v[len(v)-1])
last = v[-1];             // 3

// Range slice
sub = v[1:2];             // [2, 3]
sub = v[0:len(v)-1];      // full list

// Dot notation for up to 4 elements
p = [10, 20, 30];
px = p.x;                 // 10
py = p.y;                 // 20
pz = p.z;                 // 30
pw = p[3];                // 40 (if 4 elements)

// Dot notation only works on variables, not expressions
// ([1,2,3]).x;            // ERROR
```

**Creating lists with ranges:**
```openscad
[0:10]        // [0, 1, 2, ..., 10]    (inclusive, step 1)
[0:2:10]      // [0, 2, 4, ..., 10]    (inclusive, step 2)
[10:-2:0]     // [10, 8, 6, ..., 0]    (descending)
[0:0.5:2]     // [0, 0.5, 1, 1.5, 2]
```

**Concatenating lists:**
```openscad
concat([1, 2], [3, 4])    // [1, 2, 3, 4]
```

**List iteration:**
```openscad
for (i = [1, 3, 7]) { ... }   // iterates 1, 3, 7
```

---

## Strings

```openscad
s = "Hello, OpenSCAD!";
empty = "";

// No escape sequences in standard syntax
// Newlines via concatenation or chr()
newline = str("Line1", chr(10), "Line2");

// String length
len("abc")                // 3

// String concatenation
str("A", "B", 42)         // "AB42" (numbers auto-converted)
str(["A", "B", "C"])      // "ABC"

// Character to/from code
chr(65)                   // "A"
chr([65, 66, 67])         // "ABC"
ord("A")                  // 65

// Search
search("bc", "abcde")     // [1] (index of first char of match)
search("needle", ["hay", "stack", "needle"])  // [2]
search("a", ["b", "a", "n", "a", "n", "a"])   // [1, 3, 5]
search("cat", "a dog")    // [] (empty if not found)
```

**Font specification (for `text()`):**
```openscad
text("Hello", font = "Liberation Sans:style=Bold");
// Font names: Liberation Sans, Liberation Serif, etc.
// Styles: Regular, Bold, Italic, Bold Italic
// System fonts may be available via FreeType
```

---

## Ranges

Ranges are syntactic sugar for creating lists.

```openscad
[0:5]         // [0, 1, 2, 3, 4, 5]
[1:3:10]      // [1, 4, 7, 10]
[10:-2:0]     // [10, 8, 6, 4, 2, 0]
```

A range with step 0 produces an error. A range where start > end with positive step, or start < end with negative step, produces an empty list `[]`.

---

## Operators

### Arithmetical

| Op | Example | Notes |
|----|---------|-------|
| `+` | `a + b` | Addition; also list concatenation |
| `-` | `a - b` | Subtraction; also unary negation |
| `*` | `a * b` | Multiplication |
| `/` | `a / b` | Division |
| `%` | `a % b` | Modulo (remainder) |
| `^` | `a ^ b` | Exponentiation |

**Vector operations:**
```openscad
[1, 2, 3] + [4, 5, 6]     // [5, 7, 9]  (element-wise)
[1, 2, 3] * 2             // [2, 4, 6]  (scalar multiplication)
[1, 2, 3] * [2, 3, 4]     // [2, 6, 12] (element-wise)
dot([1, 2, 3], [4, 5, 6]) // Not built-in; use sum([a[i]*b[i] for i = [0:len(a)-1]])
```

**Matrix multiplication:**
Not built-in. Must implement manually:
```openscad
function mat_vec_mul(m, v) = [for (row = m) sum([for (i = [0:len(row)-1]) row[i] * v[i]])];
```

### Relational

| Op | Meaning |
|----|---------|
| `<` | Less than |
| `<=` | Less or equal |
| `==` | Equal |
| `!=` | Not equal |
| `>=` | Greater or equal |
| `>` | Greater than |

**Note:** String comparison is lexicographic. Vector comparison compares corresponding elements.

### Logical

| Op | Meaning |
|----|---------|
| `&&` | Logical AND |
| `||` | Logical OR |
| `!` | Logical NOT |

Logical operators short-circuit.

### Conditional (Ternary)

```openscad
condition ? value_if_true : value_if_false
```

Can be nested:
```openscad
x = (a > b) ? 10 : (a == b) ? 5 : 0;
```

### Assignment

| Operator | Name | Effect |
|----------|------|--------|
| `=` | Simple | Standard assignment |

No compound assignment operators (`+=`, `*=`, etc.). Variables are immutable.

---

## The Undefined Value

`undef` represents an undefined or invalid value. Common causes:

```openscad
x = 5 / 0;      // undef (division by zero)
y = [1, 2][10]; // undef (index out of bounds)
z = "abc" + 5;  // undef (invalid operation)
```

**Checking for undefined:**
```openscad
is_undef(x)     // true if x is undef
assert(!is_undef(x), "x must be defined");
```

**Handling undefined:**
```openscad
safe_div = function(a, b) (b != 0) ? a / b : 0;
```

---

## Control Flow

### For Loop

```openscad
// Range
for (i = [0:10]) { ... }

// Range with step
for (i = [0:2:10]) { ... }

// Explicit list
for (i = [1, 3, 7]) { ... }

// Nested (parallel)
for (i = [0:3], j = [0:3]) {
    // i and j advance together: (0,0), (1,1), (2,2), (3,3)
}

// Nested (product)
for (i = [0:3]) {
    for (j = [0:3]) {
        // All combinations: 16 total
    }
}
```

**Important:** `for` in OpenSCAD does not create a loop in the imperative sense. Each iteration produces geometry in the output tree. You cannot break or continue.

The `for` in a list comprehension is different — it produces a list.

### Intersection For

```openscad
intersection_for(i = [0:5]) {
    translate([i*10, 0, 0]) cube(10);
}
// Produces the intersection of all translated cubes
```

### If Statement

```openscad
if (condition) {
    cube(10);
}

if (condition) {
    cube(10);
} else {
    sphere(5);
}
```

**Note:** `if` has no `else if` chain syntax. Use nested `if` or ternary for complex branching.

```openscad
// Equivalent to if-else-if
x = (a == 1) ? 10 : (a == 2) ? 20 : 30;
```

### Let Statement

```openscad
let (x = 5, y = x * 2) {
    // x = 5, y = 10 within this block
    cube([x, y, 10]);
}
```

**Note:** `let` creates a new scope. Variables defined in `let` are not visible outside.

---

## Functions

### Function Definition

```openscad
function add(a, b) = a + b;
function hypot(x, y) = sqrt(x * x + y * y);
function factorial(n) = (n <= 1) ? 1 : n * factorial(n - 1);

// With default parameter
function greet(name = "User") = str("Hello, ", name);

// With multiple return values (via list)
function get_size() = [10, 20, 30];
```

**Function restrictions:**
- Cannot have side effects (no geometry, no `echo` directly in function body)
- Cannot create modules or other functions (no nested definitions)
- Recursion depth depends on platform; use tail recursion where possible

### Function Literals (Lambda Functions)

```openscad
// Assign to variable
f = function(x) x * 2;
result = f(5);    // 10

// Multiple parameters
dist = function(x, y) sqrt(x*x + y*y);

// Passing functions
function map(f, list) = [for (x = list) f(x)];
doubles = map(function(x) x * 2, [1, 2, 3]);  // [2, 4, 6]
```

**Using in modules:**
```openscad
module apply(f, list) {
    for (x = list) translate([0, 0, f(x)]) cube(1);
}
```

---

## Modules

### Module Definition

```openscad
module box(w, h, d) {
    cube([w, h, d], center = true);
}

// With default parameter
module bracket(size = 10) {
    cube(size);
}

// Calling
box(10, 20, 5);
bracket();
bracket(15);
```

### Children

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

**Children indexing:**
```openscad
module select_first() {
    children(0);
}

select_first() {
    cube(10);      // index 0
    sphere(5);     // index 1 (ignored)
}
```

**Counting children:**
```openscad
module distribute() {
    for (i = [0:$children-1])
        translate([i*10, 0, 0])
            children(i);
}
```

**Conditional children:**
```openscad
module maybe_add() {
    if ($children > 0) {
        children();
    } else {
        cube(10);
    }
}
```

### Parent Module

```openscad
// In a module, find the name of the calling module
function parent_module(n = 0) = ...
// n = 0 is the immediate caller
```

---

## Include / Use Statements

### `include`

Imports the specified file and executes all top-level statements (assignments, module calls).

```openscad
include <MCAD/constants.scad>
include <my_lib.scad>

// All variables and modules are now available
// Top-level geometry from included file is also rendered
```

### `use`

Imports only module and function definitions. Top-level assignments and geometry are ignored.

```openscad
use <MCAD/nuts_and_bolts.scad>

// Only modules and functions are available
// No geometry rendered from included file
```

**Comparison:**

| Feature | `include` | `use` |
|---------|-----------|-------|
| Modules/functions | Yes | Yes |
| Variables | Yes | No |
| Top-level geometry | Renders | Ignored |
| Overwrites | Can conflict | Safe |

**Library paths:**
OpenSCAD searches for `include`/`use` files in:
1. The directory of the current file
2. User libraries directory (`~/.local/share/OpenSCAD/libraries`)
3. Built-in libraries directory

---

## Built-in Functions by Category

### Mathematical

| Function | Description |
|----------|-------------|
| `abs(x)` | Absolute value |
| `sign(x)` | Sign (-1, 0, 1) |
| `sin(a)`, `cos(a)`, `tan(a)` | Trigonometric (degrees) |
| `asin(x)`, `acos(x)`, `atan(x)`, `atan2(y, x)` | Inverse trig (degrees) |
| `floor(x)` | Floor |
| `round(x)` | Round to nearest |
| `ceil(x)` | Ceiling |
| `ln(x)` | Natural logarithm |
| `log(x)` | Base-10 logarithm |
| `pow(base, exp)` | Exponentiation |
| `sqrt(x)` | Square root |
| `exp(x)` | e^x |
| `rands(min, max, count)` | Random numbers |
| `rands(min, max, count, seed)` | Deterministic random |
| `min(a, b, ...)` | Minimum |
| `max(a, b, ...)` | Maximum |
| `norm(v)` | Euclidean norm of vector |
| `cross(a, b)` | Cross product of 3D vectors |

**Note:** All trigonometric functions use **degrees**, not radians.

### List / String

| Function | Description |
|----------|-------------|
| `len(x)` | Length of list, string, or number (digits count) |
| `concat(list1, list2, ...)` | Concatenate lists |
| `str(...)` | Convert to string and concatenate |
| `chr(n)`, `chr(list)` | Integer to Unicode character |
| `ord(s)` | Unicode code point of first char |
| `search(term, string_or_list)` | Search for term; returns list of indices |

### Lookup

| Function | Description |
|----------|-------------|
| `lookup(key, table)` | Linear interpolation from table |
| `lookup(key, [[0, 10], [5, 20], [10, 30]])` | Returns 10 at 0, 20 at 5, 30 at 10, interpolated between |

### Other

| Function | Description |
|----------|-------------|
| `echo(...)` | Print to console |
| `assert(condition, message)` | Abort if false |
| `version()` | String version: "2021.01" |
| `version_num()` | Numeric version: 20210100 |
| `render(convexity)` | Render children (for preview) |
| `children([idx])` | Access module children |
| `parent_module(n)` | Name of nth calling module |

### Type Test

| Function | Description |
|----------|-------------|
| `is_undef(x)` | Is undefined? |
| `is_bool(x)` | Is boolean? |
| `is_num(x)` | Is number? |
| `is_string(x)` | Is string? |
| `is_list(x)` | Is list? |
| `is_function(x)` | Is function literal? |

---

## Operator Precedence (high to low)

1. `()` — parentheses
2. `!` — logical NOT, `+` `-` — unary plus/minus
3. `^` — exponentiation
4. `*` `/` `%` — multiplication, division, modulo
5. `+` `-` — addition, subtraction
6. `<` `<=` `>` `>=` — relational
7. `==` `!=` — equality
8. `&&` — logical AND
9. `||` — logical OR
10. `? :` — conditional
11. `=` — assignment (not an expression operator)