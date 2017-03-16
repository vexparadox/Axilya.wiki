Using Audio in Axilya is easy, there are two ways you can do it, with the ECS system or raw.

## ECS
Using sound with the ECS is easy, first lets load our audio file into the `AXResourceManager` in your main function between `AXWindow::init` and `AXWindow::run`.

```C++
	AXResourceManager* resourceManager = AXResourceManager::getInstance();
	int audioID = resourceManager->addAudioChunk("example.wav");
```

We now have the ID of the audio file stored in `audioID`, we can add this to an `AXEntitys` `AXAudioPlayer`

```C++
	Entity* e = new Entity("box", 0, 0, 10, 10);
	e->getAudioPlayer()->addAudioChunk(audioID, "example_sound");
```

That's it! We can now use the name we gave it `example_sound` to play this else where.

```C++
	void update(){
		owner->getAudioPlayer()->playAudioChunk("example_sound");
	}
```

## Raw
Using audio without the ECS is simple, we need to create an `AXAudioChunk`, load in a file and play it.

```C++
	AXAudioChunk* chunk = new AXAudioChunk("example.wav");
	AXAudio::playAudioChunk(chunk);
```
These methods must be called after `AXWindow::init`