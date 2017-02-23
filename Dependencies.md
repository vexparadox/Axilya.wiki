# Dependencies of Axilya
There's currently only a single library needed for Axilya, SDL2. Specifically SDL 2.0.5+

You will need g++ and make.

## OSX:
Use the make command to install SDL2.0.5

```Shell
	sudo make sdl
```

## Linux (Ubuntu):
Although only tested on Ubuntu based systems this should work regardless.

Use the make command to install SDL2.0.5

```Shell
	sudo make sdl
```

OR

To install SDL2.0.5 manually, download the tarball from the [website](https://www.libsdl.org/download-2.0.php) and install.

```Bash
	curl https://www.libsdl.org/release/SDL2-2.0.5.tar.gz -o sdl2.tar.gz
	tar -xzvf sdl2.tar.gz
	cd SDL2-2.0.5
	./configure
	make install
```

Note the commands above may not work 1:1 on your machine, copy and paste at your own risk!

You should now be able to build Axilya using "make".

## Windows:
Coming soon!