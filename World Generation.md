# Structure
The world is generated in a hex shape comprised of more hexes. Those are then looped to create an infinite loop.
![[world_generation_loop_concept.png]]
Here is an example of a world with size 4. (note: the peripheral numbering/y-coordinate is wrong, it starts counting at 1 instead of 0.)
# Generation
The world is generated using a collapsing wave algorithm.