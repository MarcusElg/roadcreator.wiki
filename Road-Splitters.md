## Road Splitters

Uses to split a road into two. Can be used on highways for example.

`[Material]` The texture used by the road splitter. Uses the 2 Lane Connection by default but it's easy to use a custom material as well.

`[Left Width]` Width of the left side of the mesh. Default is 2.

`[Right Width]` Width of the right side of the mesh. 2 is default.

`[Height]` The height of the mesh. Make this longer to get a smoother transition. 3 is default.

`[Y Offset]` Increase this value to make the mesh generate heigher up. This can be used to hide uneven terrain under the intersection. It will create a gap under tho. 0,02 is the default value.

`[Right X Offset]` Determines the x-offset of the right side of the mesh. Use this to make a road continue forward instead of both changing direction. Default is 0 which meens that one road will go left and the other right.

`[Lower Right X Offset]` Changes the x-offset from the center of the lower right connection. Can be useful if both roads arn't the same side. -0.75 is default. This is automaticly set when connecting a road.

`[Upper Right X Offset]` Changes the x-offset from the center of the upper right connection. Default is 0.75.

## Buttons

`[Generate Mesh]` Regenerates the mesh. Doesn't have to be used often as it regenerates automaticly when changes are made.

`[Convert To Meshes]` Converts the road splitter to a object containing only the meshes. When it has been converted it no longer has the road splitter functionality (change height etc) so convert it when finished editing it for increased performance. Can be undone.

