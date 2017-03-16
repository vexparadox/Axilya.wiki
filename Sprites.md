Most of the time you don't want little coloured squares to represent your Entities. Here you will learn how to animate and texture them.

 ***

# AXSprites

`AXSprite` is an abstract class that controls the drawing code. Each `AXEntity` has their own `AXRenderer` which can store lots of different types of Sprites and switch between them on the fly.

You don't have to worry about this, unless you want to, you just have to create sprites, attach them and swap between them to fit your own game!

## AXStaticSprite

`AXStaticSprite` is a type of `AXSprite` that's applied to an `AXEntity` to give it a texture, this can be used for when your character is standing still for example.

To create and attach a `AXStaticSprite` to an `AXEntity` before you call AXWindow::run.

```C++
    AXStaticSprite* standingSprite = new AXStaticSprite("man_stand1.png");
    manEntity->getRenderer()->addSprite(standingSprite, "man_stand1");
```

A quick overview of what's happening here is as follows:

- We then create a new `AXStaticSprite` with the filename "man_stand1.png"

- We can now add the `AXStaticSprite` to a predefined `AXEntity`'s renderer with the name "man_stand1". This `Sprite` will now be drawn in place of a rectangle.

To see how to swap which sprite is being displayed, see Swapping Sprites.

## AXAnimatedSprite

`AXAnimatedSprite` is a type of `AXSprite` that's applied to an `AXEntity` to give it an animation. An animation is simply a cycle of slightly differing images being shown at such speed that it tricks our brain to see motion.

To create and attach an `AXAnimatedSprite` to an `AXEntity` follow below where you setup scenes:

```C++
    AXAnimatedSprite* runningSprite = new AXAnimatedSprite(5);
    runningSprite->addTexture("man_run_right1.png");
    runningSprite->addTexture("man_run_right2.png");
    runningSprite->addTexture("man_run_right3.png");
    runningSprite->addTexture("man_run_right4.png");
    manEntity->getRenderer()->addSprite(runningSprite, "man_run_right");
```

Let's go through what's happening here.

- We create an `AXAnimatedSprite` with a `frameLength` of 5.

- The `frameLength` defines how many frames each texture will be shown for.

- We then add 4 textures to the `runningSprite`, they are shown in the order they are added.

- We now add the `AXSprite` to the `manEntity` with the name `man_run_right`.

When the game runs, you'll see the renderer cycling through the 4 textures we've added.

You'll notice it will loop continuously and will have "replaced" any previous sprites we've added to this AXEntity.

## Swapping Sprites

Once you've added a few sprites you'll probably want to change which ones are being shown at certain times in your game. We'll use the two example AXSprites we've made further up this page.

To swap between AXSprites during runtime we need to place the code in a `AXComponent` and remember the name we gave them. By using the name we don't have to hold onto instances of each Sprite (imagine if you have 20+), but just remember their names.

Let's say we want to show the `runningSprite` when we press Right and the `standingSprite` when we're not. Note that the order you added the `AXSprites` to the `AXEntity` does not matter.

Inside of the `update` method of a `AXComponent` that's attached to an `AXEntity` that has both of these sprites we can put the following code:

```C++
    if(AXInput::getValue("RIGHT")){
    owner->getRenderer()->setSprite("man_run_right");
    }else{
    owner->getRenderer()->setSprite("man_stand1");
    }
```

Let's go over what's happening.

- We check if the Right arrow key is being pressed.

- If it is, we set the current sprite to "man_run_right". The `AXAnimatedSprite` we created earlier in the setup.

- If it's not, we set the current sprite to "man_stand1". The `AXStaticSprite` we created earlier in setup.