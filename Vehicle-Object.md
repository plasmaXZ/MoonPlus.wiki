_**Vehicle -> Physical**_
### General functions
```
mps.set_wheel_spin_values(float target_rate, float in_air_target_rate, float rise_rate, float fall_rate)
mps.reset_wheel_spin_values()
mps.set_wheel_spin_loss(float loss)
float = mps.get_air_resistance()
mps.set_air_resistance(float resistance)
float = mps.get_bike_wheel_turn_force()
mps.set_bike_wheel_turn_force(float force)

bool = mps.is_vehicle_pointer_valid(uint address)
vehicle = mps.vehicle.from_memory(uint address)

uint = vehicle:get_flying_handling_pointer()
vehicle:blow_up(uint damager_pointer, uint hide_explosion) -- if you are inside the vehicle, it might crash the game
int = vehicle:get_contact_wheels_count()
float = vehicle:get_wheel_width()
transmission = vehicle:get_transmission()
vehicle_audio = vehicle:get_audio()
vehicle:tell_to_go_to(float x, float y, float z, float altitude_min, float altitude_max)
vehicle:tell_to_go_to()
float = vehicle:get_wheel_suspension_compression(uint wheel) -- See wheel_enum
float = vehicle:get_wheel_rotation(uint wheel)
float = vehicle:get_wheel_position(uint wheel)
float = vehicle:get_wheel_speed(uint wheel)
int = vehicle:get_wheel_state(uint wheel)
float = vehicle:get_move_direction()
```
### Properties
```
uint = vehicle.handling_flags
float = vehicle.wheel_scale
float = vehicle.steer_angle
float = vehicle.gas_pedal
float = vehicle.brake_pedal
uint - vehicle.created_by
uint - vehicle.route_seed
float = vehicle.dirt_level
float = vehicle.gear_change_count
float = vehicle.wheel_spin_audio
float = vehicle.inertia_value
float = vehicle.traction
float = vehicle.nitro_value
```
### Enums
```
vehicle_created_by = {
    RANDOM_VEHICLE = 1,
    MISSION_VEHICLE = 2,
    PARKED_VEHICLE = 3,
    PERMANENT_VEHICLE = 4
}

wheel_enum = {
    FRONT_LEFT = 0,
    REAR_LEFT = 1,
    FRONT_RIGHT = 2,
    REAR_RIGHT = 3
}

wheel_state = {
    WHEEL_STATE_NORMAL = 0, -- standing still or rolling normally
    WHEEL_STATE_SPINNING = 1, -- rotating but not moving
    WHEEL_STATE_SKIDDING = 2,
    WHEEL_STATE_FIXED = 4 -- not rotating
}
```