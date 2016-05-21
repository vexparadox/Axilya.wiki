Getting started is as easy as editing the files in the "gamesrc" directory. 

You will be shown with three files, _CoreMain.h_, _Core.cpp_ and _Core.hpp_. Compiling the program now will show a blank white window.
***


_main.cpp_ (in the "cfsrc" directory) is where you setup your window size, title and desired maximum framerate(not currently working).

    Runner(int width, int height, int frameRate, const char* title, new Core);`

Use the that constructor template. Eg.

    Runner(720, 480, 30, "My Awesome Program", new Core);

***

_CoreMain.H_ is how you can hook into the code base of closedFrameworks, for basic use just include it in any custom files.

_Core.hpp_ is where the user can create variables and declare methods. Also included in here is the pre-made methods owned by the Core. Their names are relatively self explanatory, but here's a brief overview:

`Core(){};` - This is the constructor of the Core, it's not advised to use this to initialise variables or objects in here, use _Setup_.

`void setup();` - This method is run only once at the beginning of the program, use it to build scenes, enitities etc.

`void update();` - This method is run every frame before _draw_, use this to update your scenes.

`void draw();` - This method is run after _update_ every frame. This is where you should draw your scenes.

`void exitCalled();` - This method is called when the 'esc' or 'Escape' key is pressed during a frame.

Feel free to remove these methods if you're not going to use them! You can always add them back.