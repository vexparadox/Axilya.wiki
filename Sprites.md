Most of the time you don't want little coloured squares to represent your Entities. Here you will learn how to animate and texture them.

 ***

# Sprites

Sprite is an abstract class that controls the drawing code. Each Entity has their own Animator which can store lots of different types of Sprites and switch between them on the fly.

You don't have to worry about this, unless you want to, you just have to create sprites, attach them and swap between them to fit your own game!

## StaticSprite

StaticSprite is a type of Sprite that's applied to an Entity to give it a texture, this can be used for when your character is standing still for example.

To create and attach a StaticSprite to an Entity follow below in your Core::setup method:
```C++
    int manStand1ID = resourceManager->addTexture("man_stand1.png)
    StaticSprite* standingSprite = new StaticSprite("man_stand1");
    standingSprite->setTexture(manStand1ID);
    manEntity->addSprite(standingSprite);

    manEntity->setSprite("man_stand1");
    OR
    manEntity->setSprite(standingSprite);
```
A quick overview of what's happening here is as follows:

-We load an image into the RM and save the textureID it returns.

-We then create a new StaticSprite with the name "man_stand1".

-We give it the texture of the image we loaded earlier.

-We can now add the StaticSprite to a predefined Entity(manEntity), it's now been saved in the Entities Animator.

-The slightly more complex part is how we set the current Sprite, this is what will be shown until changed each frame.

-You can use the name you gave the StaticSprite OR a pointer to the StaticSprite.

Using the name to select a Sprite is useful when you've setup multiple different Sprites for an Entity and want to switch between them inside of a Component where it's unlikely (and impractical) to keep pointers to them all.


