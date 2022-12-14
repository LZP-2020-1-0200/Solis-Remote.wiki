# Description

Takes control of a `tkinter.Frame` and handles switching its contents

# Methods
- `addScene()` - returns: an `int` corresponding to the created Scene's id  
This method generates a `tkinter.Frame` and assigns an id to it

- `getFrame(id: int)`  
This method returns a `tkinter.Frame` the scene with id of `id`
  - `int`: id - the id of the scene
  - returns: `tkinter.Frame` - the Scene frame

- `switchTo(id:int)`  
Hides the current scene and displays the scene with `id`
  - `int`: id - the id of the scene
