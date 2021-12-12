_**Gear -> no base class**_
### General functions
```
gear = mps.gear.from_memory(uint address)
gear = transmission:get_gear(uint gear)
```
### Properties
```
-- All speeds in m/s
float = gear.max_speed
float = gear.change_up_speed
float = gear.change_down_speed
```