Welcome to the maze wiki!  I'm going to step through my design thoughts here.

We need a data structure to hold the "maze" data.  My first thought is a collection of "rooms", each which has a fixed identifier (number?), with a list of 4 rooms that you can get to by going either north, south, east, or west.

We'll keep track of "current room"...and use that with the maze data to present which directions are available.  We can also use that to navigate the maze.

I'm gonna use the one-char input that I did on the simple pi matrix, as that way we won't have to hit enter when inputting directions.

(At this point, I tested the simple maze, two rooms, and some navigation.  Just using prints...no matrix.)

From a graphics perspective, I'm gonna start 2d...view from above.  Use the maze structure to display the full maze on the screen.  To do so, I'm gonna define each room as a box, and draw north/south/east/west walls as a line on the appropriate side of the box.  Yes, this means I'll get double lines for each wall, but I think that's actually desirable...that will help me make sure that there are no "one way" passages.

I'll draw an image (maybe start blue box) for the player and another image (green circle?) for the target.  The cool thing here is that I can define those images (and two corresponding erase images) once, and then move and draw the without having to render the entire maze again.