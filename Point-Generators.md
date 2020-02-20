Point generators are OpenSCAD functions, that generate a list of points (`[x, y]` coordinates) with some given properties.

They may be used to generate points for the `polygon` module of OpenSCAD, but it's not their main purpose. They are mainly intended to be used for generating placement of other objects to precise positions. See the following example, there `square_points` is used to place holes in corners of a lid:

```scad
include <A2D.scad>

size = [60, 40];
corner_radius = 6;
hole_diameter = 3;
height = 2;

linear_extrude(height) difference() {
    // Main shape
    r_square(size, corner_radius, center = true, $fn = 32);

    // Corner holes
    hole_pos = square_points([size[0] - 2 * corner_radius, size[1] - 2 * corner_radius], center = true);
    for(pos = hole_pos) translate(pos) circle(d = hole_diameter, $fn = 16);
}
```

## regpoly_points(od, vertices)

Generates points of vertices of regular polygon, given outer diameter and number of vertices, centered on origin. It's point generating equivalent of `circle(d = od, $fn = vertices)`.

## square_points(size, center = false)

Generates points of vertices of a rectangle ("square" in OpenSCAD terminology), given its size in. It's point generating equivalent of `square(size, center)`.

## star_points(n, od, id)

Generates points of vertices of a regular star, given number of star points, outer diameter and inner diameter, centered on origin.
