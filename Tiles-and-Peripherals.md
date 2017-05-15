## RenderMode
```D
enum RenderMode
```
This has two possible values, ```raw``` and ```fancy```.

## delay
```D
void delay(int seconds)
```
This function is a wrapper for std.Thread.sleep. It simply feeds the number of seconds it is given into that function, so that you do not need to import std.Thread. Note that this pauses the whole program, so be aware of this when writing stuff.

## ScreenCoordinate
This class is a basic wrapper for a screen coordinate. It has two public members which may be accessed explicitly, ```int x, y```.

```D
this(int x, int y)
```
Creates an object of this class using those values. This is the preferred way to add a coordinate object.

This object also has a toString member, which returns a formatted string of the data in the object. This should only be used for debugging purposes.

## Tile
This class has two protected attributes: ```ScreenCoordinate pos```, and ```string name```.

Tile is designed to be inherited and should rarely be used for most use-cases. As such, a default constructor is available but should be overridden. Two other methods are available:

```D
string getName()
```
Returns the name of the tile.

```D
void render()
```
This is the method that is called when the tile should be drawn. Instances of TileRenderer call this function in order to know how to render the tile. This method should be overridden when the inheriting Tile. 

## CTile
This is a tile that inherits from Tile with two added protected attributes: ```Color fg``` and ```Color bg```. This object is also designed to be inherited and not used in it's default state. There are no methods for interacting with the color properties. render() is overridden to include the rendering of colors.