Welcome to the Axilya wiki!

This is an attempt of creating a light-weight framework for making games based on an Entity Component System. It currently uses the open source libraries GLFW3, SOIL and libDrawText. It's built to utilise OpenGL.

The project consists of many Core files inside the `/axsrc/` directory that are used by the framework to load, display and update the screen. There's no need to tinker with these files (although feel free) to get things working.

Take a look inside the `/gamesrc/` directory, here you will find and make the files to create your game!

If you've cloned the main repository you'll find lots of example code, this will be explained in Getting Started.

If you've downloaded from the website you'll have a library version, this means faster compilation times and a smaller download. You'll have a blank `engineCore.cpp/hpp` in your `/gamesrc/` directory and a bunch of library header files in the `/axsrc/` directory.

The only header file you'll have to worry about including is `CoreMain.h`.

See Getting Started to learn more or Dependencies to see how to get setup.