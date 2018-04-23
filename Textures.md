# Textures

Textures are handles in States via a central id system managed by the engine. There are some basic methods to interact with this system build into the State class itself.

The **getTexture** method returns the texture associated with the specified id in the parameter.

```c++
Texture * getTexture(std::string id);
```

The **loadTexture** function family loads a texture into a specified id. The texture can be either constructed beforehand and passed in or the path can be passed in and the texture handler will manage constructing the texture.

```c++
Texture * loadTexture(std::string id, Texture* tex);
Texture * loadTexture(std::string id, std::string path);
Texture * loadTexture(std::string id, std::string path, TextureType t);
```
The **textureType** enumeration represents the type of texture being passed in, since there are different types of textures such as AnimatedTextures or Tilemaps. It is defined as follows:

```c++
enum TextureType {
	T_DEFAULT,
	T_ANIMATED
};
```

Also, the *loadTexture* functions all return a handle to the reference loaded into the handler, so that the user can easily manage and modify the textures that are loaded.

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