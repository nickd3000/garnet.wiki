## Overview

Most input functionality is accessed through the `Input` class, which can be acces through the `Garnet` class.


## Mouse Input

Mouse related input is handled by the Mouse object in the Input class.

### Mouse Position Information

Mouse coordinates are usually supplied as a two-element array of int or double, depending on the transform applied.

Retrieve the raw mouse coordinates.  
```
public int[] getPosition()
```

Retrieve the mouse coordinates scaled by a value.  
```
public int[] getPositionScaled()
```

Retrieve the mouse coordinates normalised to the size of the screen.
The top left position will be (0,0) the bottom right will be (1,1)  
```
public double[] getPositionNormalised()
```

### Mouse Buttons
Mouse button checks are specified by an integer representing the button, there are helper variables defined in the Mouse class to aid this:
```
Mouse.BUTTON_LEFT;
Mouse.BUTTON_RIGHT;
Mouse.BUTTON_MIDDLE;
```

To test if a mouse button is currently pressed, the isButtonPressed method can be called:
```
public boolean isButtonPressed(int mouseButtonId)
```

To test if a button is newly pressed this frame, another method can be used:
```
public boolean isButtonFirstPress(int mouseButtonId)
```

## Keyboard Input


## Actions
