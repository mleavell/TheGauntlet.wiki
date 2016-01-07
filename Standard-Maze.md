## Maze Generation
* Maze can or cannot have a border.
* The maze has four sides and has an exit at the center of each side
* Note:For this to work the amount of tiles per row must be a multiple of 4 plus 1 
* The floor is a perfect square with as many rows of floor tiles as there are columns of tiles
* Each tile is the same width and length
* We separate tiles as cells and walls
* Cells are tiles that will always be in the path
* The maze path is made by connecting each cell to at least one other cell
* To split tiles into walls and cells we count we identify each tile's row and column starting the count from zero
* If the row number and column number of a tile is even we make it a cell otherwise it is a wall
* Once we’ve done this we choose a random cell and add it to the path
* We check to see if it has any neighboring cells ( with a wall in between them of course ) that have not been added to the path
* If yes then we choose one of the neighboring cells adding it and both it and the wall in between them to the path
* This deletes the wall in between them 
* Now we check if the neighbor tile we just added to the path has any neighbors not in the path
* We continue doing this until the last tile on the path has no neighbors not in the path
* Once this happens we move back on the path to the last cell tile to see if it has a an open neighbor
* We repeat this process until we find one with a neighbor not in the path and then repeat the previous process of adding neighbors
* If we run out of tiles to go back on we know that the maze path is finished
* This way of creating a maze makes it so that from any one tile there is only way to walk to another specific tile
* This is changed if you are using player abilities
* This algorithm is the [Randomized Depth-First Search algorithm](https://en.wikipedia.org/wiki/Maze_generation_algorithm#Depth-first_search) used to create mazes with a bit of modification
 
## Specialty
* No speciality other than it can lack borders
* When there aren’t borders players and enemies can fall to their death
* If a player forces an enemy off the map, experience gain is reduced
* May eventually have a variant where most of the maze is invisible to the player
