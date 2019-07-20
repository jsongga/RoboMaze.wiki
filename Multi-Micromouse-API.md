The following describes the methods available from the public mouse object which can be used in your driver code. Example usage:

```javascript
   // Right Wall Following
   // priority: right, fwd, left	
   if (mouse.isPathRight()) {
      mouse.right();
      mouse.fwd();
   } else if (mouse.isPathFwd()) {
      mouse.fwd();
   } else {
      mouse.left();
      mouse.fwd();
   }
```

## Movement Functions

* **fwd(cells)**: Moves the mouse forward the specified number of _cells_. The _cells_ parameter is optional.  The default value of _cells_ is 1.
* **back(cells)**: Moves the mouse backward the specified number of _cells_. The _cells_ parameter is optional.  The default value of _cells_ is 1.
* **right(turns)**: Turns the mouse to the right the specified number of _turns_.  Each turn is 90 degrees.  The _turns_ parameter is optional.  The default value of _turns_ is 1.
* **left(turns)**:  Turns the mouse to the left the specified number of _turns_.  Each turn is 90 degrees.  The _turns_ parameter is optional.  The default value of _turns_ is 1.
* **home()**: Returns the mouse to its home position.  This is the bottom left cell, (0,15), heading "N".  The top left cell is (0,0).

## Sensor Functions (Use mouse. before these functions)

* **isPathLeft()**: Returns _true_ if there is an open path to the left.
* **isPathRight()**: Returns _true_ if there is an open path to the right
* **isPathFwd()**:  Returns _true_ if there is an open path forward.
* **isPathBack()**:  Returns _true_ if there is an open path back.
* **x**: Returns the current X cell position.  The top left cell is (0,0).
* **y**: Returns the current Y cell position. The top left cell is (0,0).
* **isHome()**: Returns _true_ if the mouse is in its home position.
* **isGoal()**: Returns _true_ if the mouse is in the goal area.
* **moves**: Returns number of moves made since last at home square.
* **newCells**: Returns the new cells that the mouse discovered.

## Mouse Memory Functions

As the mouse wanders around the maze it remembers the cells, walls, and paths it has seen.  These functions allow you to query the mouses memory.  There is also a function to allow you to associate an arbitrary value with a cell.  All memory functions are relative to a position and heading.  By default this position and heading is the mouses current position and heading.  It is possible to make the mouse imagine it is another location using the **memSetPosAt(x,y,heading)** function.  The mouse can _only_ imagine it is in another place while it is sitting still.  As soon as it moves the memory position is set to the mouses new position.

* **memGetVisitedLeft()**: Returns _true_ if the left cell has been visited.
* **memGetVisitedRight()**: Returns _true_ if the right cell has been visited.
* **memGetVisitedFwd()**: Returns _true_ if the forward cell has been visited.
* **memGetVisitedBack()**: Returns _true_ if the back cell has been visited.

## Other Functions (Do not use mouse. before these functions)
* **giveSummary()**: Gives a message of each mouses moves and discovered cells.
* **allHome()**: Checks if all mouses are at home.

## Simulation Controls

* **start()**:  Starts the simulation running.  The simulator calls the users **driver.next()** function which should control the mouse.
* **stop()**: Stops the simulation after completion of the current step for all mouses.
* **step()**: Runs the simulation for one call of **driver.next()** and then stops.
* **reset()**: Clears the mouses memory. Put the mouse in the home position. Runs **driver.load()** (if it is defined) to initialize the mouse.
* **setSpeed(speed)**: Sets the speed of the mouse. Big numbers are slow, 1 is the fastest.  _speed_ is the number of simulation steps to complete a move (such as move one cell, or turn 90 degrees).  
* **loadMaze(maze)**: Loads and displays the specified maze.  

## Debug Functions

Many browsers support a developer console.
* **Chrome**: View - Developer - Javascript Console
* **Firefox**: Tools - Web Developer - Web Console



