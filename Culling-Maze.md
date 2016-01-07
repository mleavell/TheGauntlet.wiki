## Maze Generation
* **Note:** I will be calling walls pillars in this section as it more appropriately defines how the player will see them and interact them
* Maze will always have an equal amount of rows and columns
* Number of tiles in each row and column must always be odd
* The map will be split into four quadrants with a line of unused tiles separating them creating a center tile piece
* Each quadrant will have a wall/pillar raised at its respective tile closest to the center diagonally
* Pillars will then spawn at a preset distance from the first pillar in that quadrant
* If it is the northwest quadrant a pillar will spawn north of the first and west of the first, if it is the southwest quadrant a pillar will spawn south of the first and west of the first, etc
* Neighboring pillars will spawn next to these new neighbor pillars at the preset distance as well as long as their spawning would not cross the quadrant border
* This process will repeat with neighbors spawning next to each other until the preset distance from the border pillars can be at is reached

## Speciality

* From one end of the maze pillars will start popping out of the ground in a wave going down a row or column and moving onto the next depending on which direction(North, West, East, and South not Up and Down) the wave is coming from
* On contact with one of these pillars a player or guardian will be blasted hundreds of feet into the air and die
* The only safe place from this wave of pillars is behind the already standing pillars
* A pillar will not raise from the ground behind a standing pillar
* This of course depends on which direction the wave of walls comes from
* Once a wave of walls goes from one end of the maze to another it no pillars will wave out of the ground automatically for a short period of time
* After this period has elapsed pillars will come again from a new direction
* After a certain amount of waves coming from different directions have passed, the outermost standing pillars will be lowered
* It will no longer provide the safety that it once offered and if a player or guardian stands on top of its previous location when the wave comes they will be knocked up and killed just how they would with other pillars