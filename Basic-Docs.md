## Example Program
The api currently only supports interacting with the traffic light objects as a part of the intersection object through the intersection methods. 
Here's a basic program:
```D
int main(string[] args)
{
    auto direction = new Intersection();
    direction.lightsFromFile("lights.txt");
    direction.setLightState("North", RED);
    direction.setLightState("South", RED);
    for(int i = 0; i < 21; i++)
    {
        direction.setLightState("East", GREEN);
        direction.setLightState("West", GREEN);
        delay(6);
        direction.setLightState("East", YELLOW);
        direction.setLightState("West", YELLOW);
        delay(2);
        direction.setLightState("East", RED);
        direction.setLightState("West", RED);
        delay(2);
        direction.setLightState("North", GREEN);
        direction.setLightState("South", GREEN);
        delay(6);
        direction.setLightState("North", YELLOW);
        direction.setLightState("South", YELLOW);
        delay(2);
        direction.setLightState("North", RED);
        direction.setLightState("South", RED);
        delay(2);
    }
    return 0;
}
```
And the file I read the lights out of:
```
North, 22, 5
South, 22, 20
East, 4, 10
West, 44, 10
```
I haven't figured out ConsoleD event handling yet, so that program runs until you close the terminal. The intersection object renders itself every time you call setightState(), unless you use setUpdateMode() to change the update mode. In this case I'm just using the automatic UpdateMode. More info on that can be found in the Intersection and Renderer docs.