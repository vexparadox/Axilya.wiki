Here are some useful things you can do in closedFrameworks.

***

### Get the window size

Using `Runner::getWidth()` and `Runner::getHeight()` to get the window width and height.

### Getting other Entities in the same Scene

When inside a Component attached to an Entity you can access other Entities within the same Scene using their unique identifier.

    getScene()->findEntity("name");
    
This will return an Entity* if it exists.