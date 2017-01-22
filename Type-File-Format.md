All items within the game have a base `type` which defines fundamental characteristics common to all items of that type. A `Wand of Polymoprh`, for example, will have a base `type` of `wand`, which will define its symbol, its standard dimensions and suchlike.

These types are all defined in standard `libtcod` format configuration files; there will probably be multiple of these files - split into mobs, NPCs, weapons, etc - but this is just for ease of editing. All item types are fundamentally the same.

Before we get into the main type definitions, there are a few standard substructures used for various types.

    range {
        TCOD_TYPE_INT       minimum
        TCOD_TYPE_INT       maximum
        TCOD_TYPE_CHAR      distribution
    }
    distribution must be one of : F(lat), L(ow-biased), H(igh-biased), B(ell)
    
Finally, we have the three fundamental types; `thing`, `living` and `sentient`.

    thing {
        TCOD_TYPE_STRING    name 
        TCOD_TYPE_STRING    description
        TCOD_TYPE_CHAR      symbol
        range {}            height
        range {}            width
        range {}            depth
        range {}            weight
    }

    living {
        thing {}            thing
    }

    sentient {
        living {}           living
    }

Everything will, at least, have the basic `thing` type lurking somewhere in its type definition. 

Internally, this is wrapped in a general `nhbase_t` structure, which will contain a indication of which of the above types the item type is, and a ready and consistent pointer to these three base type classes.
