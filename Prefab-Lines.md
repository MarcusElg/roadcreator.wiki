## Prefab Lines

Depending on what options you select all options won't be showed.

`[Bend Objects]` Should the objects be bent alongst the curve. If true the objects will follow the curve more precisely. It's true by default.

`[Fil Gap]` Should the gap between the objects be filled in. This will make the prefab line look like one smoothly connected mesh. Is true by default.

`[Spacing]` Determines how part apart the prefabs should be placed. This is automaticly calculated when choosing which prefab to place.

`[Calculate Spacing (X)]` Automaticly calculates spacing depending on the objects x-size.

`[Calculate Spacing (Z)]` Automaticly calculates spacing depending on the objects z-size.

`[Bend Multiplier]` Should the prefabs be bent more or less than the automaticly calculated value? Default is 1 which is exactly the same as the calculated value.

`[Vertex Y Modification]` Can be none, match terrain or match curve. None meens that the vertices y-positions aren't modified at all. Match terrain modifies the y-position so that it follows the terrain that's under. Match curve makes the height match the curve. Is none by default.

`[Check Terrain Height]` Only shows when vertex y modification is match terrain. Determines how high up terrain should be detected. 0 meens that terrain will be checked for from the bottom of the prefab and downwards which meens that the terrain won't be detected if the prefab is in it. A higher value has the disadvantage of detecting other objects above the mesh. Increase it when you prefab line is on a steep slope. Default value is 1.

### Prefab Options

These options change the result of the prefabs placed

`[Prefab]` Determined which prefab is placed. A few are inclueded but any prefab can be used as long as it has a mesh filter.

`[Prefab Scale]` The scale of the prefab. 1 is the default value.

`[Rotate Alongst Curve]` Should the prefab rotate so they follow the curve or should they always point towards the same direction. Is true by default.

`[Rotation Direction]` Determines which direction the prefabs are pointing when placed. Available options are Left, Right, Forward, Backward and Random Y. Left is the default and the only one that's allowed when the bend object option is selected.

`[Offset Prefab Width]` Should the first prefab be placed on the start point or so that the beggining of the mesh is on the start point. Is true by default.

### Buttons

`[Reset]` Removes all points

`[Place Prefabs]` Places the prefabs again. This is done automaticly so this shouldn't be used much.
