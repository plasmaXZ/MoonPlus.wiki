_**Sound -> no baseclass**_
### General functions
```
sound = mps.sound.from_memory(uint address)

sound:stop()
sound:calculate_frequency()
sound:update_frequency()
```
### Properties
```
float = sound.max_volume
float = sound.speed
float = sound.time_scale
float = sound.frequency
uint = sound.current_play_pos
uint = sound.length
```