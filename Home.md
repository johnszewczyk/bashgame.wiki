Welcome to the bashgame wiki!

<br>

### Function: drawWindow

Rather than drawing the whole map, this function defines and draws an area around a center (the player). 



Nested loops iterate through a range of indices; for each Y position, do for each X position. The terminal draws each line (a row) as a series of characters (a column). An "X" value is equal to +/-1 in a grid of consecutive numbers. A "Y" value is equal +/-YPOS * XDIM.
<br>
EXAMPLE: declare -a offsets=(-5 -4 -3 -2 -1 0 1 2 3 4 5)
<br>
This structure represents a square grid of numbers. Nested for loops: for each row, take each column, and <draw item>.