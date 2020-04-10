[[Documentation]] > Shape Array Extended Specification

# Shape Array Extended Specification

Version 1.0.3<br>
Nonki Takahashi

## Purpose
This specification defines the polygon extension for shape array in Microsoft Small Basic programming language.  The typical application of the polygon extension is the [Anime editor](http://github.com/nonkit/Anime).

## Requirements
This specification assumes following systems.
- Small Basic v1.2
- LitDev Extension

## Definitions
This specification defines the additional data format of the shape array and subroutines to manipulate the array.

### Data Format
#### The Array
The name of the array is **shape**.

#### Indices
In the shape array, following indices are used.
- **func** - function is **poly** (polygon).
- **x** - the x co-ordinate on the left of the shape.
- **y** - the y co-ordinate on the top of the shape.
- **width** - width for polygon and text.
- **height** - height for polygon and text.
- **bc** - the color of the brush such as #FFFF00.
- **pc** - the color of the pen such as #000000.
- **pt** - pairs of the x and y co-ordinate for a polygon vertices such as "100,100 200,100, 200,200 100,200".
- **name** - the user defined name of the polygon or text.
- **obj** - (internal use only) the system provided shape name. 
- **rx** - (internal use only) the x co-ordinate of original point for rotated shape. 
- **ry** - (internal use only) the y co-ordinate of original point for rotated shape. 

![polygon](https://github.com/nonkit/Anime/wiki/PolygonParam.png)

### Virtual Functions (Read Only)
These functions are read only and converted other functions above.

- **func** - function is only **path**.
- **d** - path definition just like SVG.

### Subroutines
- **[Shapes_Init](https://gist.github.com/nonkit/7d271ce5f55b21056450c8e44f1a7732)** - initializes the shape array and the offset **shX** and **shY**.
- **[Shapes_CalcWidthAndHeight](https://gist.github.com/nonkit/7d271ce5f55b21056450c8e44f1a7732)** - (internal use only) calculates total width and height of shapes. 
- **[Shapes_CalcRotateZoomPos](https://gist.github.com/nonkit/7d271ce5f55b21056450c8e44f1a7732)** - (internal use only) calculates position for rotated and zoomed shape.
- **[Sprite_Add](https://gist.github.com/nonkit/0c5a8ccaf3d175405db41ffc58a579b4)** - adds the shapes as a sprite with a **name**. 
- **[Sprite_Flip](https://gist.github.com/nonkit/0c5a8ccaf3d175405db41ffc58a579b4)** - flips a sprite of shapes by **angle** around the y axis. 
- **Sprite_Hide** - hides a sprite of shapes. 
- **[Sprite_Move](https://gist.github.com/nonkit/0c5a8ccaf3d175405db41ffc58a579b4)** - moves a sprite of shapes to (**x**, **y**). 
- **Sprite_Remove** - removes a sprite of shapes. 
- **[Sprite_Rotate](https://gist.github.com/nonkit/0c5a8ccaf3d175405db41ffc58a579b4)** - rotates a sprite of shapes by **angle** around the z axis. 
- **Sprite_Show** - shows a sprite of shapes
- **[Sprite_Zoom](https://gist.github.com/nonkit/0c5a8ccaf3d175405db41ffc58a579b4)** - zooms a sprite of shapes.
___
## See Also
- [Shape Array Specification](https://github.com/nonkit/Shapes/wiki/Shape-Array-Specification)
- [Sprite Array Specification](https://github.com/nonkit/Anime/wiki/Sprite-Array-Specification) 
___