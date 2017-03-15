Here are some useful things you can do in Axilya.

***

### Get the window size

Using `AXWindow::getWidth()` and `AXWindow::getHeight()` to get the window width and height.

### Get the display size

Using `AXWindow::getDisplayWidth()` and `AXWindow::getDisplayHeight()` to get the window width and height.

### Getting other Entities in the same AXScene

When inside a Component attached to an AXEntity you can access other Entities within the same AXScene using their unique identifier.

```C++
    getScene()->findEntity("name");
```

This will return an AXEntity* if it exists.

### Shutdown?

You can shutdown an Axilya game anytime using:

```C++
	AXWindow::shutdown();
```

This will cleanup the active scene and handle the window for you.

### Resource Manager

Mentioned throughout the wiki is usage of the `ResourceManager`, this is a special class that can be used to re-use textures without using up lots of memory.

Components where you'll be doing your programming will have a reference to the `ResourceManager`. To use it yourself:

```C++
	AXResourceManager* resourceManager = AXResourceManger::getInstance();
    int textureID = resourceManager->addTexture("path.png");
```

It's reccomended that you `addTextures` before the game loop starts.

Note that you cannot load in two images with the same name, this is by design. Once an image called `path.png` has been loaded, other requests to do so will return the already loaded textureID.

`AXTile`s and `AXSprite`s take textureIDs (and less preferably path names), returned by the addTexture() method. This will set what they will draw.

There are various ways to retrieve the data from the `AXResourceManager` however these arn't designed for general use, it's better to allow the inbuilt components deal with the retrieval.