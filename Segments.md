## Road Segment
Here nearly all your road options are configured. The only exception is the y-offset and smoothness amount that is configured per [road](https://github.com/MCrafterzz/roadcreator/wiki/Roads) and not per segment.

`[Road Material]` This is the texture of the road. A lot are included like the 3 lane asymetrical road and the 4 lane road. By default it is a 2 lane road if a preset hasen't been used on creation. You can also create your own roads by simply assigning a custom material.

`[Road Physic Material]` Which physic material should the road have. A physics material determined physic settings such as friction and bounceness. By default no material is selected so you'll have to create your own if you don't want the default unity settings.

`[Start Road Width]` The width of the road in the beggining of the segment. Has a default value of 2.

`[End Road Width]` The width of the road in the end of the segment. The width is lerped between the start and end values so if the start width is 1 and the end width is 2 then the width in the middle would be 1,5. Has a default value of 2.

`[Road Flipped]` Should the road texture be flipped on the x-axis? This is useful when using the 3 lane asymetrical road two determine which direction has 2 lanes. Is false by default.

`[Texture Tiling Y Multiplier]` Multiplies the textures y-tiling value. A higher value makes the texture repeat itself more times and a lower value will make it repeat less times and therefore look more stretched. Default is 1.

`[Terrain Option]` This determines how the segment should treat terrain. The avaliable options are ignore, adapt and deform. Ignore simply ignores the terrain, use this for bridges. Adapt is the default value makes the road go over the terrain. As the road never will tilt on the x-axis uneven terrain may create gaps. Deform will deform the terrain under if it's a Unity terrain but this isn't yet implemented so at the moment it's the same as ignore.

### Shoulder options

These options are configured per shoulder

`[(Left/Right) Shoulder]` Should the shoulder be enabled. Having a should is useful if the adapt terrain option is used and the underlaying terrain is uneven. This can cover up the gap created under the road. Road shoulders can also be used to create parking lots alongst the road. Is disabled by default.

`[Shoulder Material]` Which texture should the shoulder use. A asphalt and parking texture is inclueded but you can easly create you own by assigning your custom material. Uses the asphalt texture by default.

`[Shoulder Physic Material]` Which physic material should the shoulder have. A physics material determined physic settings such as friction and bounceness. By default no material is selected so you'll have to create your own if you don't want the default unity settings.

`[Shoulder Width]` The width of the shoulder. Is 1 by default.

`[Shoulder Y Offset]` Should the shoulder go up or down? Give it a low value if you want it to cover up gaps under the road. Default value is 0.

### Buttons
`[Detatch Connections]` This will remove the segments connections to intersections. The points will be moved away from the intersection so that they easly can be grabbed.

`[Straighten]` Will be make the straight and will keep it so even after moving start and end points. To make it curved again simply move the control point.