Here are some useful things you can do inside of the Core object.

***

### Get the window size

Typing `windowWidth` or `windowHeight` within Core will give you access to the values you set initially in _main_ as integers.

### The status of Events

Inside of Core is a record of if any keys or buttons are being pressed. Use `keyIsPressed` and `mouseIsPressed` to get a boolean of these values.

Along side this you can get the last pressed keyCode `keyCode` or mouse button `mouseButton`.

### Get the mouse position

You can get the mouse position as integers using `mouseX` and `mouseY`. Note that these will both be 0 for the first frame.