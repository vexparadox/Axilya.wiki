Getting started is as easy as editing the files in the `/gamesrc/` directory. You will never have to edit files outside of here so it's recomended you use this directory for your project folder in Sublime, Atom etc.

### Compiling
To compile, run `make` on the base directory of closedFrameworks. The compiled program should now launch with the example program!

The Makefile uses custom directory inputs, that means that any header file in `/gamesrc/` can be included using system tags:

    #include <CoreMain.h>

This, for example, can be used in any file and any directory in `/gamesrc/`.

### What's included

`/myComponents/` This is a placeholder folder for your custom components.

`/myCore/` This is where your Core is, this controls your main game loop.

`CoreMain.H` is how you can hook into the code base of closedFrameworks, for basic use just include it in any custom files.

`main.cpp` is where you setup your window size, title and desired maximum framerate (coming soon).

    Runner(int width, int height, int frameRate, const char* title, new Core);`

Use the that constructor template. Eg.

    Runner(720, 480, 30, "My Awesome Program", new Core);

***

`/myCore/Core.(hpp/cpp)` is where the user can create variables and declare methods. Also included in here is the pre-made methods owned by the Core. Their names are relatively self explanatory, but here's a brief overview:

`Core(){};` - This is the constructor of the Core, it's not advised to use this to initialise variables or objects in here, use _Setup_.

`void setup();` - This method is run only once at the beginning of the program, use it to build scenes, enitities etc.

`void update();` - This method is run every frame before _draw_, use this to update your scenes.

`void draw();` - This method is run after _update_ every frame. This is where you should draw your scenes.

`void exitCalled();` - This method isn't in the examples, but it will be called when the 'esc' or 'Escape' key is pressed during a frame.

***

`/myComponents/exampleComponent.(hpp/cpp)` This is an example component, it will add a force to the entity it is attached to when directional keys are pressed.



