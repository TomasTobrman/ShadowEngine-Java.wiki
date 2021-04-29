# Shortcuts

- [Structure](#structure)
- [Getting an Image](#getting-an-image)
  - [loadImage](#loadimage)
  - [getSubImage](#getsubimage)
- [Drawing an Image](#drawing-an-image)
  - [drawImage](#drawimage)
  - [drawText](#drawtext)
  - [drawTextBox](#drawtextbox)
- [Util methods](#util-methods)
  - [getImageWidth](#getimagewidth)
  - [getImageHeight](#getimageheight)

---

All images are saved into a byte array, and have to be PNG with 32bit depth.

If you provide a PNG with lower depth, you have to scale all the values in the code. This way you could use a black&white image and manually color it in the code.

## Structure
```
┌──────────────────────┐ ─┐
│ width  : int(4bytes) │  │
├──────────────────────┤  ├─ Header
│ height : int(4bytes) │  │
├──────────────────────┤ ─┘
│ data   : byte[]      │ ─── Image Data
└──────────────────────┘
```

---

# Getting an Image

## loadImage
```java
loadImage(String path) : byte[]
```
Returns the full image as a byte array.

```java
loadImage(String path, int x, int y, int w, int h) : byte[]
```
Returns a sub image on pixel coordinates of `XY` and size of `WH`.

The image is loaded from disk from the path provided. This path starts from the root of your project.
[JavaDoc](https://docs.oracle.com/javase/8/docs/api/java/io/File.html)

## getSubImage
```java
getSubImage(byte[] image, int x, int y, int w, int h) : byte[]
```
Returns a sub image on pixel coordinates of `XY` and size of `WH`

This method does not load the image from disk. It uses already created byte array of an image.

---

# Drawing an Image

## drawImage
```java
drawImage(int x, int y, byte[] image, int scale) : void
drawImage(Vec2i pos, byte[] image, int scale) : void
```

Draws the image to the screen on `XY` position, where the position is of the top left corner of the image.

`int scale` is a multiplier value of the rendered scale of the image.
```java
scale = 1 // image would be drawn at a 1:1 pixel scale ratio
scale = 2 // image would be drawn at a 2:1 pixel scale ratio
// ...
```

## drawText
```java
drawText(String text, int x, int y, byte[][] font, int offset, int scale, boolean toUpperCase) : void
```

Draws sprites to the screen at `XY` position, using the text as indices in the two dimentional byte array.

`String text` is used as indices for the font array. The indices are determined by the [ascii table](http://www.asciitable.com/).

`byte[][] font` is a byte array of byte arrays, or an array of sprites. You can load your bitmap font into this array.

`int offset` is an offset of the first sprite, determined by the [ascii table](http://www.asciitable.com/):
```java
offset = 65 // the font array is presumed to start with the character 'A'(65)
offset = 32 // the font array is presumed to start with the space character (32)
// ...
```

`int scale` is a multiplier value of the rendered scale of the sprite.
```java
scale = 1 // image would be drawn at a 1:1 pixel scale ratio
scale = 2 // image would be drawn at a 2:1 pixel scale ratio
// ...
```

`boolean toUpperCase` turns the input text to uppercase before using it as indices.
```java
'A' = 65
'a' = 97
```

## drawTextBox
```java
drawTextBox(String text, int x, int y, int w, byte[][] font, int offset, int scale, boolean toUpperCase) : void
```
WIP

---

# Util methods

## getImageWidth
```java
getImageWidth(byte[] image) : int
```
Returns the width of the passed in image.

## getImageHeight
```java
getImageHeight(byte[] image) : int
```
Returns the height of the passed in image.
