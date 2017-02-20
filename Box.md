# Box

The `Box` is an abstract class that is central to `metapyx`. It contains all that is common between boxes we might want to draw. A box is anything that can be contained in another box and that can contain other boxes. Furthermore, a box is determined by it's dimensions and it's style elements. The following discusses the methods of the `Box` class.

## Details

### Data members

* `__origin`
* `width`
* `height`
* `border`
* `parent: the box this box is contained in, if any.
* `style`: a list of style elements to be used when drawing the box.
* `children`: the boxes this box contains, if any.
* `connections`: the connections this box contains, if any.

### Properties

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

## Methods

### `__init__(self, width=1, height=1, border=True)`

`border` determines whether a border should be drawn or not.

### `def add_child(self, child)`

Add a child. Will update the parent of the added child.

### `def add_connection(self, connection)`

Add a connection.

### `def add_style_element(self, style_element)`

Add a style element.

### `draw(self, canvas, level=0)`

Draw the box on the canvas. 

### `stretch(self, delta=1)`

Stretching a box will resize it such that all of its children fit. The parameter `delta` determines the minimum distance between a child and the border.

### `resize(self, width, height)`

Resizes the box. The children and connections are moved accordingly, but they are not resized!






