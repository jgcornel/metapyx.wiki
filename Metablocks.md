# Metablocks

The file `metablocks.py` contains:
* A number of classes derived from `Box`.
* A number of useful functions.

## Classes

### Circle

Because the `Circle` class inherits `width` and `height` from the `Box` class it is possible to create ellipses.

### Cross

### Text

A `TextBox` object is basically a collection of `Line` objects. Said lines will appear on top of another. A `TextBox` tries to space its lines in a sensible way.

### TextBox

A `Text` object is a `Box` object that contains a `Text` object. The classes `Line`, `Text` and `TextBox` will need to be redesigned. 

### XY

A `XY` object represents an XY coordinate system.

## Functions

### `manhattan_connection_x(from_, to_)`

### `manhattan_connection_y(from_, to_)`

### `staircase_connection_x(from_, to_)`

### `create_label(name, size=text.size.LARGE)`

