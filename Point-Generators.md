Point generators are OpenSCAD functions, that generate a list of points (`[x, y]` coordinates) with some given properties.

They may be used to generate points for the `polygon` module of OpenSCAD, but it's not their main purpose. They are mainly intended to be used for generating placement of other objects to precise positions. 

![](PointGenerators.png)

In the [sample](https://github.com/ridercz/A2D/blob/master/Samples/PointGenerators.scad) the `square_points` function is used to place holes in corners of a lid:

## regpoly_points

    regpoly_points(od, vertices)

Generates points of vertices of regular polygon, given outer diameter and number of vertices, centered on origin. It's point generating equivalent of `circle(d = od, $fn = vertices)`.

## square_points

    square_points(size, center = false)

Generates points of vertices of a rectangle ("square" in OpenSCAD terminology), given its size in. It's point generating equivalent of `square(size, center)`.

## star_points

    star_points(n, od, id)

Generates points of vertices of a regular star, given number of star points, outer diameter and inner diameter, centered on origin.
