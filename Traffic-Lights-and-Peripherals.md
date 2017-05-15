This page describes things that are part of the trafficlights module but are not the Intersection class.

```D
enum LightState
```
Values can be ```GREEN```, ```YELLOW```, or ```RED```.Aliases have been created for convenience. LightState.GREEN = GREEN, etc.

```D
enum UpdateMode
```
Values are ```autoR``` and ```manR```.

## TrafficLight
This class represents a traffic light. It inherits from CTile in the renderer module.

```D
this(string name, ScreenCoordinate pos)
```
```D
this(string name, int posX, int posY)
```
These overloaded constructors give the light position and names. Color should usually be handled through an Intersection object.

```D
void setState(LightState state)
```
This method takes a light state as an argument and sets the color of the light respectively. This should only be used when the light is not associated with an Intersection object.