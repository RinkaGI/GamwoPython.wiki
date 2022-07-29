## what is an entity?
An entity in Gamwo is a simple object, has a lot of things, collisions etc...

## What parametres need an entity?
Are compulsary the window variable, but there are other things like:
Shape (string): "square" or "circle"
width (int): Width of entity
height (int): Height of entity
x (number): X Position when start
y (number): Y Position when start
color (string or tuple): Entity color

## Functions of entity
Entity.show (no parametres): Render in screen the entity, you have to use this function in a draw function.
Entity.checkCollision(second_entity): Checks if this object is in collision with other object, this function you have to use in an update function.

## Extra
This has more things, like top, left, right, bottom variable and more, remember that Gamwo is Pygame but more simple.

## Example
```py
from Gamwo import *

window = Gamwo()

box = Entity(window, "rectangle", 100, 100, window.width/2-50, window.height/2-50, (200, 200, 200))

@window.draw
def draw():
    box.show()

@window.update
def update(dt):
    box.x += 3 * dt

window.run()
```