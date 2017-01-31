# Dependencies of Axilya
There's currently only a single library needed for Axilya, SDL2. Specifically SDL 2.0.5+

You will need g++ and make.

## OSX:
To install SDL2, use the download available on the [website](https://www.libsdl.org/download-2.0.php).

You need to Runtime Binary version.

Copy the `SDL2.framework` file inside the `.dmg` to `/Library/Frameworks/`.

You can now build using "make".

## Linux (Ubuntu):
Although only tested on Ubuntu based systems this should work regardless.

To install SDL2.0.5, download the tarball from the [website](https://www.libsdl.org/download-2.0.php) and install.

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