# States

States are the backbone of the engine, they determine all of the logic in the actual game. There is a base class that every state should extend so it can be stored in the StateManager.

The StateManager class should never be directly handled by the user, every function is wrapped in some call from where it should be used. The base State class provides all the methods needed to change states, namely the changeState, addState, quitTopState, and exit functions.

States are stored in a stack, which means states can be easily added onto the game and removed accordingly while not affecting other states. There is by default a pause and resume function in the state base class, but they are not implemented.

Generally, you would want to implement all the functions of a state yourself so there is no ambiguity as to the behavior of the State, below is a sample header.

```c++
class Game : public State {
public:
	Game();
	~Game();

	void init();
	void cleanup();
	void pause();
	void resume();
	void update();
	void render();
};
```

### Delta time

The State class has an integer named **delta**. This value contains the difference in time between each update, and can be used in any time sensitive calculations used by the game. There aren't any wrapper functions around it, so it should be directly read from but the game state should never directly modify this variable. This rule isn't enforced so it is something to be careful of.

***

## Additional Functions

The state class also provides some methods to interact with any GameObject that might be in the state, namely the following functions:

```c++
// updates the provided game object with the 
// internal delta time tracked by the state
void updateGameObject(GameObject& obj);

// renders the provided game object at at 
// coordinates assuming there is no camera
void renderGameObject(GameObject& obj) const;

// renders the provided game object at the specified 
// camera positions and game object positions
void renderGameObject(GameObject& obj, int camX, int camY) const;
```

## Text

There are some basic methods to create text within the state class. First, the *createFont* function will initialize a font to be used later to create a text texture:
```c++
void createFont(const std::string& name, const std::string& path, int size) const;
```
Then, the *getTextTexture* function will return an *SDL_Texture* created from a previously initialized font:
```c++
SDL_Texture * getTextTexture(const std::string& text, const std::string font, SDL_Color colour) const;
```
The SDL_Texture that was returned can be used to initialize a Texture object to easily handle things like alpha / colour modulation etc...

## Changing States

There are basic methods to change the state of the engine from within a state itself. The states are held in a stack, so the functions are designed around that implmentation:

```c++
void changeState(std::unique_ptr<State> state);
void addState(std::unique_ptr<State> state);
void quitTopState();
```