So now you want to draw something on your window! 

These don't strictly fit into the new Entity Component System but they are still included with Axilya.

Note that if you don't have `using namespace AXGraphics;` you will have to prefix these methods with `AXGraphics::` and you will have to `#include <Axilya/AXMain.h>` if you've made you own files.

All methods that draw things must be called in the `draw()` portion of the game loop.

1. [Colours](#colours)
2. [Shapes](#shapes)
3. [Images](#images)

***

# Colours
Colour objects in Axilya hold 4 float values ranging from 0-255: red, green, blue and alpha. These should technically be covered under Types, but here's how to create one.

```C++
	Colour c(0, 0, 0, 255);
```

This will create a colour that is opaque black.

### Backgrounds
If you want to change the background using a Colour object, it can be done as follows.

```C++
	Colour c(0, 0, 0, 255);
	setBackground(c);
```

Your window background should now be an opaque black. Note that this method has several versions and the creation of a Colour object isn't needed.

The effects of this method will last until they're changed, it does not have to be called ever frame.

### Filling Shapes
Soon you'll learn how to draw shapes, but first lets cover filling them with colour! The default colour, if you don't change it, will be an opaque black like we created above. But what if you wanted green?

```C++
	Colour c(0, 255, 0, 255);
	fill(c);
```

All shapes (AND IMAGES!) drawn after this method call will be green! Yay! This is similar to setting the background in that once it has been set it will not change.

### Clearing your fill
To go back to a transparent white (useful for when you don't want your images coloured), you can simply call:

```C++
	clearFill();
```

# Shapes
Some basic shapes you can draw. The types (Rect, Ellipse, Polygon etc..) will be covered in the Type part of the wiki.
### Rectangles
A simple shape that has lots of uses, it can be drawn in a number of ways.

```C++
    void drawRect(Rect r);
    void drawRect(Math::Vector2D v1, float w, float h);
    void drawRect(float x, float y, float w, float h);
```

* Using a Rect object
* A Vector, width and height
* A x,y pair, width and height

### Ellipses
A complex shape that can be expensive to draw, avoid using them in large numbers.

```C++
    void drawEllipse(Ellipse e);
    void drawEllipse(Math::Vector2D cp, float xR, float yR);
    void drawEllipse(Math::Vector2D cp, float r);
    void drawEllipse(float x, float y, float xR, float yR);
    void drawEllipse(float x, float y, float r);
```

* Using an Ellipse object
* A Vector, x radius, y radius
* A Vector, radius
* A x,y pair, x radius and y radius
* A x,y pair, radius

### Triangles
The easiest shape for Axilya to draw, go wild with these.

```C++
    void drawTriangle(Triangle t);
    void drawTriangle(Math::Vector2D v1, Math::Vector2D v2, Math::Vector2D v3);
    void drawTriangle(float x1, float y1, float x2, float y2, float x3, float y3);
```
* Using a Triangle object
* 3 Vectors, one for each corner
* 3 x,y pairs, one for each corner

### Polygons
These allows you to draw any shape you please!

```C++
    void drawPoly(Polygon p);
    void drawPoly(std::vector<Math::Vector2D> v);
```

* Using a Polygon object
* A std::vector of Vectors, each one is a point on the polygon

# Images
Probably the most useful drawing tool in Axilya. To draw an image you must have an Image object and a ".png" file in the data/ folder. 

```C++
	Image i;
	Image i("file path/img.png");
```

You can either have an empty Image object and load data into it later, or you can construct it with a path that will load on its creation.

You now need to load an image into your Image object! (unless you have already passed in a path)

`loadImage(std::string)` automatically prefixes the path you put in with "data/"

```C++
	Image i;
	i.loadImage("file path/img.png");
```

`loadImage(std::string)` will return a boolean of if it succesfully loaded or not. You can now draw the image using a variety of methods.

```C++
    void draw(Math::Vector2D v, float w, float h);
    void draw(float x, float y, float w, float h);
    void draw(Math::Vector2D v);
    void draw(float x, float y);
```

* With a Vector, width and height
* A x,y pair, width and height
* A Vector
* A x,y pair

Note that if you draw without a width or height it will draw at the image's original size.

```C++
	Image i;
	i.loadImage("file path/img.png");
	i.draw(0, 0);
```

This will draw the loaded image in the top left corner at its original size.