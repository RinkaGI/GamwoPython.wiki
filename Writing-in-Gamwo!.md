# Creating a text
In Gamwo for writing we need before create a text, we have Text() class, here params:
Param 1 (Compulsory, type: Gamwo): Window
Param 2 (Compulsory, type: string): Text for create
Param 3 (Not compulsory, type: string): Font
Param 4 (Not compulsory, type: number): Font size
Param 5 (Not compulsory, type: number): X Position
Param 6 (Not compulsory, type: number): Y Position
Param 7 (Not compulsory, type: tuple or string): Color (RGB or string)

## Example:
```py
from gamwo import *

game = Gamwo()

text = Text(game, "Hello world!")

game.run()
```

# Showing the text created
Every text has the function: .show()

## Example
```py
from gamwo import *



game = Gamwo()

text = Text(game, "Hello world!", "Arial", 50, 20, 20, "cyan")

@game.draw
def draw():
   text.show()

game.run()
```
## Result
![image](https://user-images.githubusercontent.com/77236422/181843909-e17c077d-d7ca-428d-9ec4-2f4d4924b186.png)
