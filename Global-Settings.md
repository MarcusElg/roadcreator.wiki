## Global Settings

Here you change settings that affect all your road-related objects in the scene. This object with automaticly be created when creating a road system.

`[Point Size]` The size of the displayed points for roads, intersections and prefab lines. This is 0,5 by default.

`[Resolution]` This affects the amount of vertices roads will generated. Higher value will result in smoother curves but much higher performance cost when generating a road. Default value is 0,25 which gives a low poly look.

`[Ignore Mouse Ray Layer]` The layer index of the Mouse Ray layer, only change this if it isn't layer 9. This must be correct or a lot of problems will occur.

`[Road Layer]` The layer index of the Road layer, only change this if it isn't layer 10. This must be correct or a lot of problems will occur.

`[Intersection Points Layer]` The layer index of the Intersection Points layer, only change this if it isn't layer 11. This must be correct or a lot of problems will occur.

### Road Guidelines

`[Road Guidelines Length]` How long should the road guidelines be? Default is 5.

`[Road Guidelines Display Distance]` Determines how close the mouse has to be for the guideline to be shown. Default value is 10.

`[Road Guidelines Snap Distance]` How far away does the mouse have to be to snap to guidelines? Defaults to 1.

### Colours

`[Point Colour]` The colour of roads and prefab lines main points. Default is red.

`[Control Point Colour]` The colour of roads and prefab lines control points. Yellow is default.

`[Intersection Colour]` Intersections curve point colour. Green is default.

`[Cursor Colour]` The colour of the cursor. Is blue by default.

`[Road Guidelines Colour]` The colour of roads main guidelines. Default is a light green.

`[Road Control Guidelines Colour]` The colour of roads control point guidelines. Default is a dark green.

`[Reset Colours]` Changes colours back to default.

.

`[Debug]` Enable this to see some debug information like the road guideline positions. There's no reason to use this it's only useful when developing. Is disabled by default.