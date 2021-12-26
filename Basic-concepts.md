WUI is based on two primitives - Window and Control.

A window can contain controls, also window itself is a control. Control is any visual element for interaction with the user - a button, an input field, a list, etc.

The library also has auxiliary tools for work - structures Common (containing such basic types as Rect, Color), Event (Mouse, Keyboard, Internal and system events), Graphic (for physical rendering on the system graphical context) and Theme (a system of constants for convenient support of visual themes).

Window - provides the physical work of drawing on the system graphical context, accepting input events, and controlling input focus. Control knows how to process events coming from Window, stores its states and draws itself on a graphical context which is provided by the containing Window.
