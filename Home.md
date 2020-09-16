# Welcome to the first creative assignment's documentation !

Here will be a bit of info on every method available for use. This should get updated if the code itself is also updated.


***


`game_lib.grid_width` : the current width of your game grid, DO NOT MODIFY THIS OR THE GRID WILL BREAK, this should be read only. If you want to change its value, refer to `game_lib.set_grid_width(new_grid_width)`.

***


`game_lib.grid_height` : the current height of your game grid, DO NOT MODIFY THIS OR THE GRID WILL BREAK, this should be read only. If you want to change its value, refer to `game_lib.set_grid_height(new_grid_height)`.


***

`game_lib.grid` : a character (strings of length 1) list which represents the current game grid. Change this at your own risk as it could break things if done wrong.


***

`game_lib.set_grid_width(new_grid_width)` : changes the width of the grid and also resets its content.

***


`game_lib.set_grid_height(new_grid_height)` : changes the height of the grid and also resets its content.

***

`game_lib.reset_grid() ` : resets the grid to a bunch of "▯" characters

***

`game_lib.set_grid_element_at(x, y, value)` : changes the value of the square at coordinates (x, y) to the specified value (needs to be a string of length one). Coordinates start at the top left of the grid. REMEMBER : since lists start at 0 in python, for a grid of size 10x10, (0,0) would be the top-left corner of the grid while (9, 9) would be the bottom-right corner.


***


`game_lib.display()  ` : displays the actual game grid to the console, doesn't take any arguments as the grid itself is set through other functions such as set_grid_element_at.