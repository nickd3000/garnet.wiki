## Overview

Most input functionality is accessed through the `Input` class, which can be acces through the `Garnet` class.

e.g.

```
int[] mousePos = garnet.getInput().getMouse().getPosition();
```

```
if (garnet.getInput().getKeyboard().getKeyboardState()[InputKeys.KEY_Z]) System.out.println("Z key pressed");
```

## Mouse Input

Mouse related input is handled by the `Mouse` object in the `Input` class.

### Mouse Position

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

To test if a mouse button is currently pressed, the `isButtonPressed` method can be called:

```
public boolean isButtonPressed(int mouseButtonId)
```

To test if a button is newly pressed this frame, another method can be used:

```
public boolean isButtonFirstPress(int mouseButtonId)
```

## Keyboard Input

Keyboard related input is handled by the `Keyboard` object in the `Input` class.

The state of the keyboard and the previous frames' keyboard state can be retrieved as follows:

```
public boolean[] getKeyboardState()
public boolean[] getKeyboardStatePrev()
```

Having access to the state from the previous frame allows checking if a key has been newly pressed or release.

The index of each key is provided in the class InputKeys as a list of static integers:
```
InputKeys.KEY_0 .. KEY_9

InputKeys.KEY_A .. KEY_Z

InputKeys.KEY_LEFT,  KEY_RIGHT etc (Arrow keys)
```

## Actions

The Action system is a helper class provided by the `Input` module to simplify creating actions that represent player inputs, like Move Left, Fire button, menu Button etc.

By default, the set of action keys is set up to use the arrows keys and the Z button for the main fire/action button.

To query if an action has been activated (e.g. the associated key has been pressed) use the following methods in the input class:

```
public boolean isActionKeyPressed(int actionid)
public boolean isActionKeyFirstPress(int actionid)
```

The action ID's are just integers that specify the defined action, like joystick directions, fire buttons, menu, etc and convenience variables are provided in the `InputAction` class:
```
int InputAction.LEFT;
int InputAction.FIRE1;
int InputAction.MENU;
...
```
These are simply integers so you can optionally use your own scheme here.

Actions can be redefined using the following method in the Input class:

```
public void addKeyboardAction(int keyCode, int actionId);
```
This associates a keyboard key with the supplied action, and multiple keys can be associated with the same action, for example the WASD and the arrow keys on the keyboard could both trigger the direction actions at the same time.





