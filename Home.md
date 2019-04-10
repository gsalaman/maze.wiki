Welcome to the maze wiki!  I'm going to step through my design thoughts here.

We need a data structure to hold the "maze" data.  My first thought is a collection of "rooms", each which has a fixed identifier (number?), with a list of 4 rooms that you can get to by going either north, south, east, or west.