You can get the status of Keyboard and Mouse Inputs using the static Input class.

***

### Keys

Using the Input class you can get access to the pressed status of keys A-Z, Space and Arrow Keys using the static Input class.

```C++
    Input::getValue("W");  //gets the status of the W keys
    Input::getValue("RIGHT"); //gets the status of the Right Arrow Keyboard
```

### Game Controllers

Axilya supports up to 4 game controllers to be attached at once, it also supports hot swapping.

```C++
    Input::getValue("GC1_ A");  // get the status of the first game controllers A button
    Input::getValue("GC2_LEFTSTICK_Y"); // get the value of the second game controllers left stick y position
```

### Mouse Input

You can also get the status of the Mouse:

```C++
    Input::mouseIsPressed; // returns if a button is clicked
    Input::mouseButton; // returns the last pressed mouse button
```

You can also get the cursor position within your game

```C++
    Input::mouseX;
    Input::mouseY;
```

Remember it's not recommended to do click detection on inside of your Component's update, use the inbuilt virtual methods provided by Component.

```C++
    virtual void onClick(int mouseButton); // is called when the parent entity is clicked on
    virtual void onHover(); //is called when the cursor is ontop of the parent entity
```

Note that these methods are only called if a Collider is present.


# Input Table

| Name  | Identifier  | Values | Notes |
|:-:|:-:|:-:|:-:|
|   | SPACE  |   |   |
|   | A  | 0-1  |   |
|   | B  | 0-1  |   |
|   | C  | 0-1  |   |
|   | D  | 0-1  |   |
|   | E  | 0-1  |   |
|   | F  | 0-1  |   |
|   | G  | 0-1  |   |
|   | H  | 0-1  |   |
|   | I  | 0-1  |   |
|   | J  | 0-1  |   |
|   | K  | 0-1  |   |
|   | L  | 0-1  |   |
|   | M  | 0-1  |   |
|   | N  | 0-1  |   |
|   | O  | 0-1  |   |
|   | P  | 0-1  |   |
|   | Q  | 0-1  |   |
|   | E  | 0-1  |   |
|   | S  | 0-1  |   |
|   | T  | 0-1  |   |
|   | U  | 0-1  |   |
|   | V  | 0-1  |   |
|   | W  | 0-1  |   |
|   | X  | 0-1  |   |
|   | Y  | 0-1  |   |
|   | Z  | 0-1  |   |
|   | 1  | 0-1  |   |
|   | 2  | 0-1  |   |
|   | 3  | 0-1  |   |
|   | 4  | 0-1  |   |
|   | 5  | 0-1  |   |
|   | 6  | 0-1  |   |
|   | 7  | 0-1  |   |
|   | 8  | 0-1  |   |
|   | 9  | 0-1  |   |
|   | RIGHT  | 0-1  |   |
|   | LEFT  | 0-1  |   |
|   | DOWN  | 0-1  |   |
|   | UP  | 0-1  |   |
|   | ENTER  | 0-1  |   |
|   | TAB  | 0-1  |   |
|   | LCTRL  | 0-1  |   |
|   | LSHIFT  | 0-1  |   |
|   | LALT  | 0-1  |   |
|   | RCTRL  | 0-1  |   |
|   | RALT  | 0-1  |   |
|   | RSHIFT  | 0-1  |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |