## Intersections

There are currently three types of intersections, the square intersection, the diamond intersection and the triangle intersection. These have very similar options and are therefore covered on the same page.

`[Center Material]` The texture that the center piece uses. Use one of the included materials or create your own. This uses the Grid Intersection material by default.

`[Width]` Width of the intersection. 3 is the default.

`[Height]` Height of the intersection. 3 is the default.

`[Y Offset]` Increase this value to make the intersection generate heigher up. This can be used to hide uneven terrain under the intersection. It will create a gap under tho. 0,02 is the default value.

### Connections

These options are changed per connection. Depending on which intersection you're editing, the amount and names of the connection will be different.

`[Connection]` Is the connection enabled. True by default.

`[Connection Material]` The texture used by the connection. This uses the 2 Lane Connection material by default.

`[Connection Height]` Height of the connection. Default is 1.

`[Connection Width]` Width of the connection. This is automaticly set when a road is connected. Default is 1,5.

`[Connection Resolution]` How detailed should the connection be? The default value of 2 will generate a straight edge of the connection while a higher value will generate a curved edge.

### Buttons

`[Generate Intersection]` Regenerates the intersection mesh. This is done automaticly so this shouldn't be used much.

`[Convert To Meshes]` Converts the intersection to a object containing only the meshes. When it has been converted it no longer has the intersection functionality (change height etc) so convert it when finished editing it for increased performance. Can be undone.