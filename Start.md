## Intro

To make a plugin for EMA, you must first understand what is required.  EMA plugins are broken down into three major parts, only two of which are strictly required, and chances are that you're only coding one.  The three parts are The Graphics, The Entities, and The Environment.

## The Environment

The environment is where all the entities live - it's the map.  The map is made of hexagon tiles, and every Hex Tile has its own set of properties.  All entity plugins require there to be an environment in mind when creating them, since the map is where they get all of their data.  The environment for a game such as Frogger could be as simple as a boolean: "Is this tile a road tile?"  Entities for such a game would then be cars, trucks, and of course the frog.  A template for the environment is provided in Plugins/Environment/Hex.(cpp/h).  These two files must have these names, and the classes inside of them must have the names they have, and they must have an ```void update(int)``` function, the rest is up to you.  EMA will create a map with the specifications made in Main/main.cpp, populated by your Hex tiles.

## The Entities

Entity plugins can now be made with your environment in mind, and grab any data that they desire from it.  Entity plugins must have the file structure described [here](https://github.com/SaplingStudios/EMA/wiki/Plugin-Layout).  An entity must have an ```void update(int)``` function.. This function will be called once per [pulse](https://github.com/SaplingStudios/EMA/wiki/The-Pulse).  A derived entity must call the constructor for the Entity class, which only requires its x/y location (this may later also require the size in centimeters of the entity). 

## The Graphics

This API is not yet implemented, but every entity plugin will eventually have a way to specify how each of its entities ought to be drawn. The environment plugin will also eventually have a way to specify how it wants to be drawn as well.