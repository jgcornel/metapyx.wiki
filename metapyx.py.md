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

