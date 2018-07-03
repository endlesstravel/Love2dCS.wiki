# Graphics
The primary responsibility for the Love.Graphics module is the drawing of lines, shapes, text, Images and other Drawable objects onto the screen. Its secondary responsibilities include loading external files (including Images and Fonts) into memory, creating specialized objects (such as ParticleSystems or Canvases) and managing screen geometry.

LÖVE's coordinate system is rooted in the upper-left corner of the screen, which is at location (0, 0). The x axis is horizontal: larger values are further to the right. The y axis is vertical: larger values are further towards the bottom. It is worth noting that the location (0, 0) aligns with the upper-left corner of the pixel as well, meaning that for some functions you may encounter off-by-one problems in the render output when drawing 1 pixel wide lines. You can try aligning the coordinate system with the center of pixels rather than their upper-left corner. Do this by passing x+0.5 and y+0.5 or using Love.Graphics.Translate().


![love coordinate system](https://love2d.org/w/images/f/f5/lovecoordsystem.png)

In many cases, you draw images or shapes in terms of their upper-left corner (See the picture above).


A note about angles in LÖVE: Angles are expressed in terms of radians, with values in the range of 0 to 2Π (approximately 6.28); you may be more used to working in terms of degrees. Because of how the coordinate system is set up, with an origin in the upper left corner, angles in LÖVE may seem a bit backwards: 0 points right (along the X axis), ¼Π points diagonally down and to the right, ½Π points directly down (along the Y axis), with increasing values continuing clockwise.


Many of the functions are used to manipulate the graphics coordinate system, which is essentially the way coordinates are mapped to the display. You can change the position, scale, and even change rotation in this way.

## Enums

### DrawMode 

Controls whether shapes are drawn as an outline, or filled.

* Line : Draw outlined shape.
* Fill : Draw filled shape.

### ArcType
![ArcType](https://love2d.org/w/images/2/29/arcs.png)

Different types of arcs that can be drawn.

* Pie : The arc is drawn like a slice of pie, with the arc circle connected to the center at its end-points.
* Open : The arc circle's two end-points are unconnected when the arc is drawn as a line. Behaves like the "closed" arc type when the arc is drawn in filled mode.
* Closed : The arc circle's two end-points are connected to each other.

## Drawing

### Love.Graphics.Arc(DrawMode mode_type, ArcType arcmode_type, float x, float y, float radius, float angle1, float angle2)

Draws a filled or unfilled arc at position (x, y). The arc is drawn from angle1 to angle2 in radians. The segments parameter determines how many segments are used to draw the arc. The more segments, the smoother the edge.

``` C#
Graphics.Arc( DrawMode.Fill, 400, 300, 100, 0, 3.141592f )
```

### Love.Graphics.Circle(DrawMode mode_type, float x, float y, float radius, int points = 10)

Draws a circle.

``` C#
Graphics.Circle(DrawMode.Fill, 300, 300, 50, 100)
```