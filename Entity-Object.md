_**entity -> placeable**_

### General functions
```
bool = mps.is_entity_pointer_valid(uint address)
entity = mps.entity.from_memory(uint address)

uint = entity:get_rw_object_pointer()
uint = entity:get_rw_object_type()
uint = entity:get_rw_atomic_pointer()
bool = entity:has_pre_render_effects()
vector3d = entity:get_bound_center()
float = entity:get_com_distance_from_base()
entity:update_rw_frame()
entity:set_rw_object_alpha(uint alpha)
```
### Properties
```
uint = entity.type
uint = entity.status
uint = entity.random_seed
```

### Enums
[entity_type](https://github.com/THE-FYP/MoonAdditions/wiki/General-Functions#entity_type)
```
entity_status = {
	PLAYER = 0,
	PLAYER_PLAYBACKFROMBUFFER = 1,
	SIMPLE = 2,
	PHYSICS = 3,
	ABANDONED = 4,
	WRECKED = 5,
	TRAIN_MOVING = 6,
	TRAIN_NOT_MOVING = 7,
	HELI = 8,
	PLANE = 9,
	REMOTE_CONTROLLED = 10,
	PLAYER_DISABLED = 11,
	TRAILER = 12,
	SIMPLE_TRAILER = 13
}

rw_object_type = {
	RP_ATOMIC = 1,
	RP_CLUMP = 2
}
```