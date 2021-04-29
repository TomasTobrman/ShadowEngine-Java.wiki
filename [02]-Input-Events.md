## Shortcuts

- [Keyboard](#keyboard)
  - [keyDown](#keydown)
  - [keyUp](#keyup)
  - [keyPressed](#keypressed)
  - [keyReleased](#keyreleased)
- [Mouse](#mouse)
  - [mouseDown](#mousedown)
  - [mouseUp](#mouseup)
  - [mousePressed](#mousepressed)
  - [mouseReleased](#mousereleased)
  - [getMouseX](#getmousex)
  - [getMouseY](#getmousey)
  - [getMousePos](#getmousepos)
- [Scroll](#scroll)
  - [getScrollX](#getscrollx)
  - [getScrollY](#getscrolly)
  - [getScroll](#getscroll)

---

# Keyboard

## keyDown
```java
keyDown(int key) : boolean
```
Returns true if a key is pressed down.

## keyUp
```java
keyUp(int key) : boolean
```
Returns true if a key isn't pressed

## keyPressed
```java
keyPressed(int key) : boolean
```
Returns true if a key was just pressed in current frame.

## keyReleased
```java
keyReleased(int key) : boolean
```
Returns true if a key was just released in current frame.

---

# Mouse

## mouseDown
```java
mouseDown(int button) : boolean
```
Returns true if a mouse button is pressed down.

## mouseUp
```java
mouseUp(int button) : boolean
```
Returns true if a mouse button isn't pressed.

## mousePressed
```java
mousePressed(int button) : boolean
```
Returns true if a mouse button was just pressed in current frame.

## mouseReleased
```java
mouseReleased(int button) : boolean
```
Returns true if a mouse button was just released in current frame.

## getMouseX
```java
getMouseX() : int
```
Returns the X position of the mouse cursor relative to the [screen pixel coordinates]([03]-Drawing-Shapes#coordinates-system).

## getMouseY
```java
getMouseY() : int
```
Returns the Y position of the mouse cursor relative to the [screen pixel coordinates]([03]-Drawing-Shapes#coordinates-system).

## getMousePos
```java
getMousePos() : Vec2i
```
Returns the position of the mouse cursor as a Vec2i relative to the [screen pixel coordinates]([03]-Drawing-Shapes#coordinates-system).

---

# Scroll

## getScrollX
```java
getScrollX() : float
```
Returns the X scroll offset _(horizontal)_.

## getScrollY
```java
getScrollY() : float
```
Returns the Y scroll offset _(vertical)_.

## getScroll
```java
getScroll() : Vec2i
```
Returns the scroll offset as a Vec2i _(x - horizontal, y - vertical)_.
