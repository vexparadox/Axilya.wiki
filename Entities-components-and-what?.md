So you've probably seen `Entity Component System` mentioned a fair bit so far, here I will give a brief overview of what that all means.

***

# Scenes

A Scene is a collection of entities and worlds. Worlds arn't currently implemented but Entities will be explained further on.

Inside of each Scene is an update and draw loop that goes as follows. Worlds will be updated, then Entities (this updates their Components). Then the Worlds will be drawn and then the Entities.

To create a scene you simply need to:

    Scene s;

And call these in Core::update() and Core::draw() respectively.

    s->update();
    s->draw();

They take no parameters.

# Entities

Entities is a broad and philosophical term that basically means `a thing`. Each of these things have other mini-things attached to them, these are called Components. Entities, at creation, only contain one simple Component called a Transform.

A Transform is simple(for now), it holds a XY position and it's size. This is automatically created for you when you make a new entity.

    Entity* e = new Entity(100, 100, 50, 50);

Right now `e`, our entity, doesn't belong to Scene yet so nothing will change when you compile.

    s->addEntity(e);

Trusting that you've added the Scene's update and draw to your loop you will now see a black rectangle on your screen!