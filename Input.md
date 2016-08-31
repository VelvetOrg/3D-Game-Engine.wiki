# Input
_How to get keyboard and mouse input_


***

In order to receive input events from windows a wrapper class for GLFW. This means that input events are more suitable for making games. The way the class works is that it stores a hashmap (unordered_map) where the key is the inputCode and the value is a struct that holds data about the event.

### Keyboard Input

Always remember to set the GLFW key callback in the init method

`glfwSetKeyCallback(win, Input::keyCallback);`

Once that is done, keyboard events can be found using

`Input::keyEvent foo = Input::getKey(GLFW_KEY_SPACE);`

This will return an 'Input::keyEvent'. This contains bools for whether the key is held, down or released. For example:

`if(Input::geyKey(GLFW_KEY_ESCAPE).down) printf("Key is down");`

`if(Input::geyKey(GLFW_KEY_ESCAPE).held) printf("Key is held");`

`if(Input::geyKey(GLFW_KEY_ESCAPE).released) printf("Key is released");`

Note:


`keyEvent.down // This is called for one frame when the button is pressed down`

`keyEvent.held // This is called for every frame that the key is being held`

`keyEvent.released // This is called for one frame after the key if released`



### Mouse input

Always remember to set the GLFW key callback in the init method

`glfwSetMouseButtonCallback(win, Input::mouseClickCallback);`

`glfwSetCursorPosCallback(win, Input::cursorCallback);`



To find the state of a mouse click the code is the same as with keyboard events. Only a different function is used:
Once again a held, down and released is stored in the mouseEvent class.
Input::mouseEvent foo = Input::getMouseClick(GLFW_MOUSE_LEFT);