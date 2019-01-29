## Global Settings

Here you change settings that affect all your road-related objects in the scene. This object with automaticly be created when creating a road system.

`[Point Size]` The size of the displayed points for roads, intersections and prefab lines. This is 0,5 by default.

`[Resolution]` This affects the amount of vertices roads will generated. Higher value will result in smoother curves but much higher performance cost when generating a road. Default value is 0,25 which gives a low poly look.

`[Ignore Mouse Ray Layer]` The layer index of the Mouse Ray layer, only change this if it isn't layer 9. This must be correct or a lot of problems will occur.

`[Road Layer]` The layer index of the Road layer, only change this if it isn't layer 10. This must be correct or a lot of problems will occur.

`[Intersection Points Layer]` The layer index of the Intersection Points layer, only change this if it isn't layer 11. This must be correct or a lot of problems will occur.

`[Amount Of Road Guidelines]` How many road guidelines should there be on each side of a road? Default is 5.

### Colours

`[Point Colour]`

`[Control Point Colour]`

`[Intersection Colour]`

`[Cursor Colour]`

`[Road Guidelines Colour]`

`[Road Control Guidelines Colour]`

`[Debug]` Enable this to see some debug information like the road guideline positions. There's no reason to use this it's only useful when developing. Is disabled by default.