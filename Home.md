Welcome to the maze wiki!  I'm going to step through my design thoughts here.

We need a data structure to hold the "maze" data.  My first thought is a collection of "rooms", each which has a fixed identifier (number?), with a list of 4 rooms that you can get to by going either north, south, east, or west.

We'll keep track of "current room"...and use that with the maze data to present which directions are available.  We can also use that to navigate the maze.

I'm gonna use the one-char input that I did on the simple pi matrix, as that way we won't have to hit enter when inputting directions.

(At this point, I tested the simple maze, two rooms, and some navigation.  Just using prints...no matrix.)

