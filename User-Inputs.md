You can get the status of Keyboard and Mouse Inputs using the static AXInput class.

***

### Keys

Using the AXInput class you can get access to the pressed status of keys A-Z, Space and Arrow Keys using the static Input class.

```C++
    AXInput::getValue("W");  //gets the status of the W keys
    AXInput::getValue("RIGHT"); //gets the status of the Right Arrow Keyboard
```

### Game Controllers

Axilya supports up to 4 game controllers to be attached at once, it also supports hot swapping.

```C++
    AXInput::getValue("GC1_ A");  // get the status of the first game controllers A button
    AXInput::getValue("GC2_LEFTSTICK_Y"); // get the value of the second game controllers left stick y position
```

### Mouse Input

You can also get the status of the Mouse:

```C++
    AXInput::mouseIsPressed; // returns if a button is clicked
    AXInput::mouseButton; // returns the last pressed mouse button
```

You can also get the cursor position within your game

```C++
    AXInput::mouseX;
    AXInput::mouseY;
```

Remember it's not recommended to do click detection on inside of your Component's update, use the inbuilt virtual methods provided by Component.

```C++
    virtual void onClick(int mouseButton); // is called when the parent entity is clicked on
    virtual void onHover(); //is called when the cursor is ontop of the parent entity
```

Note that these methods are only called if a AXCollider is present.


# Input Table

