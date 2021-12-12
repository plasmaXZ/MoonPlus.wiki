_**Ped -> Physical**_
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