# Creating a sound
In Gamwo for play music or a sound before we need create a sound, we have the function createSound(file):

Param 1 (Compulsory, type: string): Sound / Music file.

Example:
```py
from gamwo import *

game = Gamwo()

music = createSound("./music.mp3")

game.run()
```

# Playing a sound
When we create a sound, sound has 2 functions, play() and stop(), here an example:

```py
from gamwo import *

game = Gamwo()

music = createSound("./music.mp3")
music.play()

game.run()
```

# Stopping a sound
For stop a sound is the same that playing a sound but using stop function.