| Name  | Identifier  | Values |
|:-:|:-:|:-:|:-:|
| Space Bar Key  | SPACE  | 0/1  |
| A Key  | A  | 0/1  |   
| B Key  | B  | 0/1  |   
| C Key  | C  | 0/1  |  
| D Key  | D  | 0/1  |   
| E Key  | E  | 0/1  |   
| F Key  | F  | 0/1  |  
| G Key  | G  | 0/1  |  
| H Key  | H  | 0/1  |  
| I Key  | I  | 0/1  |  
| J Key  | J  | 0/1  |  
| K Key  | K  | 0/1  |  
| L Key  | L  | 0/1  |  
| M Key  | M  | 0/1  |  
| N Key  | N  | 0/1  |  
| O Key  | O  | 0/1  |  
| P Key  | P  | 0/1  |  
| Q Key  | Q  | 0/1  |  
| R Key  | R  | 0/1  |  
| S Key  | S  | 0/1  |  
| T Key  | T  | 0/1  |  
| U Key  | U  | 0/1  |
| V Key  | V  | 0/1  |
| W Key  | W  | 0/1  |
| X Key  | X  | 0/1  |
| Y Key  | Y  | 0/1  |
| Z Key  | Z  | 0/1  |
| 1 Key  | 1  | 0/1  |
| 2 Key  | 2  | 0/1  |
| 3 Key  | 3  | 0/1  |
| 4 Key  | 4  | 0/1  |
| 5 Key  | 5  | 0/1  |
| 6 Key  | 6  | 0/1  |
| 7 Key  | 7  | 0/1  |
| 8 Key  | 8  | 0/1  |
| 9 Key  | 9  | 0/1  |
| Right Arrow Key  | RIGHT  | 0/1  |
| Left Arrow Key  | LEFT  | 0/1  |
| Down Arrow Key  | DOWN  | 0/1  |
| Up Arrow Key  | UP  | 0/1  |
| Return Key  | ENTER  | 0/1  |
| Tab Key  | TAB  | 0/1  |
| Left Control Key  | LCTRL  | 0/1  |
| Left Shift Key  | LSHIFT  | 0/1  |
| Left Alt Key  | LALT  | 0/1  |
| Right Control Key  | RCTRL  | 0/1  |
| Right Alt Key  | RALT  | 0/1  |
| Right Shift Key  | RSHIFT  | 0/1  |
| Game Controller1's A Button | GC1_A  | 0/1  |
| Game Controller1's B Button  | GC1_B  | 0/1  |
| Game Controller1's X Button  | GC1_X  | 0/1  |
| Game Controller1's Y Button  | GC1_Y  | 0/1  |
| Game Controller1's Back Button  | GC1_BACK  | 0/1  |
| Game Controller1's Guide Button  | GC1_GUIDE  | 0/1  |
| Game Controller1's Start Button  | GC1_START  | 0/1  |
| Game Controller1's Left Stick Button  | GC1_LEFTSTICK  | 0/1  
| Game Controller1's Right Stick Button  | GC1_RIGHTSTICK  | 0/1  |
| Game Controller1's Left Shoulder Button  | GC1_LEFTSHOULDER  | 0/1  |
| Game Controller1's Right Shoulder Button  | GC1_RIGHTSHOULDER  | 0/1  |
| Game Controller1's DPad Up  | GC1_DUP  | 0/1  |
| Game Controller1's DPad Down  | GC1_DDOWN  | 0/1  |
| Game Controller1's DPad Left  | GC1_DLEFT  | 0/1  |
| Game Controller1's DPad Right  | GC1_DRIGHT  | 0/1  |
| Game Controller1's Left Stick x value  | GC1_LEFTSTICK_X  | -32768 to 32767  |
| Game Controller1's Left Stick y value  | GC1_LEFTSTICK_Y  | -32768 to 32767  |
| Game Controller1's Right Stick x value  | GC1_RIGHTSTICK_X  | -32768 to 32767  |
| Game Controller1's Right Stick y value  | GC1_RIGHTSTICK_Y  | -32768 to 32767  |
| Game Controller1's Right Trigger value  | GC1_TRIGGERRIGHT  | 0 to 32767  |
| Game Controller1's Left Trigger value  | GC1_TRIGGERLEFT  | 0 to 32767  |
| Game Controller2's A Button | GC2_A  | 0/1  |
| Game Controller2's B Button  | GC2_B  | 0/1  |
| Game Controller2's X Button  | GC2_X  | 0/1  |
| Game Controller2's Y Button  | GC2_Y  | 0/1  |
| Game Controller2's Back Button  | GC2_BACK  | 0/1  |
| Game Controller2's Guide Button  | GC2_GUIDE  | 0/1  |
| Game Controller2's Start Button  | GC2_START  | 0/1  |
| Game Controller2's Left Stick Button  | GC2_LEFTSTICK  | 0/1  
| Game Controller2's Right Stick Button  | GC2_RIGHTSTICK  | 0/1  |
| Game Controller2's Left Shoulder Button  | GC2_LEFTSHOULDER  | 0/1  |
| Game Controller2's Right Shoulder Button  | GC2_RIGHTSHOULDER  | 0/1  |
| Game Controller2's DPad Up  | GC2_DUP  | 0/1  |
| Game Controller2's DPad Down  | GC2_DDOWN  | 0/1  |
| Game Controller2's DPad Left  | GC2_DLEFT  | 0/1  |
| Game Controller2's DPad Right  | GC2_DRIGHT  | 0/1  |
| Game Controller2's Left Stick x value  | GC2_LEFTSTICK_X  | -32768 to 32767  |
| Game Controller2's Left Stick y value  | GC2_LEFTSTICK_Y  | -32768 to 32767  |
| Game Controller2's Right Stick x value  | GC2_RIGHTSTICK_X  | -32768 to 32767  |
| Game Controller2's Right Stick y value  | GC2_RIGHTSTICK_Y  | -32768 to 32767  |
| Game Controller2's Right Trigger value  | GC2_TRIGGERRIGHT  | 0 to 32767  |
| Game Controller2's Left Trigger value  | GC2_TRIGGERLEFT  | 0 to 32767  |
| Game Controller3's A Button | GC3_A  | 0/1  |
| Game Controller3's B Button  | GC3_B  | 0/1  |
| Game Controller3's X Button  | GC3_X  | 0/1  |
| Game Controller3's Y Button  | GC3_Y  | 0/1  |
| Game Controller3's Back Button  | GC3_BACK  | 0/1  |
| Game Controller3's Guide Button  | GC3_GUIDE  | 0/1  |
| Game Controller3's Start Button  | GC3_START  | 0/1  |
| Game Controller3's Left Stick Button  | GC3_LEFTSTICK  | 0/1  
| Game Controller3's Right Stick Button  | GC3_RIGHTSTICK  | 0/1  |
| Game Controller3's Left Shoulder Button  | GC3_LEFTSHOULDER  | 0/1  |
| Game Controller3's Right Shoulder Button  | GC3_RIGHTSHOULDER  | 0/1  |
| Game Controller3's DPad Up  | GC3_DUP  | 0/1  |
| Game Controller3's DPad Down  | GC3_DDOWN  | 0/1  |
| Game Controller3's DPad Left  | GC3_DLEFT  | 0/1  |
| Game Controller3's DPad Right  | GC3_DRIGHT  | 0/1  |
| Game Controller3's Left Stick x value  | GC3_LEFTSTICK_X  | -32768 to 32767  |
| Game Controller3's Left Stick y value  | GC3_LEFTSTICK_Y  | -32768 to 32767  |
| Game Controller3's Right Stick x value  | GC3_RIGHTSTICK_X  | -32768 to 32767  |
| Game Controller3's Right Stick y value  | GC3_RIGHTSTICK_Y  | -32768 to 32767  |
| Game Controller3's Right Trigger value  | GC3_TRIGGERRIGHT  | 0 to 32767  |
| Game Controller3's Left Trigger value  | GC3_TRIGGERLEFT  | 0 to 32767  |
| Game Controller4's A Button | GC4_A  | 0/1  |
| Game Controller4's B Button  | GC4_B  | 0/1  |
| Game Controller4's X Button  | GC4_X  | 0/1  |
| Game Controller4's Y Button  | GC4_Y  | 0/1  |
| Game Controller4's Back Button  | GC4_BACK  | 0/1  |
| Game Controller4's Guide Button  | GC4_GUIDE  | 0/1  |
| Game Controller4's Start Button  | GC4_START  | 0/1  |
| Game Controller4's Left Stick Button  | GC4_LEFTSTICK  | 0/1  
| Game Controller4's Right Stick Button  | GC4_RIGHTSTICK  | 0/1  |
| Game Controller4's Left Shoulder Button  | GC4_LEFTSHOULDER  | 0/1  |
| Game Controller4's Right Shoulder Button  | GC4_RIGHTSHOULDER  | 0/1  |
| Game Controller4's DPad Up  | GC4_DUP  | 0/1  |
| Game Controller4's DPad Down  | GC4_DDOWN  | 0/1  |
| Game Controller4's DPad Left  | GC4_DLEFT  | 0/1  |
| Game Controller4's DPad Right  | GC4_DRIGHT  | 0/1  |
| Game Controller4's Left Stick x value  | GC4_LEFTSTICK_X  | -32768 to 32767  |
| Game Controller4's Left Stick y value  | GC4_LEFTSTICK_Y  | -32768 to 32767  |
| Game Controller4's Right Stick x value  | GC4_RIGHTSTICK_X  | -32768 to 32767  |
| Game Controller4's Right Stick y value  | GC4_RIGHTSTICK_Y  | -32768 to 32767  |
| Game Controller4's Right Trigger value  | GC4_TRIGGERRIGHT  | 0 to 32767  |
| Game Controller4's Left Trigger value  | GC4_TRIGGERLEFT  | 0 to 32767  |