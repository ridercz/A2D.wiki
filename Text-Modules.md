Text modules offer some additional features over the standard `text`.

## multiline_text

```scad
multiline_text(
  text, 
  font, 
  line_height = 1.2, 
  size = 10, 
  halign = "left", 
  valign = "baseline", 
  language = "en", 
  script = "latin")
```

Will display list of strings as a multiline text.

* The `line_height` argument specifies height of line as a multiplier of size. So the default value of `1.2` means that spacing between lines would be `1.2 * size`.
* The `valign` denotes vertical align of the entire text block:
  * `baseline` (default) means that the baseline of last line would be on origin.
  * `center` means that center of the entire text would be on origin.
  * `top` means that the top of the first line would be on origin.
* Rest of arguments has the same meaning as for the standard `text` module.

![](MultiLineText.png)

See [example](https://github.com/ridercz/A2D/blob/master/Samples/MultiLineText.scad).

## circle_text

```scad
circle_text(
  radius, 
  text, 
  font, 
  a1 = 0, a2 = 180, 
  direction = "out", 
  size = 10, 
  valign = "baseline", 
  language = "en", 
  script = "latin")
```

Will display string on a circle curve.

* The `radius` is radius of the circle curve. 
* The `a1` and `a2` arguments denote the angles between which the text will be placed (follows the right hand rule).
* The direction `out` (default) or `in` means direction in which the letters would be placed. 
* Rest of arguments has the same meaning as for the standard `text` module.

![](CircleText.png)

See [example](https://github.com/ridercz/A2D/blob/master/Samples/CircleText.scad).