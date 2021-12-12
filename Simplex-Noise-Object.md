_**Simplex Noise -> no base class**_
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