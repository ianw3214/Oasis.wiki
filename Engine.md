
# Engine Overview

Each game should instantiate the engine somewhat similarly, differing in just the initial state that is created.

```c++
QcE engine;
engine.createWindow("name", 500, 500, false);
engine.setState(std::make_unique<testState>());

while (engine.isRunning()) {
	engine.update();
	engine.render();
}
```

Most SDL initialization is done in the engine constructor and cleanup is done in the destructor, so there is no need to worry about it in the game code.

The **createWindow** function takes parameters: window name, window width, window height, fullscreen(bool).
The setState function sets the initial state to be run by the engine. The states are stored as smart pointers, so they have to be passed in with the format std::make_unique<State>().

The **setRates** function takes 2 integers as arguments to change the tick rates of the game. The first argument determines the new update tick rate, and the second determines the render tick rate. If they are set to negative values, the tick rates will remain unchanged.

# Implementation

The Engine class contains an instance of a **StateManager**, which handles all state logic including initialization, cleanup, updates, transitions etc. The *isRunning*, *update*, and *render* functions are just wrapper calls around the respective functions in the StateManager class.

Most of the other parts of the engine is just to abstract away the more low level SDL calls.