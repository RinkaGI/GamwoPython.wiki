# Create your first window!

### Explaining Gamwo class
Gamwo class is the main class, with this class you can generate a window with input, manage time and handlers.

How to use this class?
````py
from gamwo import *

window = Gamwo("My first window", 800, 600)
````

To gamwo class u can give 3 optional parametres, title (string), width (int) and height (int)

But for show the window we need a bit thing more:
`window.run()`

Obviusly `window` it's the name of your variable.

Resulting code:
````py
from gamwo import * # Import gamwo framework

window = Gamwo("My first window :D", 800, 600) # Create a window

window.run() # Show the window
````

Result:
![image](https://user-images.githubusercontent.com/77236422/181518425-a57abcf4-d0d3-4416-bc6e-a261009631c2.png)

In the next episode you will learn the draw decorator.