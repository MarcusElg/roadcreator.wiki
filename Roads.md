## Roads
Roads are the whole base of this extension but most variables are changed per [segment](https://github.com/MCrafterzz/roadcreator/wiki/Segment). There are still some options tho.

`[Y Offset]` Changing this renders the mesh higher or lower. Useful for rendering above terrain instead of texture fighting with it. The default value is 0,02 and is so small that it isn't noticed.

`[Smoothness Amount]` This is how much the start and ends of the road segments should be smoothed. Should the angle between two segments be harch or smooth. Default is 3.

`[Segment Preset]` This is the preset that is applied to the first segment when created. The other segments when created will copy all thier options from the last one. Two sidewalk presets are included but you can easly create your own. Customize a road segment and then change that as a new preset. [This is explained on the unity wiki](https://docs.unity3d.com/Manual/Presets.html).

`[Follow Object]` Assign another road of prefab line to make it follow this road. This control everything like creating, moving and deleting points. The assigned object will only be controlled by this road meening that you can't create, move or remove points when the follow object gameobject is selected. This is useful when creating bridges for example if you make a prefab line follow the road. To return the control to the assigned object simply change follow object to none. [Video](https://streamable.com/v0yzp)

### Buttons

`[Reset Road]` Removes all the roads segments and points.

`[Generate Road]` Regenerates the road mesh. This is done automaticly so this should rarely be useful.

`[Convert To Meshes]` Converts the road to a object containing only the meshes. When it has been converted it no longer has the road functionality (move points etc) so convert it when finished editing it for increased performance. Can be undone.