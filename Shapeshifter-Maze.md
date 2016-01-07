## Maze Generation
* The maze generation is the same as the standard maze. Please check the maze generation for the [Standard Maze](https://github.com/mleavell/TheGauntlet/wiki/Standard-Maze) for more details

## Specialty
* After a set interval the maze enters a shapeshift phase
* When the maze enters this phase it all player and guardian abilities are disabled
* After a few seconds the maze layout will be reset and the walls will raise from the ground around the cell tiles
* If a player or guardian is on a wall tile at this time they will be pushed to a cell tile by the maze
* Players and guardians will not be able to escape from containment in their respective cell until the phase is over
* After a few seconds in this state the maze will generate a new layout using its maze generation algorithm
* The unused walls for the maze layout will lower into the ground freeing the guardians and players from their captivity
* After a few more seconds players and guardians will be able to use their abilities again
