So you've probably seen `Entity Component System` mentioned a fair bit so far, here I will give a brief overview of what that all means.

For a fully fledged example of how these things interact, see the repository which contains example code.

This is still all a bit in the air so hold on!
***

# Scenes

A `AXScene` is a collection of `AXEntities` and a `AXWorld`. Worlds arn't currently fully implemented yet, but `Entities` will be explained further on.

Inside of each `AXScene` is an update and draw loop that goes as follows. The `AXWorld` will be updated, then `AXEntity`s (this updates their `AXComponents`). Then the `AXWorld` will be drawn and then the `AXEntity`s.

To create a scene you simply need to:

```C++
    AXScene* s = new AXScene();
```

You must now make sure the `AXWindow` class knows about the `AXScene` we've just created.

```C++
    AXWindow::setCurrentScene(s);
```

Note that the only scene Axilya will clean up when shutting down is the one you've set to current.

# Entities

AXEntity is a broad and philosophical term that basically means `a thing`.

In Axilya, each of these things have other mini-things attached to them, these are called `AXComponents`. `AXEntities`, at creation, only contain a few simple `AXComponents` like `AXTransform` and `AXRenderer`. We'll cover the `AXRenderer` when we talk about `AXSprites`.

The `AXTransform` is automatically created for you when you make a new `AXEntity`.

To manually make new `AXEntity` and add it to a `AXScene`, follow below:

```C++
    AXEntity* e = new AXEntity("name", 100, 100, 50, 50);
```

We've created an `AXEntity` called "name" with and `x, y` coordinate of `100, 100` and a `width, height` of `50, 50`.

Right now `e`, our entity, doesn't belong to `AXScene` yet so nothing will change when you compile.

```C++
    s->addEntity(e);
```

Trusting that you've added the `AXScene`'s update and draw to your loop you will now see a black rectangle on your screen!

## The GameMaster

The `GameMaster` is an `AXEntity` that's given a special place in the scene, this means we can get instant access to it from anywhere!

The point of a `GameMaster` is to do things like keep score, end the game, start new sequences etc...

To create a `GameMaster` do as follows:

```C++
    AXEntity* gameMaster = new AXEntity("game_master");
```

This creates and `AXEntity` which has no transform information and the name "game_master". 

Note that making `AXEntity`s like this will set it's draw type to NONE. This doesn't matter for the `GameMaster` as it's never drawn.

We can now add this to the `AXScene`:

```C++
    s->setGameMaster(gameMaster);
```

The gameMaster is now set! You can access it like so:

```C++
    s->getGameMaster();
```

It's reccomended you add some `AXComponents` to the `GameMaster` that help control the game flow, see the tutorials or example code in the repository.

## Instantiating

You may want to create `AXEntity`s during the game's "runtime". Shooting bullets is a good example of this. 

Currently you can create copies of `Entities` in the `AXScene`, soon there will be a `PrefabManager`. This will allow the creation of Entities in a pure data sense, this means you can pre-make a `AXEntity` with all the "Bullet" components attached and dispatch them during the game.

Instantiating from an AXEntity or Prefab means it's `Components`, `Renderer`, and `active` status are copied. 

Note that when `Components` are copied, the state of their data isn't copied. They act like new.

You can implement a "deep copy" of the `Component` by implementing your own `clone()` method. See `RigidBody.cpp/hpp` in `/src/` for an example of this.


### From AXEntity

Instantiating from within a `Component`:

```C++
    AXEntity* copy = getScene()->instantiate("copy_name", owner);
```

This will create a copy of the `AXEntity` this `Component` is attached to with the name "copy_name" and place it into the scene the `owner` is in.

This works best with objects that randomly move, particles for example.

Instantiating during setup:

```C++
    scene->instantiate("copy_name", otherEntity, new Transform(30, 30, 50, 50));
```

This will create a copy of `otherEntity` with an `x, y` of `30, 30` and `width, height` of `50, 50` and place it into `scene`.

### From AXPrefabManager

The `AXPrefabManager` is a system for saving `AXEntity Data` to a string. This means the `AXEntity` is acting like a template or what we call a `Prefab`.

It's reccomended you load the `Prefabs` during the Setup phase.

```C++
    AXPrefabManager* prefabManager = AXPrefabManager::getInstance();
    AXEntity* entityPointer = new AXEntity("my_prefab", 50, 50, 100, 100);
    entityPointer->addCollider(new AXBoxCollider());
    prefabManager->addPrefab(entityPointer);
```

The `AXPrefabManager` is now storing the data for use later. We can use the following to get the `Prefab` and Instantiate it.

