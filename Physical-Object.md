_**Physical -> Entity**_
### General functions
```
physical = mps.physical.from_memory(uint address)

physical:apply_move_force(vector3d force)
physical:apply_turn_force(vector3d force, vector3d velocity)
float = physical:get_kinetic_energy()
physical:skip_physics()
vector3d = physical:get_friction_turn_speed()
```
### Properties
```
bool = physical.is_gravity_enabled
bool = physical.is_collision_enabled
vector3d = physical.turn_speed
vector3d = physical.friction
vector3d = physical.force_vector
vector3d = physical.torque_vector
float = physical.mass
float = physical.turn_mass
float = physical.vel_frequency
float = physical.air_resistance
float = physical.elasticity
float = physical.buoyancy
vector3d = physical.center_of_mass
uint = physical.contact_surface
float = physical.damage_intensity
```