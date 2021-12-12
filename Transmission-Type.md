_**Transmission -> no base class**_
### General functions
```
transmission = mps.transmission.from_memory(uint address)
transmission = vehicle:get_transmission()

gear = transmission:get_gear(uint gear)
uint = transmission:calculate_gear(float speed, int current_gear)
float = transmission:calculate_acceleration(float gas, uint gear, float gear_change_count,
	float speed, float unk1, float unk2, bool all_wheels_on_ground, uint handling_cheat)
```
### Properties
```
uint = transmission.drive_type
uint = transmission.engine_type
uint = transmission.min_gear_speed
```