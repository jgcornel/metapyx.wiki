# `metapyx.py`

## Class `Point`

A concrete class representing a two-dimensional point.

```python
a = Point(1, 2)
b = Point(3, 4)

c = a + b      # c = Point(4, 6)
d = b - a      # c = Point(2, 2)
e = a + (5, 6) # e = Point(6, 7)
f = 3*a        # f = Point(3, 6)
```

## class `Box`

The class `Box` is the most important class of the project. A Box represents the notions of container and containee, of dimensions and of relative and absolute position. The following bullet points summarize the most important characteristics of `Box` objects (and of objects of a class derived from `Box`):

* At most one parent.
* Zero or more children.
* A width and height.
* A position:
    * Relative to it's parent.
    * Absolute in the drawing that must be generated.

### Methods

#### ``__init__``
``__init__(self, width=1, height=1, border=True)``: border defines whether a border will be drawn around the image.

#### ``add_child``
Adds a child to the box and updates the child's parent.

#### ``add_connection``
Adds a connection to the box.

#### ``add_style_element``
Adds a style element to the box. A style element adds something to the style used to draw the object.

#### ``draw``


#### ``stretch``

#### ``resize``

#### ``get``

#### ``_draw``

### Properties

A number of properties make it easy to get certain points of a box:

* `origin`: origin
* `c`: center
* `n`: north
* `ne`: northeast
* `e`: east
* `se`: southeast
* `s`: south
* `sw`: southwest
* `w`: west
* `nw`: nothwest

## class `Line`

A concrete class representing a single line of text.

## class `Connection`

A concrete class representing a line connecting a number of points.


