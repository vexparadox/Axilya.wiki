Getting started is as easy as editing the files in the `/gamesrc/` directory. You will never have to edit files outside of here so it's recomended you use this directory for your project folder in Sublime, Atom etc.

Depending what version you've downloaded (repo/release) you may or may not have some of files mentioned here.
***

## Compiling
To compile (once you've downloaded the depencies), run `make` on the base directory of Axilya. The compiled program should now launch with the example program (or blank window with release)!

The Makefile uses custom directory inputs, that means that any header file in `/gamesrc/**` can be included using system tags:

```C++
    #include <CoreMain.h>
```

This, for example, can be used in any file and any directory in `/gamesrc/`.

### What's included

`/myComponents/` This is a placeholder folder for your custom components. This is not name specific.

`/myCore/` This is where your Core is, this controls your main game loop. This is not name specific.

`CoreMain.h` is how you can hook into the code base of Axilya, for basic use just include it in any custom files.

`main.cpp` is where you setup your window size, title and desired maximum framerate (coming soon).

```C++
    Runner(int width, int height, int frameRate, const char* title, BaseCore* core);`
```

Use the that constructor template. Eg.

```C++
    Runner(720, 480, 30, "My Awesome Program", new Core);
```

## What is a Core?

A Core is like your `main` class. This is a class that inherits from `BaseCore` and can implement all the methods that Axilya will call. These include `draw` and `update` as an example.

If you're using the engine styled code you'll only really have to worry about the `Setup` method, this is where you'll build your `Entities` and `Scenes`. 

If you're using the framework styles code you can make full use of all of the methods.

Example of the two types of code are available in the Axilya repository, `frameworkCore.(hpp/cpp)` shows the framework and `engineCore.(hpp/cpp)` shows the engine.

`/myCore/engineCore.(hpp/cpp)` is where the user can create `Scenes` and their game. Also included in here is the pre-made methods owned by the `Core`. Their names are relatively self explanatory, but here's a brief overview:


### Engine Methods

`void setup();` - This method is run only once at the beginning of the program, use it to build `Scenes`.

### Non-Engine Methods

`Core(){};` - This is the constructor of the Core, it's not advised to use this to initialise variables or objects in here, use _Setup_.

`void update();` - This method is run every frame before _draw_, not used with ECS.

`void draw();` - This method is run after _update_ every frame, not used with ECS.

`void exitCalled();` - This method isn't in the examples, but it will be called when the 'esc' or 'Escape' key is pressed during a frame. 

## Example Code

`/myComponents/Entities/RigidBodyMove.(hpp/cpp)` - This is an example `Component` to be attached to an `Entity`, it will add a force to the `Entity` it is attached to when directional keys are pressed.

`/myComponents/Entities/TransformMove.(hpp/cpp)` - This is an example of moving an `Entity` without a `RigidBody`.

`/myComponents/Tiles/exampleTileComponent.(hpp/cpp)` - This is an example of a `TileComponent` that is attached to a `Tile`.