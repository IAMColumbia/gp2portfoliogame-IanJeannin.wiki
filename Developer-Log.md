How did you mange dependencies and state in your game? <br>
* GameState script controls state using static variables.
* Other scripts heavily dependent on the BeatSpawner
* Enemy receives player script to control pathfinding
<br>
What Systems/Patterns are used? <br>
* Command <br>
* A Pathfinding <br>
* State <br>
<br>
How is the game structured and why did you structure it like that?<br>
<br>
What still doesn't work, what could work better?<br>
* BeatSpawner controls a lot of variables and could be refactored to more easily allow access<br>
* Attack scripts can be abstracted further
* EnemyManager can be refactored to use ObjectPool