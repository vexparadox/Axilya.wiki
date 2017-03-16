So now you want to draw something on your window! 

These don't strictly fit into the new Entity Component System but they are still included with and used by Axilya.

Note that if you don't have `using namespace AXGraphics;` you will have to prefix some of these methods with `AXGraphics::` and you will have to `#include <Axilya/AXMain.h>` if you've made you own files.

All methods that draw things must be called in the `draw()` portion of the game loop.

1. [Colours](#colours)
2. [Shapes](#shapes)
3. [Images](#images)

***

# AXColour
Colour objects in Axilya hold 4 float values ranging from 0-255: red, green, blue and alpha. These should technically be covered under Types, but here's how to create one.

```C++
	AXColour c(0, 0, 0, 255);
```

This will create a colour that is opaque black.

### Backgrounds
If you want to change the background using a `AXColour` object, it can be done as follows.

```C++
	AXColour c(0, 0, 0, 255);
	setBackground(c);
```

Your window background should now be an opaque black. Note that this method has several versions and the creation of a `AXColour` object isn't needed.

The effects of this method will last until they're changed, it does not have to be called ever frame.

### Filling Shapes
Soon you'll learn how to draw shapes, but first lets cover filling them with colour! The default colour, if you don't change it, will be an opaque black like we created above. But what if you wanted green?

```C++
	AXColour c(0, 255, 0, 255);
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
### AXRectangles
A simple shape that has lots of uses, it can be drawn in a number of ways.

```C++
    void drawRect(AXRect r);
    void drawRect(AXVector2D v1, float w, float h);
    void drawRect(float x, float y, float w, float h);
```

* Using a AXRect object
* A Vector, width and height
* A x,y pair, width and height

### AXEllipses
A complex shape that can be expensive to draw, avoid using them in large numbers.

```C++
    void drawEllipse(AXEllipse e);
    void drawEllipse(AXVector2D cp, float xR, float yR);
    void drawEllipse(AXVector2D cp, float r);
    void drawEllipse(float x, float y, float xR, float yR);
    void drawEllipse(float x, float y, float r);
```

* Using an AXEllipse object
* A Vector, x radius, y radius
* A Vector, radius
* A x,y pair, x radius and y radius
* A x,y pair, radius

### AXTriangles
The easiest shape for Axilya to draw, go wild with these.

```C++
    void drawTriangle(AXTriangle t);
    void drawTriangle(AXVector2D v1, AXVector2D v2, AXVector2D v3);
    void drawTriangle(float x1, float y1, float x2, float y2, float x3, float y3);
```
* Using a AXTriangle object
* 3 Vectors, one for each corner
* 3 x,y pairs, one for each corner

### AXPolygons
These allows you to draw any shape you please!

```C++
    void drawPoly(Polygon p);
    void drawPoly(std::vector<Math::Vector2D> v);
```

* Using a Polygon object
* A std::vector of Vectors, each one is a point on the polygon

# AXTextures
Probably the most useful drawing tool in Axilya. To draw an image you must have an `AXTexture` object and a ".png" file in the data/ folder. If you want to attach `AXTextures`
 to an `AXEntity` see `AXSprites`

```C++
	AXTexture tex;
	AXTexture tex("file path/img.png");
```

You can either have an empty `AXTexture` object and load data into it later, or you can construct it with a path that will load on its creation.

You now need to load an image into your `AXTexture` object! (unless you have already passed in a path)

`loadImage(std::string)` automatically prefixes the path you put in with "data/"

```C++
	AXTexture tex;
	tex.loadImage("file path/img.png");
```

`loadImage(std::string)` will return a boolean of if it succesfully loaded or not. You can now draw the image using a variety of methods.

```C++
    void drawTexture(AXTexture* texture, float x, float y, float w, float h);
    void drawTexture(AXTexture* texture, float x, float y);
    void drawTexture(AXTexture* texture, AXVector2D v, float w, float h);
    void drawTexture(AXTexture* texture, AXVector2D v);

```

* A texture x,y width, height
* A texture x,y
* A texture a vector position
* A texture a vector position width, height

Note that if you draw without a width or height it will draw at the image's original size.

```C++
	AXTexture tex;
	tex.loadImage("file path/img.png");
	AXGraphics::drawTexture(&tex, 0, 0);
```

This will draw the loaded image in the top left corner at its original size.