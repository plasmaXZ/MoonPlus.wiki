# MoonPlus wiki

## Getting starting
Before setting up a script that requires MoonPlus, you need to require [MoonAdditions](https://github.com/THE-FYP/MoonAdditions) first:<br>

```
local mad = require "MoonAdditions"
local mps = require "MoonPlus"
```

The reason is that MoonPlus shares the definition of some classes with MoonAdditions under the hood - such as vector3d (CVector) - If MoonPlus were to redefine those classes as it's own userdata, it would become incompatible with MoonAdditions.

**On the object types section, the arrow (->) indicates the base class of a given type.**
**If a type B has as it's base class the type A, that means B contains all of A's functions and properties, and if a type C has B as it's base class, C will contain all of A's and B's functions and properties.**
<br>
<br>
As a general rule, you can read and write all properties of any given type, but there's no guarantee that writing to a property will have noticeable effects. Some exposed properties are constantly rewritten by other internal functions of the game.
<br>
<br>
**Enums can be accessed as follows:**
```
enum_value = mps.enum_name.ENUM_FIELD
```

***

### Module version
If a script you've made needs a specific version of MoonPlus, you can check MoonPlus version as follows:
```
version_string = mps.VERSION
```

***
# Modules
## Commom function
```
-- All of MoonPlus' types (except simplex_noise and gaussian) have one function in commom
uint = type:get_pointer()
```
"Address", "pointer" and "ptr" are being used interchangeably here.

***
## Object Types

1. ### [Placeable](https://github.com/plasmaXZ/MoonPlus/wiki/Placeable-Object)

1. ### [Entity](https://github.com/plasmaXZ/MoonPlus/wiki/Entity-Object)

1. ### [Physical](https://github.com/plasmaXZ/MoonPlus/wiki/Physical-Object)

1. ### [Vehicle](https://github.com/plasmaXZ/MoonPlus/wiki/Vehicle-Object)

1. ### [Transmission](https://github.com/plasmaXZ/MoonPlus/wiki/Transmission-Object)

1. ### [Gear](https://github.com/plasmaXZ/MoonPlus/wiki/Gear-Object)

1. ### [Sound](https://github.com/plasmaXZ/MoonPlus/wiki/Sound-Object)

1. ### [Vehicle Audio](https://github.com/plasmaXZ/MoonPlus/wiki/Vehicle-Audio-Object)

1. ### [Ped](https://github.com/plasmaXZ/MoonPlus/wiki/Ped-Object)

1. ### [Game Settings](https://github.com/plasmaXZ/MoonPlus/wiki/Game-Settings-Object)

1. ### [Weather](https://github.com/plasmaXZ/MoonPlus/wiki/Weather-Object)

1. ### [Weapon](https://github.com/plasmaXZ/MoonPlus/wiki/Weapon-Object)

1. ### [Simplex Noise](https://github.com/plasmaXZ/MoonPlus/wiki/Simplex-Noise-Object)

1. ### [Gaussian Distribution](https://github.com/plasmaXZ/MoonPlus/wiki/Gaussian-Object)