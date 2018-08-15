Here nearly all your road options are configured. The only exception is the y-offset and smoothness amount that is configured per [road](https://github.com/MCrafterzz/roadcreator/wiki/Roads) and not per segment.

`[Road Material]` This is the texture of the road. A lot are included like the 3 lane asymetrical road and the 4 lane road. By default it is a 2 lane road if a preset hasen't been used on creation. You can also create your own roads by simply assigning a custom material.

`[Start Road Width]` The width of the road in the beggining of the segment. Has a default value of 2.

`[End Road Width]` The width of the road in the end of the segment. The width is lerped between the start and end values so if the start width is 1 and the end width is 2 then the width in the middle would be 1,5. Has a default value of 2.