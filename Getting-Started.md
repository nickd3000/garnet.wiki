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


## Init Function

## Tick Function

## Draw Function