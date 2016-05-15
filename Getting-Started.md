Getting started is as easy as editing the files in the "gamesrc" directory. 

You will be shown with three files, _CoreMain.h_, _Core.cpp_ and _Core.hpp_. Compiling the program now will show a blank white window.
***


_main.cpp_ (in the "cfsrc" directory) is where you setup your window size, title and desired maximum framerate.

    Runner(int width, int height, int frameRate, const char* title, new Core);`

Use the that constructor template. Eg.

    Runner(720, 480, 30, "My Awesome Program", new Core);

***
_Core.hpp_ is where the user can create variables and declare methods. Also included in here is the pre-made methods owned by the Core. Their names are relatively self explanatory, but here's a brief overview:

`Core(){};` - This is the constructor of the Core, it's not advised to use this to initialise variables or objects in here, use _Setup_.

`void setup();` - This method is run only once at the beginning of the program.

`void update();` - This method is run every frame before _draw_, use this to update variables. (Moving your character for example)

`void draw();` - This method is run after _update_ every frame. This is where everything should be rendered. (Showing a characters sprite for example)

`void keyPressed(int key);` - This method is called after _update_ if a key has been pressed. This is an Event so using it to update positions will not be smooth like in _update_. The 'key' integer is the keyCode of the key pressed.

`void keyReleased(int key);` - This method is similar to _keyPressed_ but is called when a key is released.

`void mousePressed(int button);` - This method is, again, called as an Event when a mouse button is pressed during a frame. The 'button' integer is the mouse button that has been pressed, 0 - LMB, 1 - RMB, etc.

`void mouseReleased(int button);` - This method is similar to _mousePressed_ but is called when button is released.

`void exitCalled();` - This method is called when the 'esc' or 'Escape' key is pressed during a frame.

Feel free to remove these methods if you're not going to use them! You can always add them back.