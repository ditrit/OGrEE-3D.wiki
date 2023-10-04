# General rule
For every object, we have to place it in it's parent space using position and rotation.
Position (vector2) and rotation (float) are applied to the object's pivot which is placed at the **bottom lower left corner** of the object.

# Buildings and rooms

A building is placed in the world coordinates system  

![bd placement](https://github.com/ditrit/OGrEE-3D/assets/35805113/b3b6918a-b987-4e67-a6f6-b02d47c88a32)  


A room is placed inside a building: it will use the building coordinates system instead of the world one.  

![ro placement A](https://github.com/ditrit/OGrEE-3D/assets/35805113/658c66e1-c902-420f-92d9-21ce877bf998)
![ro placement B](https://github.com/ditrit/OGrEE-3D/assets/35805113/46182567-b643-40a4-b74b-d63fef8bb5f7)

Inside a room, separators and pillars are placed regarding the room's origin.
You can locate it by enabling *localCS* of the room in OGrEE-3D.

## Racks and corridors

Racks and corridors are placed using a position (vector3) and a rotation (vector3), using the parent room coordinates system.

If you rotate the object around X or Y axis, you will have to update the position to compensate.