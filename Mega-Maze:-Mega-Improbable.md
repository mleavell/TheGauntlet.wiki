
The mega maze was made up of a 7 by 7 conglomerate of standard mazes with the center maze being an arena with no walls in it only a border. Though there were some questionable pieces about how the mazes would interconnect AI and manage power ups it was all quite manageable. What wasn’t was the actual implementation of such a gigantic maze with full interactivity. The problem? There would just be too many actors and meshes for the system to manage in one area at the same time. Thanks to the algorithm used for standard maze which can be found in the standard maze section, the number of inner walls will always be predetermined. The number of walls depends on how many tiles per row/ column a maze has (tiles are detailed in the maze section) with this value being represented by n. The equation to find how many walls the maze would have within its borders comes out as (((n^2) + 1) / 2) + n. The best candidate tile length for each maze were 25, 33, and 41, as these were the only ones who had the reasonable feel and took the appropriate amount of time for a maze segment. 

I will now proceed to map out the best case scenario for performance with all maze segments loaded into main memory concurrently. The borders would each be 4 separate components for each maze segment, and the floor would be one component spanning the entire maze segment so I will not account for them in the actor count. Every piece except the center would be a maze segment which would be 48 actors plus the mega maze actor. Using our inner walls equation we find that each segment will have 288 walls within its borders alone. Adding all the actors of these mazes (including the mazes themselves) together  we get 13873 concurrent actors. For reference, the game is currently using 41 by 41 standard mazes which contain 809 separate actors.

Needless to say the game was having framerate issues. It would be a miracle for the game to get a consist 15 frames per second on lower settings and even then visuals were choppy. Character abilities and enemies weren’t even implemented yet. Just to open the level in editor during play from my home desktop took almost took a minute. 

I proceed with multiple attempts to fix the problem of too many concurrent actors in memory. Landscape Terrains, Levels of Detail, and Group Draw Calls were ideas that were almost immediately thrown out after looking into them. This left me with Networking, Level Streaming, the rapid spawning and despawning of walls as the player moved closer to and farther from their locations, and a last resort that would for sure work, a transition between maze segments. Networking was first to fall because the single player would have to be a separate experience limited to transitions, at the time I was and as of writing this still am a one man team, and I wasn’t sure if having a server running this monstrosity would work as the problem was not visual, but how many concurrent actors could exist without major performance drops. 

After networking was level streaming. I realized I would have to either make 49 different levels or steam the same maze segment at the same location, but this wasn’t so bad. What was bad was that when you crossed from one maze segment to the next there would be a significant pause which defeated the purpose of having it. 

This lead into the rapid spawning and despawning idea. Now causing walls to spawn and despawn if player based on player position was a bit of a complex mess considering that the walls couldn’t just fire off a trace and track for themselves whether they should spawn, because they wouldn’t exist yet so they would know to spawn. A way around this would be to have a status of movable or not for each wall, allowing them to change position if a player was close enough. This complexity increased with multiplayer giving more players to track and more concurrent walls being required. Another issue that I haven’t brought up, but was relevant throughout all of this is that some class abilities allow the player to see over a maze segments border by a bit which would mean that all the surrounding walls would have to be loaded into memory.  

Before implementing this system and risking it not working in the long run. I decided to check what check what were the most actors spawning at once the system could handle with different amounts of actors already in the level. Here is a list of cases that I tested to see if there was no delay when spawning all of these actor:
* 4 41 x 41 maze segments? No
* 4 21 x 21 maze segments? No
* 4 13 x 13 maze segments? No
* 41 x 41 maze segment with no inner walls? Yes
* 4 41 x 41 maze segments with no inner walls? Yes
* 41 x 41 maze segments? No
* 4 9 x 9 maze segments? Incosistent
* 4 9x9 maze segments with small spawn clusters? No

What were the problems that revealed to me?
* Spawning large clusters with a low amount of actors causes a pause
* Spawning small clusters of actors when amount of actors are high

Now spawning walls with a little less than 100 milliseconds delay between each might have worked, but with how rapid the switch between needing the walls there it’s just not feasible. This convinced me to that the mega maze idea was just too costly and that I needed to switch to transitions between maze segments. Looking back I’m quite happy with this decision as it allowed me to give individual maze segments more character and customize their guardian and essence bomb layouts. 
