The grill masks create parametric shape of holes which can be subtracted from base plates to form a ventilation grill, either circular or square in shape.

You may use the `grill_mask_*` modules if you want to have precise control about the vent hole sizes - but then you have to compute the overall size yourself. Use the `grill_mask_*_auto` modules if you have the overall size and want the hole sizes computed to fit.

## grill_mask_circle <sup>1.5.0</sup>

```scad
grill_mask_circle(
    diameter, 
    size, 
    spacing, 
    count, 
    spokes = 4, spoke_rotate = 0, spoke_width = 0)
```

Will generate concentric circles of given size, connected with spokes. Specify `$fn` to set number of sides of circle.

![](GrillCircle.png)

* `diameter` is outer diameter.
* `size` is width of the hole.
* `spacing` is space between the holes.
* `count` is number of circles.
* `spokes` is number of spokes that hold the grid together. Default is `4`.
* `spoke_rotation` is angle of spokes rotation, following right hand rule. Default is `0`.
* `spoke_width` is width of the spokes. If left to default `0`, equals to `spacing`.

## grill_mask_circle_auto <sup>1.5.0</sup>

```scad
grill_mask_circle_auto(
    outer_diameter, inner_diameter, 
    size, 
    spacing, 
    spokes = 4, spoke_rotate = 0, spoke_width = 0)
```

This is a variant of `grill_mask_circle`, which does not require number of circles to be specified. The number of circles is computed automatically from inner and outer diameter.

* `outer_diameter` and `inner_diameter` are diameters of the vent.
* `size` is minimal width of the hole. 
* `spacing` is space between the holes.
* `spokes` is number of spokes that hold the grid together. Default is `4`.
* `spoke_rotation` is angle of spokes rotation, following right hand rule. Default is `0`.
* `spoke_width` is width of the spokes. If left to default `0`, equals to `spacing`.

The real size of vent holes is computed from the parameters, with `size` argument being the minimal possible size. The resulting size will be usually slightly bigger, to fit the exact needed number of rings while maintaining the `spacing` as specified.

See [GrillCircle.scad](https://github.com/ridercz/A2D/blob/master/Samples/GrillCircle.scad) for example how to use the circle grills. The example is parametric - use customizer to see various options.

## grill_mask_square <sup>1.5.0</sup>

```scad
grill_mask_square(hsize, spacing, count)
```

Will generate square (rectangular) shapes in a grid.

![](GrillSquare.png)

* `hsize` is size of the square hole.
* `spacing` is space between the holes.
* `count` is number of the holes.

All arguments can be either scalar numbers (if the values are the same in `x` and `y` direction) or two-item lists `[x, y]` if the values are different.

## grill_mask_square_auto <sup>1.5.0</sup>

```scad
grill_mask_square_auto(size, hsize, spacing)
```

This is a variant of `grill_mask_square`, which does not require number of holes to be specified. The number of holes is computed automatically from the outer size and hole size.

* `size` is the general size of grill.
* `hsize` is minimal size of the square hole.
* `spacing` is space between the holes.

All arguments can be either scalar numbers (if the values are the same in `x` and `y` direction) or two-item lists `[x, y]` if the values are different.

The real size of vent holes is computed from the parameters, with `hsize` argument being the minimal possible size. The resulting size will be usually slightly bigger, to fit the exact needed number of holes while maintaining the `spacing` as specified.

See [GrillSquare.scad](https://github.com/ridercz/A2D/blob/master/Samples/GrillSquare.scad) for example how to use the square grills. The example is parametric - use customizer to see various options.