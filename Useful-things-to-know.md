Here are some useful things you can do in closedFrameworks.

***

### Get the window size

Using `Runner::getWidth()` and `Runner::getHeight()` to get the window width and height.

### Getting other Entities in the same Scene

When inside a Component attached to an Entity you can access other Entities within the same Scene using their unique identifier.

    getScene()->findEntity("name");

This will return an Entity* if it exists.

### Resource Manager

Mentioned throughout the wiki is usage of the Resource Manager, this is a special class that can be used to re-use textures without using up lots of memory.

Classes where you'll be doing your programming will have a reference to the ResourceManager. To add a texture in Core simply use:

    int textureID = resourceManager->addTexture("path.png");

It's reccomended that you addTextures inside the Core setup.

Tiles and Sprites take textureIDs, returned by the addTexture() method, to set what they will draw.