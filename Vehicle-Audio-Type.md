_**Vehicle Audio -> no baseclass**_
### General functions
```
audio = mps.vehicle_audio.from_memory(uint address)
audio = vehicle:get_audio()

sound = audio:get_inner_sound()
```
### Properties
```
bool = audio.is_enabled
int = audio.engine_state
float = audio.siren_volume
float = audio.general_volume
uint = audio.deceleration_bank_id
uint = audio.acceleration_bank_id
uint = audio.engine_bank_id
float = audio.bass_eq
```