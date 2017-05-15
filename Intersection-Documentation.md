## Intersection API
This page explains all the public methods for use with an instance of the Intersection object.

```D
void lightsFromFile(string filepath)
```
This method parses lights into the internal array of lights from a file specified by the programmer. Each line of your lights file should look like this:

```lightName, xPos, yPos```

lightName can have spaces, and xPos and yPos have to be ints. There are no safeguards from this method so if you try something other than an int, something will break.

```D
void addLight(TrafficLight light)
```
This method takes a light object and adds it to the internal light array.

```D
void setLightState(string name, LightState state)
```
This method takes a string to reference the name of the light you are trying to manipulate, and a LightState enum. Values for LightState include GREEN, YELLOW, and RED.