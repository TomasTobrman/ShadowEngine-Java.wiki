# Shortcuts

- [Coordinates system](#coordinates-system)
- [draw](#draw)
- [drawLine](#drawline)
- [drawTriangle](#drawtriangle)
- [fillTriangle](#filltriangle)
- [drawRect](#drawrect)
- [fillRect](#fillrect)
- [drawCircle](#drawcircle)
- [fillCircle](#fillcircle)

---

## Coordinates system
```
w = window width
h = window height

    ┌─────────────────────┐
0;0 ├─────────────────────┤ w;0
    │                     │
    │                     │
    │                     │
    │                     │
0;h └─────────────────────┘ w;h
```


For most of these methods you can use Vec2i from the `com.tireadev.shadowengine.math` package


## `draw`
```java
draw(int x, int y, final byte[] color)
draw(Vec2i pos, final byte[] color)
```

Draws a single pixel point to the screen on coordinates of xy.

---

## `drawLine`
```java
drawLine(int x1, int y1, int x2, int y2, final byte[] color)
drawLine(Vec2i p1, Vec2i p2, final byte[] color)
```

Draws a line between two points.

---

## `drawTriangle`
```java
drawTriangle(int x1, int y1, int x2, int y2, int x3, int y3, final byte[] color)
drawTriangle(Vec2i p1, Vec2i p2, Vec2i p3, final byte[] color)
```

Draws a triangle outline.

---

## `fillTriangle`
```java
fillTriangle(int x1, int y1, int x2, int y2, int x3, int y3, final byte[] color)
fillTriangle(Vec2i p1, Vec2i p2, Vec2i p3, final byte[] color)
```

Draws a filled triangle.

---

## `drawRect`
```java
drawRect(int x, int y, int w, int h, final byte[] color)
drawRect(Vec2i pos, Vec2i size, final byte[] color)
```

Draws a rectangle outline.

XY position defines the top left corner of the rectangle.

!! `WH` ARE NOT POINTS, THEY ARE THE SIZE OF THE RECTANGLE !!

---

## `fillRect`
```java
fillRect(int x, int y, int w, int h, final byte[] color)
fillRect(Vec2i pos, Vec2i size, final byte[] color)
```

Draws a filled rectangle.

XY position defines the top left corner of the rectangle.

!! `WH` ARE NOT POINTS, THEY ARE THE SIZE OF THE RECTANGLE !!

---

## `drawCircle`
```java
drawCircle(int x, int y, int r, final byte[] color)
drawCircle(Vec2i pos, int r, final byte[] color)
```

Draws a circle outline.

---

## `fillCircle`
```java
fillCircle(int x, int y, int r, final byte[] color)
fillCircle(Vec2i pos, int r, final byte[] color)
```

Draws a filled circle.

---