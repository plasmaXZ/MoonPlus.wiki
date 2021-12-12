_**Weather -> no base class**_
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