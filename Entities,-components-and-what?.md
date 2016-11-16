So you've probably seen `Entity Component System` mentioned a fair bit so far, here I will give a brief overview of what that all means.

For a fully fledged example of how these things interact, see the repository which contains example code.

This is still all a bit in the air so hold on!
***

# Scenes

A `Scene` is a collection of `Entities` and a `World`. Worlds arn't currently fully implemented yet, but `Entities` will be explained further on.

Inside of each `Scene` is an update and draw loop that goes as follows. The `World` will be updated, then `Entities` (this updates their `Components`). Then the `World` will be drawn and then the `Entities`.

To create a scene you simply need to:

```C++
    Scene* s = new Scene();
```

You must now make sure the `Runner` class knows about the `Scene` we've just created.

```C++
    Runner::setCurrentScene(s);
```

Note that the only scene Axilya will clean up when shutting down is the one you've set to current.

# Scene Files

`SceneFiles` are pre-made `Scenes` formatted in an XML file. These will one day be created by a special program, but for the moment they are hand written.

They contain a list of `Entities` with all their properties. This saves you from doing lots of hard coding and recompiling for small changes.

You can see an example of a `SceneFile` inside the `/data/` folder of this repository.

They don't currently support custom `Components`.

You can load a `SceneFile` by using:

```C++
    s->parseSceneFile("SceneFile.xml");
```

Remember that all file paths in Axilya are prefixed with `data/`.

To setup `Scenes` without `SceneFiles`, follow the parts covered in `Entities` below.

# Entities

Entity is a broad and philosophical term that basically means `a thing`.

In Axilya, each of these things have other mini-things attached to them, these are called `Components`. `Entities`, at creation, only contain a few simple `Components` like `Transform` and `Renderer`. We'll cover the `Renderer` when we talk about `Sprites`.

The `Transform` is automatically created for you when you make a new `Entity`.

To manually make new `Entity` and add it to a `Scene`, follow below:

```C++
    Entity* e = new Entity("name", 100, 100, 50, 50);
```

We've created an `Entity` called "name" with and `x, y` coordinate of `100, 100` and a `width, height` of `50, 50`.

Right now `e`, our entity, doesn't belong to `Scene` yet so nothing will change when you compile.

```C++
    s->addEntity(e);
```

Trusting that you've added the `Scene`'s update and draw to your loop you will now see a black rectangle on your screen!

## The GameMaster

The `GameMaster` is an `Entity` that's given a special place in the scene, this means we can get instant access to it from anywhere!

The point of a `GameMaster` is to do things like keep score, end the game, start new sequences etc...

To create a `GameMaster` do as follows:

```C++
    Entity* gameMaster = new Entity("game_master");
```

This creates and `Entity` which has no transform information and the name "game_master". 

Note that making `Entities` like this will set it's draw type to NONE. This doesn't matter for the `GameMaster` as it's never drawn.

We can now add this to the `Scene`:

```C++
    s->setGameMaster(gameMaster);
```

The gameMaster is now set! You can access it like so:

```C++
    s->getGameMaster();
```

It's reccomended you add some `Components` to the `GameMaster` that help control the game flow, see the tutorials or example code in the repository.

## Instantiating

You may want to create `Entities` during the game's "runtime". Shooting bullets is a good example of this. 

Currently you can create copies of `Entities` in the `Scene`, soon there will be a `PrefabManager`. This will allow the creation of Entities in a pure data sense, this means you can pre-make a `Entity` with all the "Bullet" components attached and dispatch them during the game.

Instantiating from an Entity or Prefab means it's `Components`, `Renderer`, and `active` status are copied. 

Note that when `Components` are copied, the state of their data isn't copied. They act like new.

You can implement a "deep copy" of the `Component` by implementing your own `clone()` method. See `RigidBody.cpp/hpp` in `/axsrc/` for an example of this.


### From Entity

Instantiating from a `Component`:

```C++
    Entity* copy = owner->getScene()->instantiate("copy_name", owner);
```

This will create a copy of the `Entity` this `Component` is attached to with the name "copy_name" and place it into the scene the `owner` is in.

This works best with objects that randomly move, particles for example.

Instantiating during setup:

```C++
    scene->instantiate("copy_name", otherEntity, new Transform(30, 30, 50, 50));
```

This will create a copy of `otherEntity` with an `x, y` of `30, 30` and `width, height` of `50, 50` and place it into `scene`.

### From Prefab Manager

The `PrefabManager` is a system for saving `Entity Data` to a string. This means the `Entity` is acting like a template or what we call a `Prefab`.

