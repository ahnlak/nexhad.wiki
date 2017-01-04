Although most level maps are dynamically generated, certain 'set pieces' are defined in advance. In addition, each level is set in stone once generated, so there is a need to save map layouts.

Maps contain layers of detail - the physical layout, movement costs, fog of war - as well as containing a list of mobs which appear in the level. The file format is currently defined with a view to ease of creation, maintenance and debugging so it's not particularly efficient (not that it needs to be).

Each layer is defined in it's own section; these sections can be in any order.

Sections begin with an identifier in square brackets on a single line and continue until the next section marker. Anything preceding the first section marker is ignored, and can be treated as a comment.

    [overview]
    title: The Dungeon
    width: 100
    height: 100

The `overview` section is mandatory, and must be the first section. The width and height together define the overall size of the map, and therefore describes the size that following sections must obey.

    [layout]
    #####...####.....###
    #####...####.....###
    #####...####.....###
    #####...####.....###

The `layout` section defines the physical appearance of the level, laid out in distinct lines as it would appear on the screen. The characters used should reflect the geography of the level, but as the movement costs are held in a separate layer, it's entirely possible to have a section that is visually 'wall' but can be passed through or an impenetrable 'open space'.

    [movement]
    XXXXX000XXXX00000XXX
    XXXXX000XXXX00000XXX
    XXXXX000XXXX00000XXX
    XXXXX000XXXX00000XXX

The `movement` section defines the movement cost for each cell in the level - this is a numeric value from 0-9, with X used to indicate a total inhibition. Different mobs can be affected by movement costs in different ways.
