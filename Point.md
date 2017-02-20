# Point

* `Point` is a concrete class that represents a point in a two-dimensional space.
* As there are only two data members and there may potentially be many `Point` objects it uses `__slots__`.
* The following special methods are defined:
    * `__eq__`: compare two `Point` objects.
    * `__mul__`: a `Point` object can be multiplied by a scalar.
    * `__add__`: add two `Point` objects or add a `Point` object and a tuple.
    * `__sub__`: subtract two `Point` objects or subtract a tuple from a `Point` object.

The last three special methods return new `Point` objects.

## Example Code






