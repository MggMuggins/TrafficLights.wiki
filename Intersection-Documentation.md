## Intersection API
This page explains all the public methods for use with an instance of the Intersection object.

```D
void addFileLights(string filepath)
```
This method parses lights into the internal array of lights from a file specified by the programmer. Each line of your lights file should look like this:

```lightName, xPos, yPos```

lightName can have spaces, and xPos and yPos have to be ints. There are no safeguards from this method so if you try something other than an int, something will break.

This method throws a new exception if an incorrect path is passed to it. It **will** terminate your program if you pass it an invalid path.

```D
void addLight(TrafficLight light)
```
This method takes a light object and adds it to the internal light array.

```D
void setLightState(string name, LightState state)
```
This method takes a string to reference the name of the light you are trying to manipulate, and a LightState enum. Values for LightState include GREEN, YELLOW, and RED.

```D
void setRenderMode(RenderMode mode)
```
This method sets the RenderMode of the intersection renderer. See the engine documentation for more on this.

```D
void setUpdateMode(UpdateMode mode)
```
Sets the update mode. Options include ```autoR``` and ```manR```. 
autoR calls the update method of the intersection whenever add object is added (via addLight()), or when lights are parsed in from a file (via lightsFromFile()). manR disables rendering every time the lights array is changed, and therefore must be called explicitly by the user. This option is intended for use when there are a large number of lights, or when a lot of state changes happen between delays.

```D
void render()
```
Uses the internal renderer to render all the lights to the screen. This should only be called if the update mode is set to manual.