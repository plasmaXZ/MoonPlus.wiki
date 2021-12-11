# MoonPlus wiki

## Getting starting
Before setting up a script that requires MoonPlus, you need to require [MoonAdditions](https://github.com/THE-FYP/MoonAdditions) first:<br>

```
local mad = require "MoonAdditions"
local mps = require "MoonPlus"
```

The reason is that MoonPlus shares the definition of some classes with MoonAdditions under the hood - such as vector3d (CVector) - If MoonPlus were to redefine those classes as it's own userdata, it would become incompatible with MoonAdditions.

**On the modules section, the arrow (->) indicates the base class of a given type.**
**If a type B has as it's base class the type A, that means B contains all of A's functions and properties, and if a type C has B as it's base class, C will contain all of A's and B's functions and properties.**
<br>
<br>
As a general rule, you can read and write all properties of any given type, but there's no guarantee that writing to a property will have noticeable effects. Some exposed properties are constantly rewritten by other internal functions of the game.
<br>
<br>
**Enums can be accessed as follows:**
```
enum_value = mps.enum_name.ENUM_VALUE
```

***
# Modules
## Commom function
```
-- All of MoonPlus' types (except simplex_noise and gaussian) have one function in commom
uint = type:get_pointer()
```
"Address", "pointer" and "ptr" are being used interchangeably here.

## Placeable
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

## Entity-> Placeable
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

## Physical -> Entity
### General functions
```
physical = mps.physical.from_memory(uint address)

physical:apply_move_force(vector3d force)
physical:apply_turn_force(vector3d force, vector3d velocity)
float = physical:get_kinetic_energy()
physical:skip_physics()
```
### Properties
```
bool = physical.is_gravity_enabled
bool = physical.is_collision_enabled
vector3d = physical.turn_speed
vector3d = physical.friction
vector3d = physical:get_friction_turn_speed()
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

## Vehicle -> Physical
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

uint = vehicle:get_handling_pointer()
uint = vehicle:get_flying_handling_pointer()
vehicle:blow_up(uint damager_pointer, uint hide_explosion) -- if you are inside the vehicle, it'll crash the game
int = vehicle:get_contact_wheels_count()
float = vehicle:get_wheel_width()
transmission = vehicle:get_transmission()
vehicle_audio = vehicle:get_audio()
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

## Automobile -> Vehicle
### General functions
```
automobile = mps.automobile.from_memory(uint address)

automobile:tell_to_go_to(float x, float y, float z, float altitude_min, float altitude_max)
automobile:place_on_road_properly()

float = automobile:get_wheel_suspension_compression(uint wheel) -- See wheel_enum
float = automobile:get_wheel_rotation(uint wheel)
float = automobile:get_wheel_position(uint wheel)
float = automobile:get_wheel_speed(uint wheel)
int = automobile:get_wheel_state(uint wheel)
float = automobile:get_move_direction()
```
### Properties
```
float = automobile.inertia_value
float = automobile.traction
float = automobile.nitro_value
```

## Transmission -> no base class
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
### Enums
**WIP**

## Gear -> no base class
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

## Sound -> no baseclass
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

## Vehicle Audio -> no baseclass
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

## Ped -> Physical
### General functions
```
bool = mps.is_ped_pointer_valid(uint address)
ped = mps.ped.from_memory(uint address)

bool = ped:is_standing()
bool = ped:is_aiming()
bool = ped:is_firing()
uint = ped:get_vehicle_pointer()
ped:clear_weapons()
```
### Properties
```
bool = ped.is_bleeding
bool = ped.can_duck
bool = ped.is_critical_hit_enabled
bool = ped.can_swim
bool = ped.is_fallen_down
uint = ped.created_by
ped_state = ped.state
ped_move_state = ped.move_state
float = ped.health
float = ped.max_health
float = ped.armor
int = ped.type
uint = ped.active_weapon_slot
```
### Enums
```
ped_state = {
    NONE,
    IDLE,
    LOOK_ENTITY,
    LOOK_HEADING,
    WANDER_RANGE,
    WANDER_PATH,
    SEEK_POSITION,
    SEEK_ENTITY,
    FLEE_POSITION,
    FLEE_ENTITY,
    PURSUE,
    FOLLOW_PATH,
    SNIPER_MODE,
    ROCKETLAUNCHER_MODE,
    DUMMY,
    PAUSE,
    ATTACK,
    FIGHT,
    FACE_PHONE,
    MAKE_PHONECALL,
    CHAT,
    MUG,
    AIMGUN,
    AI_CONTROL,
    SEEK_CAR,
    SEEK_BOAT_POSITION,
    FOLLOW_ROUTE,
    CPR,
    SOLICIT,
    BUY_ICE_CREAM,
    INVESTIGATE_EVENT,
    EVADE_STEP,
    ON_FIRE,
    SUNBATHE,
    FLASH,
    JOG,
    ANSWER_MOBILE,
    HANG_OUT,
    STATES_NO_AI,
    ABSEIL_FROM_HELI,
    SIT,
    JUMP,
    FALL,
    GETUP,
    STAGGER,
    EVADE_DIVE,
    STATES_CAN_SHOOT,
    ENTER_TRAIN,
    EXIT_TRAIN,
    ARREST_PLAYER,
    DRIVING,
    PASSENGER,
    TAXI_PASSENGER,
    OPEN_DOOR,
    DIE,
    DEAD,
    DIE_BY_STEALTH,
    CARJACK,
    DRAGGED_FROM_CAR,
    ENTER_CAR,
    STEAL_CAR,
    EXIT_CAR,
    HANDS_UP,
    ARRESTED,
    DEPLOY_STINGER
}

ped_move_state = {
    NONE,
    STILL,
    TURN_L,
    TURN_R,
    WALK,
    JOG,
    RUN,
    SPRINT
}
```

## Game Settings -> no base class
### General functions
```
game_settings = mps.game_settings.get()

game_settings:save_settings()
```
### Properties
```
bool = game_settings.is_hub_enabled
bool = game_settings.is_widescreen_enabled
int = game_settings.brightness
float = game_settings.draw_distance
```

## Weather -> no base class
### General functions
```
uint = mps.get_forced_weather()
mps.set_forced_weather(uint type)

uint = mps.get_next_weather()
mps.set_next_weather(uint type)

uint = mps.get_current_weather()
mps.set_current_weather(uint type)

bool = mps.forecast_weather(uint type, uint steps)

mps.release_weather()

weather = mps.weather.get()
```
### Properties
```
-- Most of these properties need to be set in a loop to have an effect.
-- Others might require a workaround for the changes to have an actual effect.
float = weather.traffic_lights_brightness
uint = weather.current_rain_strength
uint = weather.lightning_duration
bool = weather.is_lightning_flashing
bool = weather.is_lightning_burst_enabled
float = weather.headlights_spectrum
float = weather.water_fog_fx
float = weather.heat_haze_fx
float = weather.heat_haze_level
float = weather.sun_glare
float = weather.rainbow_level
float = weather.waviness_level
float = weather.wind_speed
vector3d = weather.wind_direction
float = weather.sandstorm_level
float = weather.rain_level
float = weather.fog_level
float = weather.cloud_coverage
float = weather.road_wet_level
```
### Enums
```
weather_type = {
    EXTRASUNNY_LA = 0,
    SUNNY_LA = 1,
    EXTRASUNNY_SMOG_LA = 2,
    SUNNY_SMOG_LA = 3,
    CLOUDY_LA = 4,
    SUNNY_SF = 5,
    EXTRASUNNY_SF = 6,
    CLOUDY_SF = 7,
    RAINY_SF = 8,
    FOGGY_SF = 9,
    SUNNY_VEGAS = 10,
    EXTRASUNNY_VEGAS = 11,
    CLOUDY_VEGAS = 12,
    EXTRASUNNY_COUNTRYSIDE = 13,
    SUNNY_COUNTRYSIDE = 14,
    CLOUDY_COUNTRYSIDE = 15,
    RAINY_COUNTRYSIDE = 16,
    EXTRASUNNY_DESERT = 17,
    SUNNY_DESERT = 18,
    SANDSTORM_DESERT = 19,
    UNDERWATER = 20,
    EXTRACOLOURS_1 = 21,
    EXTRACOLOURS_2 = 22
}
```

## Weapon -> no base class
### General functions
```
float = mps.get_extinguisher_aim_angle()
mps.set_extinguisher_aim_angle(float angle)

mps.create_damage_event(uint victim_pointer, uint creator_pointer, uint weaponType, int damageFactor, uint pedPiece, int direction)

float = mps.get_player_aim_scale()
mps.set_player_aim_scale(float scale)

float = mps.get_shotgun_spread()
mps.set_shotgun_spread(float spread)

uint = mps.get_shotgun_pellets_count()
mps.set_shotgun_pellets_count(int count) -- max 16, game crashes otherwise

uint = mps.get_spas_pellets_count()
mps.set_spas_pellets_count(uint count)

float = mps.get_pellets_collision_scale()
mps.set_pellets_collision_scale(float count)

weapon = mps.weapon.from_memory(uint address)
weapon = mps.weapon.from_ped(uint ped_ptr, uint weapon_slot)

weapon:reload(uint owner_address)
bool = weapon:is_two_handed()
bool = weapon:fire_sniper(int creator_address, int victim_address, vector3d target)
bool = weapon:fire_area_effect(uint firing_entity_ptr, vector3d origin, uint target_ptr, vector3d target
bool = weapon:fire_instant_hit_from_car(uint vehicle_ptr, bool left_side, bool right_side)
```
### Properties
```
uint = weapon.type
uint = weapon.state
uint = weapon.clip_ammo
uint = weapon.ammo
uint = weapon.time_to_next_shot
```
### Enums
```
weapon_type = {
    UNARMED = 0x0,
    BRASSKNUCKLE = 0x1,
    GOLFCLUB = 0x2,
    NIGHTSTICK = 0x3,
    KNIFE = 0x4,
    BASEBALLBAT = 0x5,
    SHOVEL = 0x6,
    POOLCUE = 0x7,
    KATANA = 0x8,
    CHAINSAW = 0x9,
    DILDO1 = 0xA,
    DILDO2 = 0xB,
    VIBE1 = 0xC,
    VIBE2 = 0xD,
    FLOWERS = 0xE,
    CANE = 0xF,
    GRENADE = 0x10,
    TEARGAS = 0x11,
    MOLOTOV = 0x12,
    ROCKET = 0x13,
    ROCKET_HS = 0x14,
    FREEFALL_BOMB = 0x15,
    PISTOL = 0x16,
    PISTOL_SILENCED = 0x17,
    DESERT_EAGLE = 0x18,
    SHOTGUN = 0x19,
    SAWNOFF = 0x1A,
    SPAS12 = 0x1B,
    MICRO_UZI = 0x1C,
    MP5 = 0x1D,
    AK47 = 0x1E,
    M4 = 0x1F,
    TEC9 = 0x20,
    COUNTRYRIFLE = 0x21,
    SNIPERRIFLE = 0x22,
    RLAUNCHER = 0x23,
    RLAUNCHER_HS = 0x24,
    FTHROWER = 0x25,
    MINIGUN = 0x26,
    SATCHEL_CHARGE = 0x27,
    DETONATOR = 0x28,
    SPRAYCAN = 0x29,
    EXTINGUISHER = 0x2A,
    CAMERA = 0x2B,
    NIGHTVISION = 0x2C,
    INFRARED = 0x2D,
    PARACHUTE = 0x2E,
    UNUSED = 0x2F,
    ARMOUR = 0x30,
    FLARE = 0x3A
}

weapon_slot = {
    HAND = 0,
    MELEE = 1,
    HANDGUN = 2,
    SHOTGUN = 3,
    SUB_MACHINE_GUN = 4,
    ASSAULT_RIFLE = 5,
    RIFLE = 6,
    HEAVY_WEAPON = 7,
    PROJECTILE = 8,
    SPECIAL1 = 9,
    GIFT = 10,
    SPECIAL2 = 11,
    SATCHEL = 12
}

weapon_state = {
    READY = 0,
    FIRING = 1,
    RELOADING = 2,
    OUT_OF_AMMO = 3,
    MELEE_MADE_CONTACT = 4
}
```

## Simplex Noise -> no base class
### General functions
```
simplex_noise = mps.simplex_noise.new() -- standard values (1, 1, 2, 0.5)
simplex_noise = mps.simplex_noise.new(float frequency, float amplitude)
simplex_noise = mps.simplex_noise.new(float frequency, float amplitude, float lacunarity, float persistence)

float = simplex_noise:noise(float x)
float = simplex_noise:noise(float x, float y)
float = simplex_noise:noise(float x, float y, float z)
float = simplex_noise:fractal(uint octaves, float x)
float = simplex_noise:fractal(uint octaves, float x, float y)
float = simplex_noise:fractal(uint octaves, float x, float y, float z)
```

## Gaussian Distribution -> no base class
### General functions
```
gaussian = mps.gaussian.new(float mean, float std_deviation)

float = gaussian:get() -- returns a new random value based on mean and std_deviation
uint = gaussian:get_seed()
```