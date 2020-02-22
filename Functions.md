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