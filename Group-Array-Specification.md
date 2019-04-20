[Documentation](Documentation) > Group Array Specification

# Group Array Specification

Version 0.4.5<br>
Nonki Takahashi

## Purpose
This specification is to define the group array for shapes in Microsoft Small Basic programming language.   The shape array is already used in such [Shapes editor](https://github.com/nonkit/Shapes).  The purpose of the group array is grouping shapes in the shape array.

## Definitions
In this specification, data format and subroutines for the group array are defined.

### Data Format
**The Array**
The name of the array is **group**.

### Properties (indices)
- **name** - the group name.
- **x** - x coordinate of the group position.
- **y** - y coordinate of the group position.
- **width** - width of the group position.
- **height** - height of the group position.
- **scale** - scale to zoom the group.
- **angle** - angle to rotate the group.
- **cx** - x coordinate of the rotate center of the group.
- **cy** - y coordinate of the rotate center of the group.
- **shape** - shape array.
- **n** - number of shapes.

### Subroutines
- **Group_Add** - add shapes as a group
- **[Group_Flip](https://gist.github.com/nonkit/3eabefdae4b223f77c90a8755bac3944)** - flip the group around the y axis
- **Group_GetIndexOf** - get the index of the group
- **Group_GetPos** - get the position of the group
- **Group_Hide** - hide the group
- **Group_Init** - initialize for group array
- **Group_Move** - move the group
- **Group_Remove** - remove the group
- **Group_Rotate** - rotate the group around the z axis (from center or given point)
- **Group_Show** - show the group
- **Group_Zoom** - zoom the group

### Known Issues
1. Text can't be flipped correctly.
1. x, y, width, height properties are not accurate if there are rotated shapes.
___
## See Also
- [Shape Array Specification](https://github.com/nonkit/Shapes/wiki/Shape-Array-Specification)
___
Copyright (c) 2015-2019 Nonki Takahashi.  All rights reserved.
