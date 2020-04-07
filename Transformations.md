Transformations are special modules that do not produce anything, but can be used to _transform_ their children.

## make_round

```scad
make_round(ro = 0, ri = 0)
```

This transformation will make rounded corners on its children.

* `ro` is radius used on outer vertices, the convex ones.
* `ri` is radius used on inner vertices, the concave ones.

Use `0` (default) for no rounding.

![](MakeRound.png)

The above picture (the [`MakeRound.scad`](https://github.com/ridercz/A2D/blob/master/Samples/MakeRound.scad) sample) shows effect of various combinations of innet and outer radii on a basic L-shaped piece.

> The `make_round` transformation depends heavily on standard `offset` transformation, which may be computationally intensive. For rounding simple shapes as squares or regular polygons, please use the [dedicated shapes](Shapes) being available in this library.