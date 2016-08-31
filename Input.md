# Input
_How to get keyboard and mouse input_


***

In order to receive input events from windows a wrapper class for GLFW. This means that input events are more suitable for making games. The way the class works is that it stores a hashmap (unordered_map) where the key is the inputCode and the value is a struct that holds data about the event.

### Examples:

Always remember to set the GLFW key callback in the init method
glfwSetKeyCallback(win, Input::keyCallback);
glfwSetMouseButtonCallback(win, Input::mouseClickCallback);
glfwSetCursorPosCallback(win, Input::cursorCallback);

Once that is done, keyboard events can be found using
Input::keyEvent foo = Input::getKey(GLFW_KEY_SPACE);

This will return an 'Input::keyEvent'. This contains bools for whether the key is held, down or released. For example:
if(Input::geyKey(GLFW_KEY_ESCAPE).down) printf("Key is down");
if(Input::geyKey(GLFW_KEY_ESCAPE).held) printf("Key is held");
if(Input::geyKey(GLFW_KEY_ESCAPE).released) printf("Key is released");


Note:
keyEvent.down // This is called for one frame when the button is pressed down
keyEvent.down // This is called for one frame when the button is pressed down