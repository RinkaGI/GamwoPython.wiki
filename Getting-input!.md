### Types of inputs.
Gamwo detects mouse and keyboard.

### How to access input:
Gamwo.input.functions

### Input functions
get_key_pressed(key): Check if some key is pressed, this function u will have to use in a conditional in an update function
get_mouse_button(key): Check if some key is pressed, this function u will have to use in a conditional in an update function
get_mouse_pos: Returns mouse position.

### How to access keys:
Gamwo.input.keys["key"]

### Keys:
"A" "B" "C" etc...
"UP" "DOWN" "LEFT" "RIGHT"
"F1" "F2" "F3" etc...
"SCAN_F1" "SCAN_F2" "SCAN_F3" etc...
"LCTRL" "LSHIFT" "LALT" "LSUPER" 
"RCTRL" "RSHIFT" "RART" "RSUPER"
"HOME" "DELETE" "SPACE" "RETURN" "PLUS" "INSERT"

### Example:
```py
from Gamwo import *

window = Gamwo()

player = Entity(window, "square", 50, 50, 20, 20, (200, 200, 200))

@window.draw
def draw():
    player.show()

@window.update
def update(dt):
    if window.input.get_key_pressed(window.input.keys["UP"]):
        player.y -= 250 * dt
    if window.input.get_key_pressed(window.input.keys["DOWN"]):
        player.y += 250 * dt
    
    if window.input.get_key_pressed(window.input.keys["LEFT"]):
        player.x -= 7
    if window.input.get_key_pressed(window.input.keys["RIGHT"]):
        player.x += 7


window.run()
```