# Noiselib.glsl
## Utilities for noise
### Hash functions
Hash functions are named "h#" where # is the size of the return value.
* `float h1(...)`
* `vec2 h2(...)`
* `vec3 h4(...)`
* `vec4 h4(...)`

All hash functions have overloads to take a float, vec2, vec3 or vec4.
Internally we always cast to a vec4 by swizzle, actually the only implementation is `vec4 h4(vec4)`.

### Value noise
Smooth (value) noise 1D, 2D, 3D
* `float snoise(float coordinate)`
* `vec2 snoise(vec2 coordinate)`
* `vec3 snoise(vec3 coordinate)`

returns a smoothstepped interpolation of 2 values, where each integer coordinate is a new enpoint.

If the screen has UVs from (0,0) bottom left to (1,1) top right, `snoise(uv * 8.0)` would produce this image:

![snoise example](https://raw.githubusercontent.com/trevorvanhoof/sqrmelon/master/WikiImages/snoise.png)

Tiled smooth (value) noise 1D, 2D, 3D
* `float snoise(float coordinate, float repetitions)`
* `vec2 snoise(vec2 coordinate, float repetitions)`
* `vec2 snoise(vec2 coordinate, vec2 repetitions)`
* `vec3 snoise(vec3 coordinate, float repetitions)`
* `vec3 snoise(vec3 coordinate, vec3 repetitions)`

Same as snoise, but seamlessly tiling so we can create textures out of it.
Coordinate is multiplied by repetitions and then modulo repetitions at the right moment to ensure seamlessness.
To create a texture like above the code would simply become `snoise(uv, 8.0)`.

### Worley noise
* `vec3 worley(vec2 coordinate)`
* `vec4 worley(vec3 coordinate)`

Returns square distance to the closest point in X as well as the closest cell index in remaining components.

This also has tiled variants:
* `vec3 worley(vec2 coordinate, vec2 repetitions)`
* `vec3 worley(vec2 coordinate, float repetitions)`
* `vec4 worley(vec3 coordinate, vec3 repetitions)`
* `vec4 worley(vec3 coordinate, float repetitions)`

TODO: image

### Perlin noise
With both value and worley noise, we can create fractal noise. This is essentailly a for loop, where for every iteration we make the noise finer/smaller and combine the results with a certain weight. 

Three octave perlin noise can be built from value noise like this for example:

`snoise(uv)*0.57+snoise(uv*2.0)*0.29+snoise(uv*4.0)*0.14`

TODO: image

In our case that is then written as `perlin(uv,3,2.0,0.5)`

The `2.0` signifies that every octave is scaled by factor 2.0.
The `0.5` signifies that the weight of every octave diminishes by factor 0.5.
This matches the above example, but increasing that 0.5 can create a flatter, noisier look:

TODO: image

1D, 2D & 3D variants are provided:
* `float perlin(float coordinate, int octaves, float scaleFactor, float weightFactor)`
* `float perlin(vec2 coordinate, int octaves, float scaleFactor, float weightFactor)`
* `float perlin(vec3 coordinate, int octaves, float scaleFactor, float weightFactor)`

The same trick can be applied to worley, which is then called "billows":

1D, 2D & 3D variants are provided:
* `float billows(float coordinate, int octaves, float scaleFactor, float weightFactor)`
* `float billows(vec2 coordinate, int octaves, float scaleFactor, float weightFactor)`
* `float billows(vec3 coordinate, int octaves, float scaleFactor, float weightFactor)`

For example `billows(uv,3,2.0,0.5)`:

TODO: image

This also has tiled variants, like the value noise, to create textures.
The tiling and scale factors need to match to ensure tiling, usually both are a power of 2.

* `float perlin(float coordinate, float repetitions, int octaves, float scaleFactor, float weightFactor)`
* `float perlin(vec2 coordinate, float repetitions, int octaves, float scaleFactor, float weightFactor)`
* `float perlin(vec2 coordinate, vec2 repetitions, int octaves, float scaleFactor, float weightFactor)`
* `float perlin(vec3 coordinate, float repetitions, int octaves, float scaleFactor, float weightFactor)`
* `float perlin(vec3 coordinate, vec3 repetitions, int octaves, float scaleFactor, float weightFactor)`
* `float billows(float coordinate, float repetitions, int octaves, float scaleFactor, float weightFactor)`
* `float billows(vec2 coordinate, float repetitions, int octaves, float scaleFactor, float weightFactor)`
* `float billows(vec2 coordinate, vec2 repetitions, int octaves, float scaleFactor, float weightFactor)`
* `float billows(vec3 coordinate, float repetitions, int octaves, float scaleFactor, float weightFactor)`
* `float billows(vec3 coordinate, vec3 repetitions, int octaves, float scaleFactor, float weightFactor)`

### Voronoi
* `vec4 voronoiFast(vec2 coordinate)`
Returns a voronoi pattern with accurate edge distance (X) and closest cell index (Y, Z)
The YZ components can in turn be used to generate e.g. a random color per cell.

For example to create some stained glass pattern:

`voronoi = voronoiFast(uv * 8.0);`
`vec3 stainedGlass = step(.1,voronoi.x)*h3(voronoi.yz);`

![Stained glass](https://raw.githubusercontent.com/trevorvanhoof/sqrmelon/master/WikiImages/stainedglass.png)