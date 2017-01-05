Every game item is an object; everything from an arrow to a spider to the player. Obviously, there's more to a player character than there is to an arrow however, so there is a distinct hierarchy of object types.

thing
-----

All things are, well, things. This defines some basic characteristics - size, description and suchlike.

* name
* description
* size (height/width/depth/weight)
* location (x/y)
* capacity (height/width/depth/weight)
* contents
* physical attributes - a list of generic features such as illumination, area hp/ap effects and suchlike

living
------

All living things are things, but they have additional characteristics. Hit points, basic character attributes and action points.

* hit points
* hp regeneration rate
* action points
* ap regeneration rate
* movement speed
* haste multiplier
* STR / CON / STA / DEX

sentient
--------

All sentient beings are living things, with additional abilities. A full set of attributes, class and some sort of AI aspect too.

* class
* WIS / INT / CHA