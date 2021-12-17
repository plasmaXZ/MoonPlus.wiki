_**Weapon -> no base class**_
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
mps.set_pellets_collision_scale(float scale)

weapon = mps.weapon.from_memory(uint address)
weapon = mps.weapon.from_ped(uint ped_ptr, uint weapon_slot)

weapon:reload(uint owner_address)
bool = weapon:is_two_handed()
bool = weapon:fire_sniper(uint creator_address, uint victim_address, vector3d target)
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