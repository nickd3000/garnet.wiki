## Overview
Most graphic functionality is accessed through the Graphics class, an instance of which is passed to the Draw() method in your GarnetApp derived application.

A simple example which draws an entire texture object at 100,100 on the display:
``` Java
@Override
public void draw(Graphics g) {
    g.drawImage(texture, 100,100);
}
```

Loading Textures

Drawing A Sprite

Drawing Sprites with TileSheets

Primitive Drawing