It's reccomended you load the `Prefabs` during the Setup phase.

```C++
    Entity* entityPointer = new Entity("my_prefab", 50, 50, 100, 100);
    entityPointer->addCollider(new BoxCollider());
    prefabManager->addPrefab(entityPointer);
```

The `PrefabManager` is now storing the data for use later. We can use the following to get the `Prefab` and Instantiate it.

```C++
    scene->instantiate("my_prefab_one", prefabManager->getPrefab("my_prefab"));
```

You'll now see a copy of the "my_prefab" in your scene!

# Components

A `Component`, by definition, is a part or element of a larger whole and in closedFrameworks they work in a similar way. Each `Entity` holds a set of `Components` that each do different things each update loop. Some are preset and pre-defined like `Transform` or `RigidBody` but it's easy to create your own!

An example of creating your own can be seen in `myComponents/Entities/RigidBodyMove` in the `/gamesrc/` directory. To define your own component you can set them up as follows:

```C++
    #include <CoreMain.h>
    class myComponent : public CustomComponent<myComponent>{
    public:
    void start(); // Use to setup variables
    void update(); // called every frame, use for logic

    //These methods are only called if the owner has a Collider
    void onCollision(Entity* e); // called when another Entity collides with this
    void onClick(int mouseButton); // called when the Entity is clicked on
    void onHover(); // called when the Entity is hovered over
    };
```

This is your class decleration. You can put your Component's instructions in the `void update()` definition.

Remember that all files in the `/gamesrc/` directory can be included with `<system>` tags.

Note that you don't have to implement all of the virtual methods `Component` gives you.

```C++
    void myComponent::update(){
    owner->getTransform()->getPos().x += 5;
    }
```

The above will access the Component's owner, then the default made Transform component, then the position stored inside it and increase the x value by 5.

`owner` is the Entity that the Component belongs to. Components can store any data and have any methods you like, but only `update()` will be called by the Scene.

There are many useful things you can access inside of a Component. You can get other Components attached to the owner

```C++
    owner->getComponent<OtherComponent>();
```

This will return a pointer to the specific OtherComponent that's attached to the `owner` of both your current Component and OtherComponent.

You can also get other Entities which are in the same Scene as your Component's `owner` using the name you've given them.

```C++
    getScene()->findEntity("OtherEntitiesName");
```

This will return a pointer to the Entity with the given name if it exists.

You can tag these things together!

```C++
    getScene()->findEntity("OtherEntitiesName")->getComponent<OtherComponent>();
```

This will return a pointer to the OtherComponent that's attached to the Entity with the name "OtherEntitiesName"

To add a custom Component to an Entity can use:

```C++
    e->addComponent(new myComponent());
```

## Pre-made Components

### Transform

This Component, as previously mentioned, is automatically attached to every Entity that is made. It contains the position and size of the Entity it is attached to.

```C++
    e->getTransform()->getPos();
    e->getTransform()->getSize();
```

These two methods return `Math::Vector2D` objects.

You can get access to the Transform from an Entity using:

```C++
    e->getTransform();
```

You don't need to worry about creating your own Transform objects.

### RigidBody

`RigidBody` is the `Component` that makes `Entities` interact in the scene. They give `Entities` mass and apply physics to them, also if it has a `Collider` attached it will take that into consideration.

To add a `RigidBody` to an `Entity` you can do the following where `e` is a predefined `Entity`:

```C++
    e->addRigidBody(bool gravity);
```

OR

```C++
    e->addRigidBody(new RigidBody());
```

The RigidBody object takes a bool, this is simply whether gravity will be applied or not. You can change this after construction.

```C++
    e->getRigidBody()->setGravity(bool g);
```

You can get the RigidBody from an Entity using:

```C++
    e->getRigidBody();
```

RigidBodies also have methods that allow the user manipulate the object, this is reccomended in comparison to just changing Transform values.

```C++
    e->getRigidBody()->addForce(4, 4);
    e->getRigidBody()->addForce(Math::Vector2D(4, 4));
```

These will apply a velocity to the Entity whilst still applying physics.

### Box Collider

This is a `Collider`, it's used by `RigidBody` to check when the `Entity` moves but will also act as a barrier without.

To add a `Collider` to an `Entity` do the following:

```C++
    e->addCollider(new BoxCollider());
```

`Entities` can only have one `Collider` at a time, to get the current `Collider` attached use:

```C++
    e->getCollider();
```

`Colliders` have no special methods, they are used by other `Components`.