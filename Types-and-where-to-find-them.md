In closedFrameworks there are several Types or pre-defined objects that will come in handy.

You will have to `#include "CoreMain.h` if you've made you own files.

1. [Maths](#maths)
2. [Graphics](#graphics)

***

# Maths
Unless you have `using namespace Math;` you will have to prefix these commands with `Math::`

To access these methods you may also have to `#include "Math.h"`
## Vectors
Vectors are a type of container class that hold either 2 or 3 float values. They contain methods that allows you to manipulate this data as mathematical vectors.

Vectors can be added, subtracted, multiplied and divided by eachother or floats. When using floats, it will apply the action to all the data stored in the Vector.
### 2D Vector
The 2D Vector is used throughout closedFrameworks and is an incredibly useful tool when making games.
	
	Vector2D v;
	Vector2D v(4, 5);

You can either create a 2D Vector blank, this will give it two 0's, or you can create them with values.

### 3D Vector
The 3D Vector is used less than the 2D Vector in closedFrameworks because of the 2D nature of the framework. However, it's still a useful tool to have.

	Vector3D v;
	Vector3D v(5, 2, 3);

You can either create a 3D Vector blank, this will give it three 0's, or you can create them with values.
## Timer
The Timer object can be created, started and reset. It can return the amount of elapsed time in seconds.

	Timer t;
	Timer t(true);

You can create a Timer object with no parameters or with a boolean. If that boolean is true, the clock will start as soon as it is created.

You can get the elapsed time and start a Timer using:

	Timer t;
	t.start();
	float elapsed = t.elapsedTime();
	t.stop();

Using `elapsedTime()` at different stages of the Timers life will return different values:
* After `start()` will return from that start point to this point.
* After `stop()` will return between start and stop points.
* Before `start()` or after `reset()` will return 0.

Reseting the timer will remove all its stored time values and it will act as if never started.

	Timer t;
	t.start();
	float elapsed = t.elapsedTime();
	t.stop();
	t.reset();

# Graphics

