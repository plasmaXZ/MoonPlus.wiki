_**placeable -> no base class**_
### General functions

```
placeable = mps.placeable.from_memory(uint address)

placeable:set_matrix_scale(float scale)
matrix = placeable:get_matrix()
vector3d = placeable:get_orientation()
vector3d = placeable:get_top_vector()
vector3d = placeable:get_forward_vector()
vector3d = placeable:get_right_vector()
bool = placeable:is_within_area_2d(float x1, float y1, float x2, float y2)
bool = placeable:is_within_area_3d(float x1, float y1, float z1, float x2, float y2, float z2)
```
See [vector3d](https://github.com/THE-FYP/MoonAdditions/wiki/Vector)