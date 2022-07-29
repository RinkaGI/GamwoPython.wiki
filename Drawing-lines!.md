### What are lines in Gamwo?
Just simple lines from start to end

### What parametres need?
**(Everything are compulsory)**
window (Gamwo): Your main variable.
start (number): Start pos of line.
end (number): End pos of line.
color (string or tuple): Color of line.

### Example
```py
from gamwo import *

window = Gamwo("Line test", 800, 600)

@window.draw
def draw():
    Line(window, (10, 20), (200, 400), (255, 0, 0))

window.run()
```

![image](https://user-images.githubusercontent.com/77236422/181574566-1cd349f9-5219-46f5-a961-90d5d1025b9d.png)
