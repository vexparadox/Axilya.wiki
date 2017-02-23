Getting started is as easy as downloading the repository, compiling and installing. All of this can be done in a few commands.

```Shell
	git clone https://github.com/vexparadox/axilya
	cd Axilya
	sudo make all
```

This process will take a while, once it's complete Axilya and the correct version of SDL2 will have been installed.

You can now start creating your own projects! Take a look inside the `Examples` directory for code ranging from completely beginner to intermediate. There's also an xCode example that can be copied.

The library acts like a normal C styled library, just call the methods and it will work.


## Initialising and running a window

```C++
	#include <Axilya/AXMain.h>
	int main(int argv, char* argv[]){
	AXWindow::init(720, 480, AX_WINDOWED, "My Window");

	return AXWindow::run();
	}
```

There's a slightly outdated video on how to build Pong here: https://youtu.be/XdecnBUMr_I