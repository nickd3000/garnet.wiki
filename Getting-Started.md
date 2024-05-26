Overview

## Maven Dependencies
Garnet Framework is packaged as a Jar and made available in Maven Central, and can easily be added as a dependency to your Maven project.
To add Garnet as a dependency, add the following to your pom.xml file
``` xml
<dependency>
    <groupId>io.github.nickd3000</groupId>
    <artifactId>garnet</artifactId>
    <version>0.2.1</version>
</dependency>
```
> Note that this example may not show the current version.


## General Structure of a Garnet App
The following code snippet shows a very simple Garnet-based app that does nothing except create a window and show some debug text.  
The core of every game made with Garnet is a class that extends GarnetApp. This class contains the three main callback functions that the Garnet engine will call throughout the running of the game: init() is called once during startup, and then tick() and draw() are called frequently during the game loop.
In the example below tick() and draw() are empty and don't do anything in order to make a compact example.

In the main() method we create a Garnet object, the parameters of the constructor define the starting window size.
We then create an instance of the GeneralStructure class, the first parameter of which is the Garnet object.
Next we do 3 things:
- garnet.SetApp is called, passing in the GarnetApp based GeneralStructure object
- garnet.init() is called
- garnet.run() is called, which starts the core game loop

``` java
import com.physmo.garnet.Garnet;
import com.physmo.garnet.GarnetApp;
import com.physmo.garnet.graphics.Graphics;

// NOTE: on MacOS we need to add a vm argument: -XstartOnFirstThread
public class GeneralStructure extends GarnetApp {

    public GeneralStructure(Garnet garnet, String name) {
        super(garnet, name);
    }

    public static void main(String[] args) {
        Garnet garnet = new Garnet(400, 400);
        GarnetApp app = new GeneralStructure(garnet, "");
        garnet.setApp(app);
        garnet.init();
        garnet.run();
    }

    @Override
    public void init(Garnet garnet) {
        garnet.getDebugDrawer().setVisible(true);
        garnet.getDebugDrawer().setUserString("message:", "Hello!");
    }

    @Override
    public void tick(double delta) {
    }

    @Override
    public void draw(Graphics g) {
    }
}
```


### Init Function
This is where your setup can be performed. For example, Resources can be loaded, objects can be initialised.

### Tick Function
This is where the game logic is performed. A double value is passed into this method which represents how much time in seconds has passed since the last time tick() was called.  
> If the logic is running at 60 frames per second, then the delta values will be around 0.016, approximately 1/60 of a second.
For most elements of a game that change over time, they should be scaled by this value, for example if a character is moving left by som speed value, you would m multiply the speed value by delta:

``` java
characterXPosition += characterMovementSpeed * delta;
```


### Draw Function
This is where all graphical operation can be requested.  The method is passed the Graphics object which is used to request drawing of sprites and primitives etc.  
The draw function will be called frequently and independently of the logic function.

An example of some primitive drawing methods:
``` java
g.setColor(Utils.rgb(255,0,0,255));
g.drawRect(20, 20, 100, 100);
g.drawCircle(70, 310, 50, 50);
```