```C++
    scene->instantiate("my_prefab_one", prefabManager->getPrefab("my_prefab"));
```

You'll now see a copy of the "my_prefab" in your scene!

# Components

A `AXComponent`, by definition, is a part or element of a larger whole and in closedFrameworks they work in a similar way. Each `AXEntity` holds a set of `Components` that each do different things each update loop. Some are preset and pre-defined like `AXTransform` or `AXRigidBody` but it's easy to create your own!

An example of creating your own can be seen in `Examples/BasicComponent/`. To define your own component you can set them up as follows:

```C++
    #include <Axilya/AXMain.h>
    class myComponent : public AXCustomComponent<myComponent>{
    public:
    void start(); // Use to setup variables
    void update(); // called every frame, use for logic

    //These methods are only called if the owner has a Collider
    void onCollision(AXEntity* e, int direction); // called when another AXEntity collides with this
    //or if the direction isn't important
    void onCollision(AXEntity* e);
    void onClick(int mouseButton); // called when the AXEntity is clicked on
    void onHover(); // called when the AXEntity is hovered over
    };
```

This is your class decleration. You can put your Component's instructions in the `void update()` definition.

Note that you don't have to implement all of the virtual methods `AXComponent` gives you.

```C++
    void myComponent::update(){
    transform->getPosition().x += 5;
    }
```

The above will access the AXComponent's owner, then the default made AXTransform component, then the position stored inside it and increase the x value by 5. (Note that it's not recomended to move entities this way, see the `moveEntity` method)

`owner` is the AXEntity that the AXComponent belongs to. AXComponents can store any data and have any methods you like, but only `update()` will be called by the AXScene.

There are many useful things you can access inside of a Component. You can get other Components attached to the owner

```C++
    owner->getComponent<OtherComponent>();
```

This will return a pointer to the OtherComponent that's attached to the `owner`, or it will return `nullptr` if it can't be found.

You can also get other `AXEntity`s which are in the same `AXScene` as your AXComponent's `owner` using the name you've given them.

```C++
    getScene()->findEntity("OtherEntitiesName");
```

This will return a pointer to the AXEntity with the given name if it exists.

You can tag these things together!

```C++
    getScene()->findEntity("OtherEntitiesName")->getComponent<OtherComponent>();
```

This will return a pointer to the OtherComponent that's attached to the AXEntity with the name "OtherEntitiesName"

To add a custom `AXComponent` to an `AXEntity` can use:

```C++
    e->addComponent(new myComponent());
```

## Pre-made Components

### AXTransform

This `AXComponent`, as previously mentioned, is automatically attached to every `AXEntity` that is made. It contains the position and size of the `AXEntity` it is attached to.

```C++
    e->getTransform()->getPos();
    e->getTransform()->getSize();
```

These two methods return `AXVector2D` objects.

You can get access to the `AXTransform` from an `AXEntity` using:

```C++
    e->getTransform();
```

You don't need to worry about creating your own `AXTransform` objects.

### AXRigidBody

`AXRigidBody` is the `AXComponent` that makes `AXEntity`s interact in the scene. They give `AXEntity`s mass and apply physics to them, also if it has a `AXCollider` attached it will take that into consideration.

To add a `AXRigidBody` to an `AXEntity` you can do the following where `e` is a predefined `AXEntity`:

```C++
    e->addRigidBody(bool gravity);
```

OR

```C++
    e->addRigidBody(new AXRigidBody());
```

The `AXRigidBody` object takes a bool, this is simply whether gravity will be applied or not. You can change this after construction.

```C++
    e->getRigidBody()->setGravity(bool g);
```

You can get the `AXRigidBody` from an `AXEntity` using:

```C++
    e->getRigidBody();
```

AXRigidBodies also have methods that allow the user manipulate the object, this is reccomended in comparison to just changing Transform values.

```C++
    e->getRigidBody()->addForce(4, 4);
    e->getRigidBody()->addForce(Math::Vector2D(4, 4));
```

These will apply a velocity to the `AXEntity` whilst still applying physics.

### AXBoxCollider

This is a `AXCollider`, it's used by `AXRigidBody` to check when the `AXEntity` moves but will also act as a barrier without.

To add a `AXCollider` to an `AXEntity` do the following:

```C++
    e->addCollider(new AXBoxCollider());
```

`AXEntity`s can only have one `AXCollider` at a time, to get the current `AXCollider` attached use:

```C++
    e->getCollider();
```

`AXColliders` have no special methods, they are used by other `AXComponents`.