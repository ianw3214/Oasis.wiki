# *THIS PAGE IS OUTDATED*

From within a State, there are some basic functions that provide an interface to user input. 

**showCursor** takes a boolean parameter and shows/hides the cursor depending on the parameter.

```c++
void showCursor(bool show) const;
```

**keyPressed** take a scancode as a parameter and outputs a boolean representing whether the specified key is currently pressed.

```c++
bool keyPressed(SDL_Scancode key) const;
```

**keyDown** takes a scancode as a parameter and outputs a boolean representing whether the specified key was pressed at the exact frame the function is called.

```c++
bool keyDown(SDL_Scancode key) const;
```

**keyUp** takes a scancode as a parameter and outputs a boolean representing whether the specified key was released at the exact frame the function is called.

```c++
bool keyUp(SDL_Scancode key) const;
```

**getMouseX** and **getMouseY** simply returns the x and y positions of the mouse.

```c++
int getMouseX() const;
int getMouseY() const;
```

**leftMousePressed** returns true if the left mouse button is pressed at the exact same frame that the function was called, and false otherwise.

```c++
bool leftMousePressed() const;
bool rightMousePressed() const;
```

**getMouseReleased** returns true if the mouse is released at the exact same frame that the function was called, and false otherwise.

```c++
bool getMouseRelease() const;
```

**getMouseDown** returns true if the mouse is pressed or held, and false otherwise.

```c++
bool getMouseDown() const;
```