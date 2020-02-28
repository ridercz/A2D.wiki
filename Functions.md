## a2d_required

```scad
a2d_required(minver)
assert(a2d_required([1, 2, 0]), "Please upgrade A2D library to version 1.2.0 or higher.");
```

Returns `true` if current version of A2D library is greater or equal than specified minimal version. Version is specified as a list in the `[major, minor, revision]` format.

Typical usage is to use with `assert` right after including the library:

```scad
include <A2D.scad>; // https://github.com/ridercz/A2D
assert(a2d_required([1, 2, 0]), "Please upgrade A2D library to version 1.2.0 or higher.");
```

## ins2cir and cir2ins

```scad
ins2cir(ri, n)
cir2ins(rc, n)
```

These two functions work with regular polygons and can compute radius of circumscribed circle when radius of inscribed circle is known (`ins2cir`) or vice versa (`cir2ins`). Primary use of those is to allow using modules like `circle` and `regpoly` (who require circumscribed diameter) when the exact dimension of inscribed is known.

## vector_point

```scad
vector_point(alpha, delta)
```

Returns point (coordinates) for a given angle (`alpha`) and distance (`delta`). Follows left hand rule.

## translate_points

```scad
translate_points(points, offset)
```

Will offset a list of points by given offset each. Is equivalent to `translate` transform, but instead of geometry uses list of points.