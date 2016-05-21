So you've probably seen `Entity Component System` mentioned a fair bit so far, here I will give a brief overview of what that all means.


More will be added soon!
***

# Scenes

A Scene is a collection of entities and worlds. Worlds arn't currently implemented but Entities will be explained further on.

Inside of each Scene is an update and draw loop that goes as follows. The World will be updated, then Entities (this updates their Components). Then the World will be drawn and then the Entities.

To create a scene you simply need to:

    Scene s;

And call these in Core::update() and Core::draw() respectively.

    s->update();
    s->draw();

They take no parameters.

# Components

A Component, by definition, is a part or element of a larger whole and in closedFrameworks they work in a similar way. Each Entity holds a set of Components that each do different things each update loop. Some are specific and preset like Transforms or RigidBody but it's easy to create your own!

An example of creating your own can be seen in `exampleComponent` in the `/gamesrc/` directory. To define your own component you can set them up as follows:

    #include "CoreMain.h"
    class myComponent : public Component{
    myComponent(Entity* owner);
    void update();
    };

This is your class decleration. The constructor must pass an Entity* up to the base Component class. You can put your Component's instructions in the `void update()` definition.

    void myComponent::update(){
    owner->getTransform()->getPos().x += 5;
    }

The above will access the Component's owner, then the default made Transform component, then the position stored inside it and increase the x value by 5.
`owner` is the Entity* that is passed in during the Components creation, this signifies the Entity that the Component belongs to. Components can store any data and have any methods you like, but only `update()` will be called by the Scene.

# Entities

Entities is a broad and philosophical term that basically means `a thing`. Each of these things have other mini-things attached to them, these are called Components. Entities, at creation, only contain one simple Component called a Transform.

The Transform is automatically created for you when you make a new Entity.

    Entity* e = new Entity(100, 100, 50, 50);

Right now `e`, our entity, doesn't belong to Scene yet so nothing will change when you compile.

    s->addEntity(e);

Trusting that you've added the Scene's update and draw to your loop you will now see a black rectangle on your screen!