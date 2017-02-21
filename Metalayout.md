# Metalayout

The file `metalayout.py` contains a number of functions to control the layout of drawings. Central to these functions is an  `Enum` class `Alignment` that defines alignments that can be specified by the layout functions:

```python
class Alignment(Enum):
    left    = 1
    right   = 2
    center  = 3
    bottom  = 4
    middle  = 5
    top     = 6
```
## Functions

### `left_to_right(alignment, delta, anchor_box, *boxes)`

* Positions each box in `boxes` to the right of `anchor_box` with a distance `delta` between them
* `alignment` can be `bottom`, `middle` or `top`

### `right_to_left(alignment, delta, anchor_box, *boxes)`

* Positions each box in `boxes` to the left of `anchor_box` with a distance `delta` between them
* `alignment` can be `bottom`, `middle` or `top`

### `bottom_to_top(alignment, delta, anchor_box, *boxes)`

* Positions each box in `boxes` to the top of `anchor_box` with a distance `delta` between them
* `alignment` can be `left`, `center` or `right`

### `top_to_bottom(alignment, delta, anchor_box, *boxes)`

* Positions each box in `boxes` to the bottom of `anchor_box` with a distance `delta` between them
* `alignment` can be `left`, `center` or `right`

### `partition_segment(start, stop, fraction)`

* Return a point between points `start` and `stop` given a `fraction`.

## Important note

The effect of calling the layout functions will depend on the order in which they are executed. For example, assume you want to show a two dimensional structure of blocks. In this case the correct order is to first align the first elements of each row and then to align the other elements of each row relative to their first element:

```python
# assume block_matrix is a list of lists containing blocks
first_blocks = [ block_row[0] for block_row in block_matrix ]
top_to_bottom(Alignment.left, 1, first_blocks[0], *(first_blocks[1:]))

for block_row in block_rows:
    left_to_right(Alignment.bottom, 1, block_row[0], *(block_row[1:]))
```



