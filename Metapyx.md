# Metapyx

The core classes of `metapyx` are found in the file `metapyx.py`. They are discussed in ample detail.

## Point

`Point` is a concrete class that represents a point in a two-dimensional space. As there are only two data members and there may potentially be many `Point` objects it uses `__slots__`.

### Methods

Only special methods are defined:

* `__eq__`: compare two `Point` objects.
* `__mul__`: a `Point` object can be multiplied by a scalar.
* `__add__`: add two `Point` objects or add a `Point` object and a tuple.
* `__sub__`: subtract two `Point` objects or subtract a tuple from a `Point` object.

The last three special methods return new `Point` objects.

## Box

`Box` is an abstract class that is central to `metapyx`. It contains all that is common between boxes we might want to draw. A box is anything that can be contained in another box and that can contain other boxes. Furthermore, a box is determined by its dimensions and its style elements.

Maintaining correct coordinates in a hierarchical boxing system can be complicated. To do this correctly we use the level concept. Top boxes - boxes that are not contained in other boxes - have level `0`, while the level of all other boxes is equal to their parent's level plus one.

### Details

#### Data members

* `__origin`
* `width`
* `height`
* `border`
* `parent`: the box this box is contained in, if any.
* `style`: a list of style elements to be used when drawing the box.
* `children`: the boxes this box contains, if any.
* `connections`: the connections this box contains, if any.

#### Properties

`Box` defines a number of interesting properties that make it possible to re-position a `Box` object by setting for example its west property. Of course, these methods can and sometimes should be overridden by classes derived from `Box`.

* `origin`
* `c`: center
* `n`: north
* `ne`: northeast
* `e`: east
* `se`: southeast
* `s`: south
* `sw`: southwest
* `w`: west
* `nw`: northwest

#### Methods

##### `__init__(self, width=1, height=1, border=True)`

`border` determines whether a border should be drawn or not.

##### `add_child(self, child)`

Add a child. Will update the parent of the added child.

##### `add_connection(self, connection)`

Add a connection.

##### `add_style_element(self, style_element)`

Add a style element.

##### `draw(self, canvas, level=0)`

Draw the box on the canvas. The `level` argument is used to determine the absolute coordinates of the box. Note that calling `draw` on a box will cause it to call `draw` on all of its children but with the level argument equal to `level+1`.

##### `stretch(self, delta=1)`

Stretching a box will resize it such that all of its children fit. The parameter `delta` determines the minimum distance between a child and the border.

##### `resize(self, width, height)`

Resizes the box. The children and connections are moved accordingly, but they are not resized!

##### `get(self, location, level=0)`

Returns the coordinates of the box given the level. This is useful to specify the position of objects at a certain level relative to objects that would logically reside at a lower level. This is useful for example if you want to connect the children of two boxes at the same level.

## Line

A `Line` object represents a single line of text. It is horizontally aligned to the left and vertically to the bottom. This is done because we use south west points of boxes as their origin. A `Line` is not a box but will probably be contained in one. When creating a new line it is possible to specify the text size. The default choice is `text.size.normalsize`. For example:

```python
line = Line("A simple line", size=text.size.large)
```

The text size is a `pyx` construct the library that `metapyx` uses. The following choices exist:

* `text.size.tiny`
* `text.size.scriptsize`
* `text.size.footnotesize`
* `text.size.small`
* `text.size.normalsize`
* `text.size.large`
* `text.size.Large`
* `text.size.LARGE`
* `text.size.huge`
* `text.size.Huge`

## Connection

A connection consists of straight lines that connect the points specified when creating a new connection. A new `Connection` object may be created as follows:

```python
p1 = Point(0,0)
p2 = Point(1,3)
p3 = Point(3,1)
c = Connection(p1, p2, p3)
```


