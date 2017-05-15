This page documents the API for the TileRenderer object that is a part of the renderer module. It should also give you a pretty good idea of how the renderer actually works.

# API
```D
void registerTile(Tile tile)
```
Takes a tile object and adds it to the internal array of tiles to be rendered.

```D
void clearTileRegistry()
```
Empties the internal array of tiles to be rendered.

```D
void setRenderMode(RenderMode mode)
```
Sets the rendermode. See Tiles and Peripherals for more information.

```D
void update()
```
Draws the internal array of tiles to the screen using the described rendermode.

# How it Works
Hopefully this section will be enlightening. It will reference the Tile object (and any subsets) a lot. Infos for those objects can be found in Tiles and Peripherals.

The TileRenderer object stores tiles in a private array. If more interface is needed for interacting with this array than just the two methods described above, open an issue or Pull Request. 

RenderMode is a convenient way to do debugging work on your programs. Fancy rendermode renders the tiles using their position as well as their internal render method. Raw rendermode allows you to use write() and writeln() without having to worry about the screen being cleared. This can be helpful for debugging. Coordinates are printed when using the raw rendermode.

```stdout.flush()``` is used to remove adverse effects from some caching that happens in ConsoleD.

Other than that, the code is actually quite simple and easy to understand.