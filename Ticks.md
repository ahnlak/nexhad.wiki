NexHad is fundamentally a turn-based game - it's one of the defining 
characteristics of a RogueLike, despite various attempts to prove otherwise.
However, turns in the traditional sense can take a variable amount of
'world time', depending on who is performing an action, possible magical, 
environmental or racial effects.

To facilitate this, the world of NexHad operates on a fundamental basis
of 'ticks', and any given turn may take a number of these ticks. As a 
simplistic example, a normal player moving one square will take perhaps
10 ticks to perform. If a beast is 10% quicker at moving, then it would 
only take them 9 ticks - from this it's obvious that over a corridor of
10 squares long, said beast would be able to travel one squared further
than the player and end up closer. 

All living things have a movement speed, indicating how many ticks are
required to move one square. 10 ticks is a normal, sentient pace - the
lower the movement speed is, the quicker a living thing moves. Obviously
a movement speed of zero means it has no ability to move.

All actions have a basic quantity of time to perform - so complex spells,
for example, may take 20 or 25 ticks while something simple like quaffing
a potion may only take 1 or 2. 

All living things have a basic `haste` percentage; at 100 it affects nothing
but if set to, for example, 120 then *all* actions take 20% fewer ticks
to complete. Obviously haste can go below 100 too, acting as a 'slow'.

The crucial thing to remember is that the game remains turn-based. The 
world waits until the player chooses his next action, and will then 
progress until that action is complete. What's different in NexHad is
that each turn may take a different period of world time to complete.