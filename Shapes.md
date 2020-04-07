Shapes extend the basic set of 2D primitives (`circle`, `square` and `polygon`) with few others - stars, rounded and hollow shapes.

## Stars

![](Stars.png)

### star

    star(n, od, id)

Creates a regular star of given number of points (`n`) and outer (`od`) and inner (`id`) diameters, centered on origin.

### p5star, p6star, p8star <sup>1.3.0</sup>

    p5star(od)
    p6star(od)
    p8star(od)

Creates a perfect five-, six- or eight-pointed star of given outer diameter, centered on origin. The inner diameter is computed automatically.

## Rounded Shapes

These are used to generate a shape without sharp vertices, they are replaced with a circles of given radius. 

> You may also use the [`make_round`](Transformations) transformation, but for common shapes the following modules are more effective.

### r_regpoly

```scad
r_regpoly(od, vertices, radius)
```

Creates a regular polygon with given outer diameter `od`, number of `vertices` and vertex `radius`, centered on origin.

It's rounded-corner equivalent of `circle(d = od, $fn = vertices)`.

### r_square

```scad
r_square(size, radius, center = false)
```

Creates a rectangle with given size and corner radius, optionally centered on origin. 

It's rounded-corner equivalent of `square(size, center)`.

The `radius` may be specified:
* as a scalar number, the same for all corners,
* as a list with two items, for top and bottom radii,
* as a list with four items, for all corners, starting with left bottom counterclockwise.

## Hollow Shapes

These are used to generate "hollow" shapes with a walls of given thickness.

If the `thickness` is a positive number, the wall is "added" and the size is taken as inner size of resulting hole. If it's a negative number, then it's "subtracted" from given size which is understood as the outer size of the resulting object.

### h_circle

```scad
h_circle(d, thickness)
```

Hollow circle (ring) with given diameter `d` and a wall `thickness`. Use `$fn` to create hollow regular polygon.

### h_square

```scad
h_square(size, thickness, center = false)
```

Hollow rectangle ("square" in OpenSCAD terminology) with given `size` and wall `thickness`, optionally centered on origin.

## Both Hollow and Rounded

The `rh_square` and `rh_regpoly` combine properties of the shapes presented above. There are also aliasses with `hr_` prefixes for your convenience.

In hollow rounded shapes, the `radius` argument defines the inner (for positive `thickness`) or outer (for negative one) radius of the corner. The other radius is computed automatically to maintain constant width of wall.

![](ParametricBoxWithLid.png)

See [example](https://github.com/ridercz/A2D/blob/master/Samples/ParametricBoxWithLid.scad) how to use `r_square` and `rh_square` to create parametric box with lid.

## Other Shapes

### knurled_circle <sup>1.2.0</sup>

```scad
knurled_circle(d, knurl_count, knurl_size = .6)
```

Will create a circle with knurled edge.

* `d` is outside diameter of the circle, including knurls
* `knurl_count` is a number of knurls
* `knurl_size` is knurl sizing factor, should be smaller than `1` and default value of `.6` is usually a good choice.

![](KnurledKnob.png)

See [example](https://github.com/ridercz/A2D/blob/master/Samples/KnurledKnob.scad) on how to use this module to build knurled knobs.

### pie <sup>1.4.0</sup>

```scad
pie(d, a1, a2)
```

Will create a pie slice of given diameter. The `a1` and `a2` are begin and end angles. Follows right hand rule.