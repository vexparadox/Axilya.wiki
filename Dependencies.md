# Dependencies of Axilya
There's currently only a few libraries needed for Axilya, SDL2 and SDL2_tff. Specifically SDL 2.0.5+

You will need g++, make and unzip. All these come default with the OSX xCode tools.

## OSX:
Use the make command to install SDL2.0.5 and SDL_TTF

```Shell
	sudo make sdl
```

OR

To install manually, download the .dmg files from :
https://www.libsdl.org/download-2.0.php
https://www.libsdl.org/projects/SDL_ttf/

And copy to the /Library/Frameworks/ folder on your machine.

## Linux (Ubuntu):
The makefile doesn't support the install of SDL on Linux, this is mainly because the source files are large and most users would prefer to install manually.

To install SDL2.0.5 manually, download the tarball from the [website](https://www.libsdl.org/download-2.0.php) and install.

```Bash
	curl https://www.libsdl.org/release/SDL2-2.0.5.tar.gz -o sdl2.tar.gz
	tar -xzvf sdl2.tar.gz
	cd SDL2-2.0.5
	./configure
	sudo make install
```
You can replicate these commands for:

* SDL_TTF at https://www.libsdl.org/projects/SDL_ttf/
* SDL_mixer at https://www.libsdl.org/projects/SDL_mixer/

Note the commands above may not work 1:1 on your machine, copy and paste at your own risk!

You should now be able to build Axilya using "make".

## Windows:
Coming soon!